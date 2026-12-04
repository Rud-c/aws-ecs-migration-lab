# Project Specification — AWS Cloud Migration with ECS ("CloudLift")

Version 1.1 · Owner: Rudric Cheonwi · Status: Approved for build
(1.1 — kickoff review decisions applied; see §13 decision log)

---

## 1. Purpose

Demonstrate, end to end, the skills of a cloud/infrastructure engineer by migrating a realistic legacy
application to a secure, highly available, observable and cost-aware AWS platform — built entirely as code
with Claude Code as a pair programmer, and documented well enough to be shown to hiring managers and clients.

### 1.1 Goals
- G1 — Re-platform a monolithic Docker Compose app onto Amazon ECS across two Availability Zones.
- G2 — Zero-downtime releases via blue/green deployment with automated rollback.
- G3 — Security by default: least-privilege IAM, private subnets, WAF, KMS encryption at rest, TLS in transit.
- G4 — Operability: centralized logs, metrics, dashboards, alarms, runbooks.
- G5 — Reproducibility: full bring-up and tear-down from the repo in under ~30 minutes of wall time each in the
  default lab configuration (`rds_multi_az = false`, maintenance CloudFront off). Multi-AZ RDS adds ~15–25 min to
  bring-up and Lambda VPC ENI release can add up to ~20 min to tear-down; both are measured and reported, not hidden.
- G6 — A migration story with evidence: data moved from the legacy DB to RDS and reconciled.

### 1.2 Non-goals
- Multi-region active/active. (Route 53 failover goes to a static maintenance site, not a second region.)
- Kubernetes/EKS. A production-grade payments integration. A polished front-end UI.

---

## 2. The application — "Harbor Goods"

A fictional small marketplace. Deliberately simple business logic so the focus stays on the platform.

| Component | Runtime (target) | Responsibilities |
|-----------|------------------|------------------|
| `api` | ECS **Fargate** service, 2–6 tasks | REST API: users, listings, auctions, bids, file upload to S3 (pre-signed URLs), `/healthz`, `/readyz` |
| `worker` | ECS on **EC2 capacity provider**, 1–4 tasks | Bid settlement (closes expired auctions, picks winner, records a simulated `captured` payment, calls `rewards`). Scheduled jobs (EventBridge Scheduler → ECS RunTask **on Fargate**, same worker image): nightly report, stale-upload cleanup |
| `migrate` | One-off ECS Fargate task | Legacy data restore + reconciliation (§8), and `alembic upgrade` as a pre-deploy step in the pipeline |
| `web` | Static files served by `api` at `/` | Minimal HTML/JS page: log in, list auctions, place bid |
| `rewards` Lambda | API Gateway HTTP API `POST /rewards/award` (IAM auth, called by `worker`), `GET /rewards/{userId}` (JWT) | Loyalty points when a user wins/pays |
| `revenue` Lambda | API Gateway `GET /revenue/summary?from=&to=` | Revenue aggregation from RDS read (via RDS Proxy optional) or from S3 report files |
| Identity | Amazon Cognito user pool + app client | Sign-up/sign-in, JWT issuance; API validates JWT; API Gateway uses JWT authorizer |

### 2.1 Data model (PostgreSQL 16)
- `users(id uuid pk, cognito_sub text unique, email text, created_at)`
- `listings(id uuid pk, seller_id fk users, title, description, image_key, created_at)`
- `auctions(id uuid pk, listing_id fk, starts_at, ends_at, reserve_cents int, status enum[open,closed,cancelled], winner_bid_id fk null)`
- `bids(id uuid pk, auction_id fk, bidder_id fk users, amount_cents int, created_at)` — index `(auction_id, amount_cents desc)`
- `payments(id uuid pk, auction_id fk, amount_cents, status, created_at)`
- `reward_ledger(id uuid pk, user_id fk, points int, reason, created_at)`
- Alembic manages migrations. A seed script generates ~50k bids, ~2k auctions, ~500 users for realistic load and migration tests.

### 2.2 API (minimum)
| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/healthz` | none | process alive |
| GET | `/readyz` | none | DB reachable and schema revision ≥ the minimum this build needs (not "== head", so the old colour stays ready during blue/green) |
| GET | `/version` | none | returns git SHA + deployment color (blue/green) — used to *prove* blue/green |
| GET | `/auctions?status=open` | JWT | paginated |
| POST | `/auctions` | JWT | create from listing |
| POST | `/auctions/{id}/bids` | JWT | must exceed current high bid; 409 otherwise |
| POST | `/uploads` | JWT | returns S3 pre-signed PUT URL |
| GET | `/metrics-demo/slow?ms=` | JWT | (dev only) inject latency to trigger alarms during rollback demo |
| GET | `/metrics-demo/error` | JWT | (dev only, behind flag) returns 500 to trigger rollback |

**Schema changes** follow expand/contract: a release may only add (nullable columns, tables, indexes); removals
ship in a later release once no running colour depends on them. Alembic runs as the `migrate` task before
CodeDeploy starts, never at api container start.

---

## 3. Current state (legacy, "before")

`app/legacy/docker-compose.yml`: `nginx` → `api` → `postgres:16` volume, plus `worker`, all on one host.
Problems to call out in the showcase: single point of failure, manual deploys with downtime, plaintext DB password in
`.env`, no backups, logs on local disk, no TLS, no scaling.

---

## 4. Target architecture

```mermaid
flowchart TB
  user[Users: desktop / mobile] --> r53[Route 53\nfailover records + health check]
  admin[Admin] --> r53
  r53 -->|primary| waf[AWS WAF] --> alb[Application Load Balancer\nHTTPS 443, ACM cert]
  r53 -->|secondary| maint[CloudFront + S3 OAC\nmaintenance page\noptional: var.enable_maintenance_site]
  user --> apigw[API Gateway HTTP API\nJWT authorizer → Cognito]
  apigw --> rewards[Lambda: rewards] & revenue[Lambda: revenue]

  subgraph VPC 10.20.0.0/16
    subgraph AZ-a us-east-1a
      pubA[Public 10.20.0.0/24\nALB node, NAT GW]
      appA[Private app 10.20.10.0/24\nECS Fargate api tasks\nECS EC2 worker instances]
      dataA[Private data 10.20.20.0/24\nRDS primary]
    end
    subgraph AZ-b us-east-1b
      pubB[Public 10.20.1.0/24\nALB node, NAT GW*]
      appB[Private app 10.20.11.0/24\nECS Fargate api tasks\nECS EC2 worker instances]
      dataB[Private data 10.20.21.0/24\nRDS standby]
    end
  end

  alb --> appA & appB
  appA & appB --> dataA
  dataA -. sync replication .- dataB
  appA & appB --> s3[(S3: app-files, logs, backups\nSSE-KMS)]
  appA & appB --> sm[Secrets Manager]
  appA & appB --> cw[CloudWatch Logs / Metrics / Container Insights]
  cognito[Cognito user pool] --- apigw
  appA & appB -. validate JWT via JWKS .- cognito
  kms[KMS CMKs] --- s3 & dataA & sm & cw
  cw --> sns[SNS → email alerts]
  gha[GitHub Actions\nOIDC role] --> ecr[ECR] --> cd[CodeDeploy\nECS blue/green]
  cd --> alb
```
`*` second NAT Gateway only when `lab_mode = false`. RDS standby only when `rds_multi_az = true`.
Cognito is **not** attached to the ALB (no `authenticate-cognito` listener action): it is cookie/browser based and
would break API clients, k6 and the CodeDeploy smoke hook. The api validates Cognito JWTs itself.

### 4.1 Mapping to the reference diagram
| Diagram box | Implementation |
|-------------|----------------|
| Route 53 | Hosted zone `lab.cheonwitech.com` (created in `infra/bootstrap`, persists between sessions), ALIAS failover records, health check on `/healthz` |
| Public Tier: ELB / NAT Gateway / WAF | ALB (internet-facing), NAT GW per AZ (1 in lab mode — ADR 0002), WAFv2 web ACL on ALB |
| Network Tier: API Gateway / Route Tables / High Availability | API Gateway HTTP API; per-tier route tables; resources spread across 2 AZs |
| Private Subnet – App Tier: Node ECS Cluster / Application ECS Cluster / Auth / Auto Scaling | One ECS cluster with EC2 ASG capacity provider (worker "node" workloads) + Fargate (api "application" workloads); Cognito auth; ECS service auto scaling + ASG managed scaling |
| RDS-SSD Encryption, EBS, App Logs, Cron Jobs, DHCP | gp3 encrypted storage, encrypted EBS on ECS hosts, CloudWatch log groups, EventBridge Scheduler jobs, VPC DHCP options set |
| Managed DB Multi-AZ | RDS PostgreSQL Multi-AZ instance (`var.rds_multi_az`; on for resilience sessions) |
| Identity Manager / Bidding Manager | Cognito / `worker` bid-settlement service |
| SaaS Pay Tier: Rewards / Revenue | Lambda functions behind API Gateway |
| Data Tier: Managed DB, Log Storage, Auto Backups, RDS-SSD Encryption | RDS automated backups (7 days; 1 in lab mode), AWS Backup plan (optional), S3 log bucket |
| S3: Log storage, Backups, Application files, KMS-SSD encryption | Separate buckets per §7.3 (app-files + backups SSE-KMS; logs SSE-S3 per ADR 0003; maintenance via OAC), versioning, lifecycle, block public access |
| IAM | Task execution role, per-service task roles, EC2 instance profile, Lambda roles, GitHub OIDC deploy role + read-only plan role |

---

## 5. Functional requirements

- FR-1 Users can sign up/sign in via Cognito and call the API with a JWT.
- FR-2 Users can create auctions and place bids; the highest valid bid wins when the auction closes.
- FR-3 The worker closes expired auctions within 60 s of `ends_at` and writes a `payments` row with
  `status = 'captured'` (payment capture is simulated — no payment provider, per §1.2).
- FR-4 Winning a paid auction awards points via the `rewards` Lambda.
- FR-5 `revenue` Lambda returns totals for a date range.
- FR-6 Users can upload a listing image directly to S3 via a pre-signed URL; the API never proxies the file.
- FR-7 `/version` exposes the build SHA and the active deployment color.
- FR-8 Nightly scheduled job writes a CSV revenue report to `s3://…-app-files/reports/`.

## 6. Non-functional requirements

| ID | Area | Requirement | How it's verified |
|----|------|-------------|-------------------|
| NFR-1 | Availability | Survive loss of all tasks in one AZ with < 1 min of elevated errors | Chaos test: stop tasks/instances in AZ-a; k6 error rate. In lab mode this is a *simulated* AZ loss — the single NAT GW remains a zonal SPOF (ADR 0002) |
| NFR-2 | Availability | RDS Multi-AZ failover completes, app reconnects automatically | With `rds_multi_az = true`: `aws rds reboot-db-instance --force-failover`; `/readyz` recovers |
| NFR-3 | Deploy | Zero-downtime release; p95 latency spike < 2x during cutover | k6 running during blue/green deploy |
| NFR-4 | Deploy | Automatic rollback when 5xx alarm or latency alarm fires during bake | Deploy a deliberately broken image; CodeDeploy shows `Stopped/RolledBack` |
| NFR-5 | Scale | API scales out on CPU > 60% or ALB RequestCountPerTarget > 200 | k6 ramp test; ECS events show scale-out |
| NFR-6 | Performance | p95 < 300 ms for `GET /auctions` at 50 RPS | k6 thresholds |
| NFR-7 | Security | No public IPs on app/data tiers; SGs reference SGs, not CIDRs, where possible | `aws ec2 describe-*` checks; checkov pass |
| NFR-8 | Security | Encryption at rest with customer-managed KMS keys for RDS, S3, Secrets, Logs, EBS | Terraform + AWS Config rule (optional) |
| NFR-9 | Security | TLS 1.2+ on ALB; HTTP→HTTPS redirect; `rds.force_ssl=1`; S3 deny non-TLS | curl, parameter group, bucket policy |
| NFR-10 | Security | WAF: AWS managed Common, KnownBadInputs, SQLi rule groups + rate limit 1000 req/5 min/IP | WAF sampled requests; test with `' OR 1=1--` |
| NFR-11 | Ops | Every service logs JSON to CloudWatch; retention 14 days (1 in lab mode) | Logs Insights saved queries |
| NFR-12 | Ops | Dashboard + alarms: ALB 5xx, target 5xx, p95 latency, ECS CPU/mem, RDS CPU/connections/free storage, Lambda errors | Alarm test via `/metrics-demo/*` |
| NFR-13 | Recovery | RPO ≤ 5 min (PITR), RTO ≤ 30 min for DB restore; documented and rehearsed once | Restore drill runbook output |
| NFR-14 | Cost | Lab mode monthly-equivalent cost visible; AWS Budget of **$50/month** (alerts 50/80/100% actual + 100% forecast) managed by Terraform as the single source of truth; full teardown leaves only the bootstrap stack (state bucket, state KMS key, hosted zone, OIDC provider and roles) | Budgets + `scripts/cost-check.ps1` |
| NFR-15 | Delivery | No long-lived AWS keys in CI; GitHub OIDC role scoped to repo + branch | IAM trust policy |
| NFR-16 | Quality | fmt, validate, tflint, checkov, ruff, pytest all green in CI | GitHub Actions |

---

## 7. Component specifications

### 7.1 Network (`modules/network`)
- VPC `10.20.0.0/16`, DNS hostnames/support on, custom DHCP options set (domain `cloudlift.internal`,
  `domain_name_servers = ["AmazonProvidedDNS"]` — anything else breaks resolution of RDS/ECR/Secrets endpoints).
- 6 subnets per §7 of CLAUDE.md. Separate route tables: public (IGW), private-app per AZ (NAT), private-data (local only).
- NAT: `nat_gateway_count = var.lab_mode ? 1 : 2`.
- S3 gateway endpoint on app + data route tables. Interface endpoints behind `var.enable_interface_endpoints`.
- VPC Flow Logs → CloudWatch (REJECT only in lab mode).

### 7.2 Security (`modules/security`, `modules/kms`)
- KMS CMKs: `data` (RDS, Secrets, EBS), `storage` (S3), `logs` (CloudWatch Logs). Key rotation on. Key policies allow only the account root + specific service principals/roles.
- Security groups:
  - `alb-sg`: 443/80 from 0.0.0.0/0 (80 redirects); test listener port 8443 from the human's IP **and the NAT
    Gateway EIP(s)** (output by `modules/network`). The CodeDeploy hook Lambda runs in the VPC and reaches the
    internet-facing ALB via NAT, so its source address is the NAT EIP.
  - `api-sg`: 8000 from `alb-sg`.
  - `worker-sg` (EC2 hosts + awsvpc tasks): no inbound.
  - `db-sg`: 5432 from `api-sg`, `worker-sg`, `lambda-sg`.
  - `lambda-sg`: no inbound.
- IAM roles: `ecs-task-execution` (pull ECR, read specific secrets, write logs), `api-task` (S3 put/get on app-files prefix), `worker-task` (S3 put on reports/, `execute-api:Invoke` on the `POST /rewards/award` route only), `migrate-task` (S3 get on backups/migration/), `ecs-instance` (AmazonEC2ContainerServiceforEC2Role + SSM core), `lambda-rewards`, `lambda-revenue`, `codedeploy-ecs`, `github-deploy` (OIDC, `main` branch only), `github-plan` (OIDC, `pull_request` only, read-only: state read/decrypt + `ReadOnlyAccess`-style describe; never write).
  - Secrets reach containers through the execution role (`secrets` in the task definition), so task roles do not need Secrets Manager read.
  - Documented exception to "no `Resource: *`": the AWS-managed `AmazonEC2ContainerServiceforEC2Role` and `AmazonSSMManagedInstanceCore` policies, and describe/list APIs that do not support resource-level permissions. Each gets a comment.
- Database principals (no service uses the master password): `app_rw` (api, worker; password in a Secrets Manager secret), `reporting_ro` (revenue Lambda, IAM DB auth), `rewards_rw` (rewards Lambda, IAM DB auth). Created idempotently by the `migrate` task.
- SSM Session Manager for host access — **no SSH, no bastion, no key pairs**.

### 7.3 Storage (`modules/s3`)
- Buckets (separate, not prefixes — different encryption and lifecycle needs):
  - `…-app-files` — SSE-KMS (`storage` key), versioned, lifecycle → IA at 30 d.
  - `…-backups` — SSE-KMS (`storage` key), pg_dump exports, Object Lock optional (off in lab mode), expire 30 d.
  - `…-logs` — **SSE-S3** (ALB access logs + S3 server access logs, CloudTrail optional), expire 30 d; 3 d lab.
  - `…-maintenance` — static `maintenance.html`, private, served by CloudFront via OAC (only when `enable_maintenance_site`).
- WAF logs go to a CloudWatch log group `aws-waf-logs-cloudlift-dev` (retention per NFR-11), not S3.
- Block Public Access, BucketOwnerEnforced, bucket keys, deny `aws:SecureTransport=false`. `force_destroy = var.lab_mode`.
- Note: ALB access logs require SSE-S3 on the target bucket — exception documented in ADR 0003.

### 7.4 Data (`modules/rds`)
- RDS PostgreSQL 16, `multi_az = var.rds_multi_az` (default `false`; set `true` for resilience sessions — Multi-AZ
  roughly doubles instance cost and adds ~15–25 min to create), `db.t4g.micro` (lab) / `db.t4g.medium`, gp3 20 GB,
  storage autoscaling to 100 GB. (Graviton DB instances are fine with x86 app images — the DB is managed.)
- `manage_master_user_password = true` (Secrets Manager, KMS `data` key) — break-glass/admin only. IAM DB auth enabled.
- Parameter group: `rds.force_ssl = 1`, `log_min_duration_statement = 500`.
- Backups: retention 7 d (1 d lab), PITR, Enhanced Monitoring 60 s. Performance Insights / CloudWatch Database
  Insights (Standard) where supported on the chosen class — verify support and free-tier status in Phase 4 before enabling.
- `deletion_protection = !var.lab_mode`, `skip_final_snapshot = var.lab_mode`.

### 7.5 Compute (`modules/ecr`, `modules/ecs_cluster`, `modules/ecs_service`)
- ECR repos `api`, `worker`: immutable tags, scan on push, lifecycle keep last 15.
- ECS cluster with Container Insights **standard** (enhanced observability is a production-only option).
- Architecture: **x86_64 everywhere** (images, Fargate, EC2). Graviton/arm64 is a stretch goal (needs multi-arch builds).
- Capacity providers: `FARGATE`, `FARGATE_SPOT` (lab mode weight), and `ec2-workers` (ASG from ECS-optimized AL2023
  x86_64 AMI via SSM parameter, `t3.small`, min 1 max 4, encrypted gp3, IMDSv2 required, managed scaling target 80%,
  managed termination protection **only when `lab_mode = false`** — with it on, `terraform destroy` hangs on the ASG).
  A t3.small fits ~2 `awsvpc` tasks (ENI limit); managed scaling accounts for that.
- `api` service: Fargate, 0.25 vCPU / 0.5 GB (lab), desired 2 spread across AZs, `deployment_controller = CODE_DEPLOY`, target tracking on CPU 60% and ALBRequestCountPerTarget 200, min 2 max 6. Terraform `lifecycle.ignore_changes` on `task_definition`, `load_balancer` and `desired_count`, because CodeDeploy and autoscaling own those after creation.
- `worker` service: EC2 capacity provider, `awsvpc`, desired 1, placement strategy spread by AZ, rolling deploy with circuit breaker + rollback.
- Scheduled tasks: EventBridge Scheduler → `RunTask` **on Fargate** for `nightly-report` and `cleanup-uploads`
  (keeps EC2 host ENIs free for the worker service).
- One-off `migrate` task definition (Fargate): data restore + reconcile (§8) and pre-deploy `alembic upgrade head`.
- Secrets injected via `secrets` (Secrets Manager ARNs), never env plaintext.

### 7.6 Edge (`modules/alb`, `modules/waf`, `modules/dns`)
- ALB internet-facing across both public subnets; listeners: 80→301 HTTPS, 443 (prod), 8443 (test listener for blue/green).
- Two target groups `api-blue`, `api-green` (`ip` target type), health check `/healthz`, deregistration delay 30 s.
- ACM certificate (DNS validated in the bootstrap hosted zone) for `app.lab.cheonwitech.com`; TLS policy `ELBSecurityPolicy-TLS13-1-2-2021-06`.
- WAFv2 web ACL attached to ALB with rules in NFR-10; logging to CloudWatch log group `aws-waf-logs-cloudlift-dev`.
- Route 53: hosted zone `lab.cheonwitech.com` is created in **`infra/bootstrap`** (not `envs/dev`) so its NS set never
  changes; the human adds its 4 NS records at the registrar once. `envs/dev` looks it up with a data source.
  `app` failover PRIMARY → ALB alias (evaluate target health + health check), SECONDARY → CloudFront distribution
  serving `maintenance.html` from S3 via OAC — behind `var.enable_maintenance_site` (default `false`; on for the
  Phase 9 demo) because CloudFront adds 5–15 min to each bring-up/tear-down.
- New AWS accounts can be blocked from creating CloudFront distributions until AWS verifies the account; test in Phase 2.

### 7.7 Identity & pay tier (`modules/cognito`, `modules/apigw_lambda`)
- Cognito user pool (email sign-in, MFA optional), app client without secret for the SPA, hosted UI domain.
- API Gateway HTTP API, JWT authorizer (issuer = user pool, audience = client id) on user routes, **IAM
  authorization** on `POST /rewards/award` (the worker signs with SigV4 using its task role — no Cognito M2M
  client, whose token requests are billed separately; final choice recorded in an ADR in Phase 6). Access logs to
  CloudWatch, throttling 50 rps burst 100.
- HTTP APIs do **not** support AWS WAF; the pay tier is protected by JWT/IAM auth and throttling only (ADR). A REST
  API would allow WAF at higher cost — out of scope.
- Lambdas in VPC private-app subnets (to reach RDS) with `lambda-sg`; connect with IAM DB auth (§7.2); X-Ray active.
  Reserved concurrency 5 in lab mode **only if** the account's concurrent-executions quota (`L-B99A9384`) is ≥ 105 —
  new accounts are often capped at 10, and AWS keeps 100 unreserved. Controlled by `var.lambda_reserved_concurrency`
  (null = unreserved).

### 7.8 Observability (`modules/observability`)
- Log groups per service, KMS-encrypted, retention per NFR-11.
- Dashboard `cloudlift-dev`: ALB requests/5xx/latency p50/p95, healthy host count per TG, ECS CPU/mem per service, running task count, RDS CPU/connections/freeable memory/replica lag N/A, Lambda invocations/errors/duration, WAF blocked requests.
- Alarms → SNS topic (email subscription, confirmed manually): `alb-5xx-high`, `api-p95-high`, `tg-unhealthy-hosts`, `rds-cpu-high`, `rds-free-storage-low`, `lambda-errors`, `ecs-worker-no-tasks`. The first two are the **CodeDeploy rollback alarms**; they use 60 s periods
  and evaluate within the bake window so they can actually fire before the deployment completes.
- Logs Insights saved queries: top errors by route, slowest requests, bids per minute.

### 7.9 Delivery (`.github/workflows`, `modules/codedeploy`)
- `ci.yml` (PRs): ruff, pytest, docker build, Trivy scan, terraform fmt/validate/tflint/checkov.
- `infra-plan.yml` (PRs touching `infra/`): assumes **`github-plan`** (read-only), runs `terraform plan -lock=false`, posts summary as PR comment with the account ID masked. **Apply is manual** (human runs locally, or a `workflow_dispatch` job with environment protection using `github-deploy`).
- `deploy.yml` (push to `main`): build → push to ECR tagged with SHA → run `migrate` task (`alembic upgrade head`, expand-only) → render task def → `aws ecs deploy`/`amazon-ecs-deploy-task-definition` with CodeDeploy appspec → wait.
- CodeDeploy deployment config: `CodeDeployDefault.ECSCanary10Percent5Minutes` (or linear in lab mode to keep demos short: custom 50% for 2 min). Auto-rollback on `DEPLOYMENT_FAILURE` and `DEPLOYMENT_STOP_ON_ALARM`. Lifecycle hook Lambda `AfterAllowTestTraffic` runs smoke tests against port 8443.
- **Two rollback demos**, because a plainly broken image never reaches the alarms (the smoke hook fails it first):
  1. *Hook rollback* — image whose `/version` or `/auctions` returns 500 → `AfterAllowTestTraffic` fails → `DEPLOYMENT_FAILURE` rollback.
  2. *Alarm rollback* — image that passes smoke checks but, behind a flag, starts returning 5xx/slow responses a
     couple of minutes after receiving production traffic → `alb-5xx-high` / `api-p95-high` → `DEPLOYMENT_STOP_ON_ALARM` rollback.
- **CodeDeploy vs ECS-native blue/green:** CodeDeploy is kept. The ADR must be a genuine comparison with ECS built-in
  blue/green deployments (GA 2025): traffic-shift options (canary/linear vs all-at-once + bake), lifecycle hooks,
  alarm-based rollback, Terraform ownership (CodeDeploy forces `ignore_changes`; native is a plain service update),
  Service Connect support, pipeline tooling, console visibility, and interview/market relevance — with a clear
  statement of when native would be the better choice.
- GitHub → AWS via OIDC provider; trust conditions: `github-deploy` → `repo:<user>/aws-ecs-migration-lab:ref:refs/heads/main`;
  `github-plan` → `repo:<user>/aws-ecs-migration-lab:pull_request`. Fork PRs receive no OIDC token (public repo).

---

## 8. Migration plan (the "story")

1. **Assess** — inventory legacy components, ports, data size, dependencies (write `docs/runbooks/00-assessment.md`).
2. **Prepare target** — provision VPC → security → data → compute (empty services) via Terraform.
3. **Data migration** — run a one-off ECS task (`migrate-data`) in the VPC that streams `pg_dump` from the legacy DB
   (exported to S3 `backups/`) and `pg_restore`s into RDS. Reconcile row counts + checksum of `sum(amount_cents)` per table.
   (Stretch: AWS DMS full-load + CDC to show near-zero-downtime DB cutover.)
4. **Deploy app** — push images; first blue deployment.
5. **Validate** — smoke tests, k6 baseline, security checks.
6. **Cutover** — lower DNS TTL to 60 s a day before; freeze writes on legacy; final delta; switch Route 53; monitor.
   The legacy stack runs on a workstation and has no public name, so the cutover is **simulated**: `app` first
   points at a placeholder "legacy" record (e.g. a static "legacy" page) and is switched to the ALB failover pair
   during cutover. The runbook states this openly.
7. **Rollback plan** — DNS back to legacy within TTL; documented decision criteria and owner.
8. **Decommission** — legacy stack stopped; final backup archived to S3.

---

## 9. Testing strategy
- Unit: pytest for bid rules, settlement, rewards math (target ≥ 80% on domain modules).
- Integration: docker compose with Postgres; Alembic upgrade/downgrade.
- Infra: `terraform validate`, tflint, checkov; optionally Terratest or `terraform test` for the network module.
- Smoke: `scripts/smoke.ps1` — health, version, auth'd list, place bid, upload.
- Load: k6 scenarios `baseline`, `ramp-to-scale`, `during-deploy`.
- Chaos/resilience: stop all api tasks in AZ-a; terminate an EC2 worker host; force RDS failover; WAF SQLi probe; deploy broken image.

## 10. Security checklist
- [ ] Root account MFA, no root keys; daily work via IAM Identity Center user with MFA
- [ ] No public IPs outside public subnets; ALB is the only internet-facing entry besides API Gateway/CloudFront
- [ ] IMDSv2 required; EBS default encryption on for the account/region
- [ ] Secrets only in Secrets Manager; checkov + gitleaks in CI
- [ ] S3 Block Public Access at account level
- [ ] CloudTrail (management events) to the logs bucket; GuardDuty enabled (30-day trial) — optional
- [ ] ECR scan findings reviewed; no CRITICAL in deployed images

## 11. Cost guidance (estimates — confirm in AWS Pricing Calculator)
Hourly-billed items in lab mode: 1 NAT Gateway, 1 ALB, RDS Multi-AZ (two micro instances' worth), 1–2 EC2 small hosts,
2 small Fargate tasks, WAF web ACL + rules (monthly prorated), Route 53 hosted zone (monthly), Secrets Manager secret (monthly), KMS keys (monthly).
Expect a few dollars per day while running. **Destroy at the end of every session**; keep only the bootstrap stack
(state bucket + key, hosted zone, OIDC roles) between sessions. KMS keys have a 7–30 day deletion window — set 7 in lab mode.
Budget: $50/month, managed by `modules/budgets` (a manually created console budget exists and is deleted by the human
after the Phase 2 apply).

**Teardown blockers handled in lab mode:** S3 `force_destroy`; Secrets Manager `recovery_window_in_days = 0`
(otherwise names collide on re-create); no ECS managed termination protection; all log groups pre-created by Terraform
(otherwise Lambda/ECS recreate them outside state); `destroy.ps1` scales services to 0 first and tolerates the
Lambda Hyperplane ENI release delay (up to ~20 min) before subnets/SGs can be deleted.

**Quotas to check before Phase 2** (in addition to PREREQUISITES §E): Lambda concurrent executions (`L-B99A9384`),
CloudFront distribution creation (account verification).

## 12. Acceptance criteria (project complete when all true)
1. `./scripts/up.ps1` (bootstrap excluded) builds the whole environment from zero; `./scripts/destroy.ps1` removes it.
2. `https://app.lab.<domain>/version` returns the SHA over TLS through WAF.
3. Data migration runbook executed; reconciliation table shows matching counts/sums.
4. Blue/green deploy of a new version with k6 running: zero failed requests (or < 0.1%).
5. Both rollback paths demonstrated (§7.9): hook failure and alarm stop; screenshots of CodeDeploy + alarm.
6. AZ-a task kill and RDS forced failover (with `rds_multi_az = true`) recover without manual action; timings recorded.
7. Dashboard populated; at least one alarm email received during tests.
8. checkov/tflint/ruff/pytest green in CI; no static AWS keys anywhere.
9. README with diagram, decisions (ADRs), results table, screenshots, cost notes, and lessons learned.

## 13. Decision log — kickoff review (2026-12-03)

Resolved before Phase 1. Inline sections above already reflect these; ADRs are written in the phase noted.

| # | Topic | Decision | Where / ADR |
|---|-------|----------|-------------|
| A1 | Hosted zone lifecycle | Zone `lab.cheonwitech.com` created in `infra/bootstrap`; NS delegated once at the registrar; `envs/dev` uses a data source | §7.6 · Phase 2 ADR |
| A2 | PR plans vs main-only OIDC trust | Separate read-only `github-plan` role trusted for `pull_request` | §7.2, §7.9 · Phase 2/8 |
| A3 | 8443 reachability for the hook Lambda | `alb-sg` 8443 allows human IP + NAT EIP(s) | §7.2 · Phase 5 |
| A4 | Hook vs alarm rollback | Demonstrate both rollback paths | §7.9, §12 · Phase 8 |
| A5 | Cognito on ALB | Removed; api validates JWTs | §4 · — |
| B1 | Bring-up time | `var.rds_multi_az` (default false), `var.enable_maintenance_site` (default false); timings reported | §1.1, §7.4, §7.6 |
| B2 | Teardown blockers | Lab-mode settings listed in §11 | §11 · Phase 2+ |
| B3 | Lambda concurrency quota | Reserved concurrency only if quota ≥ 105 | §7.7 · Phase 6 |
| B4 | CloudFront account verification | Test early (Phase 2) | §7.6 |
| B5 | Single NAT is a zonal SPOF | Stated honestly; NFR-1 is a simulated AZ loss in lab mode | NFR-1 · ADR 0002 |
| B6 | Budget | $50/month, Terraform `modules/budgets` is source of truth; alert email only in untracked tfvars; manual console budget deleted after Phase 2 apply | NFR-14, §11 · Phase 2 |
| B7 | Observability cost | Container Insights standard; WAF logs → CloudWatch | §7.3, §7.5 |
| C1 | No WAF on HTTP API | Accepted and documented | §7.7 · Phase 6 ADR |
| C2 | DB credentials | `app_rw` / `reporting_ro` / `rewards_rw`; Lambdas use IAM DB auth; master password break-glass only | §7.2, §7.4 · Phase 4 |
| C3 | AWS-managed policies with `Resource: *` | Allowed as commented exceptions | §7.2 · Phase 3 |
| C4 | Public repo exposure | Redact account IDs in screenshots; mask in plan comments | §7.9 · Phase 8/11 |
| D1 | Blue/green mechanism | Keep CodeDeploy; ADR is a real comparison with ECS-native blue/green | §7.9 · Phase 8 ADR |
| D2 | CPU architecture | x86_64 everywhere; Graviton stretch | §7.5 |
| D3 | Schema migrations | `migrate` task pre-deploy, expand/contract, `/readyz` checks schema ≥ minimum | §2.2, §7.5, §7.9 |
| D4 | S3 layout | Separate buckets (app-files, backups, logs, maintenance) | §7.3 · ADR 0003 |
| D5 | Worker → rewards auth | API Gateway IAM-auth route signed with the worker task role (confirm in Phase 6 ADR) | §2, §7.7 |
| D6 | DNS cutover from legacy | Simulated via a placeholder "legacy" record | §8 · Phase 9 runbook |
| D7 | Payments | Simulated `captured` status written at settlement | FR-3 |
| D8 | Scheduled tasks placement | Fargate | §7.5 |
| D9 | Tooling | Terraform 1.17.x installed, `required_version = ">= 1.11"`; pre-commit 4.7.0; checkov 3.4.14 via pipx (invoke via venv python, see CLAUDE.md §4) | CLAUDE.md §2, §4 |
| D10 | DHCP options | Keep `AmazonProvidedDNS` | §7.1 |
