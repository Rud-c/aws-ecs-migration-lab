# Build Plan — phases, Claude Code prompts, acceptance checks

How to use this file:
1. Start Claude Code in the repo root (`claude`). It loads `CLAUDE.md` automatically.
2. For each phase: create the branch, press **Shift+Tab** to switch to *plan mode*, paste the phase prompt,
   review the plan, then let it implement. Keep `terraform apply` approvals for yourself.
3. Don't move on until every acceptance check passes. Commit, open a PR, let CI run, merge.
4. At the end of every working session: `./scripts/destroy.ps1` (from Phase 2 onward).

Useful Claude Code habits: `/init` is not needed (CLAUDE.md exists) · `/clear` between phases to keep context
small · `/cost` to watch usage · ask it to "update CLAUDE.md with anything you learned this phase" at the end of each phase.

---

## Kickoff prompt (paste first)

```
Read CLAUDE.md and every file in docs/. Then:
1. Summarize the target architecture back to me in 10 bullets and list anything in the spec that is
   ambiguous, contradictory or risky (cost, security, AWS limits). Ask me to resolve them.
2. Propose the exact repository skeleton (folders + empty placeholder files) and create it after I approve.
3. Create .gitignore, .editorconfig, .pre-commit-config.yaml (ruff, terraform_fmt, terraform_tflint,
   checkov, gitleaks, end-of-file-fixer) and docs/adr/0001-record-architecture-decisions.md.
Do not create any AWS resources in this step.
```

---

## Phase 1 — Legacy application ("before" state) · branch `phase-01-legacy-app`

```
Build the Harbor Goods application per docs/PROJECT_SPEC.md §2 and §3.
- app/api: FastAPI + SQLAlchemy 2 + Alembic + pydantic v2. Endpoints in §2.2. JWT validation must be
  pluggable: in local mode accept a dev token signed with a local key; in AWS mode validate Cognito JWKS.
  /version reads GIT_SHA and DEPLOY_COLOR env vars. JSON structured logging with request_id middleware.
- app/worker: bid settlement loop (every 15 s) + CLI entrypoints `nightly-report` and `cleanup-uploads`.
- app/web: one static HTML page (vanilla JS) to log in with the dev token, list auctions and place a bid.
- Storage abstraction: local filesystem in legacy mode, S3 pre-signed URLs in AWS mode.
- scripts/seed.py generating ~500 users, ~2k auctions, ~50k bids.
- app/legacy/docker-compose.yml: nginx -> api, worker, postgres:16 with a named volume. Deliberately keep
  the legacy "smells" listed in spec §3 and document them in docs/runbooks/00-assessment.md.
- Multi-stage Dockerfiles, non-root, HEALTHCHECK.
- pytest unit + integration tests (bid must exceed high bid; settlement picks winner; reserve not met).
Run the stack and the tests and show me the output.
```

**Acceptance**
- [ ] `docker compose ... up` works; `curl http://localhost/healthz` → 200; `/version` shows SHA
- [ ] Seed loads; placing a lower bid returns 409
- [ ] `pytest` green, coverage on domain modules ≥ 80%
- [ ] `00-assessment.md` lists components, ports, data volume, risks

---

## Phase 2 — Terraform bootstrap & network · branch `phase-02-network`

```
Create infra/bootstrap (local state): S3 state bucket (versioned, SSE-KMS, BPA, deny non-TLS), KMS key for
state, GitHub OIDC provider and a github-deploy role trusted only by my repo's main branch (permissions
added later, start with ECR push + ecs/codedeploy describe). Output the bucket name and role ARN.

Then infra/envs/dev with an S3 backend (use_lockfile = true), provider default_tags, var.lab_mode (default
true), and modules/network per spec §7.1 and the CIDR table in CLAUDE.md: VPC, 6 subnets, IGW, NAT
(1 in lab mode), per-tier route tables, S3 gateway endpoint, DHCP options set, flow logs.
Add modules/budgets (monthly budget, email var). Add scripts/up.ps1 and scripts/destroy.ps1 that run
init/plan and then STOP for my confirmation before apply/destroy.
Run fmt, validate, tflint, checkov and show results. Show me the plan summary; do not apply.
```

**Acceptance**
- [ ] Plan shows only network + budget resources; you apply it
- [ ] `aws ec2 describe-subnets --filters Name=tag:Project,Values=cloudlift --query "Subnets[].[CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]" --output table` matches the CIDR plan, only public subnets map public IPs
- [ ] Private-data route table has no 0.0.0.0/0 route
- [ ] `destroy.ps1` cleanly removes everything; re-apply works (idempotence)
- [ ] ADR 0002 — "Single NAT in lab mode"

---

## Phase 3 — Security baseline & storage · branch `phase-03-security`

```
Implement modules/kms (data, storage, logs keys, rotation on, 7-day deletion window in lab mode, explicit
key policies), modules/security (all SGs and IAM roles in spec §7.2 — policies scoped to specific ARNs),
and modules/s3 (§7.3). Write ADR 0003 for the ALB-logs SSE-S3 exception. Enable account-level S3 BPA and
EBS default encryption in Terraform. Explain any IAM statement that needs Resource "*".
```

**Acceptance**
- [ ] `aws s3api get-bucket-encryption` shows `aws:kms` on app-files and backups
- [ ] Uploading over HTTP is denied (bucket policy test); public ACL attempt fails
- [ ] checkov: no HIGH findings without a documented skip + reason
- [ ] IAM Access Analyzer (optional) shows no unintended external access

---

## Phase 4 — Data tier & data migration · branch `phase-04-data`

```
Implement modules/rds per spec §7.4 (Multi-AZ PostgreSQL 16, managed master password in Secrets Manager
with the data KMS key, force_ssl, PITR, Performance Insights, Enhanced Monitoring role).
Then implement the migration path in spec §8 step 3:
- scripts/migrate-data.ps1: pg_dump the local legacy DB (custom format), upload to s3://<backups>/migration/
- a one-off ECS task definition `migrate-data` (Fargate, private subnet) that downloads the dump and
  pg_restores into RDS, then runs scripts/reconcile.sql comparing row counts and sum(amount_cents) per table
  and prints a table. (ECS cluster can be created minimally here or in Phase 5 — tell me which and why.)
- docs/runbooks/01-data-migration.md with expected outputs.
```

**Acceptance**
- [ ] `aws rds describe-db-instances --query "DBInstances[].[MultiAZ,StorageEncrypted,AvailabilityZone,SecondaryAvailabilityZone]"` → `True, True, us-east-1a/b`
- [ ] Reconciliation output: all tables match source ✅ (save output for the README)
- [ ] Connection without SSL is rejected

---

## Phase 5 — Compute, ECR, ALB, WAF · branch `phase-05-compute`

```
Implement modules/ecr, modules/ecs_cluster (Fargate + Fargate Spot + EC2 ASG capacity provider with
AL2023 ECS-optimized AMI from SSM, IMDSv2, encrypted gp3, SSM agent, managed scaling + termination
protection), modules/alb (80->443 redirect, 443 prod listener, 8443 test listener, blue/green target groups,
ACM cert if var.domain set, otherwise HTTP-only lab fallback with a loud warning), modules/waf (§NFR-10),
and modules/ecs_service used for `api` (Fargate, CODE_DEPLOY controller, autoscaling) and `worker`
(EC2 capacity provider, ECS rolling with circuit breaker). EventBridge Scheduler jobs for nightly-report
and cleanup-uploads. scripts/build-push.ps1 builds, scans with Trivy and pushes to ECR tagged by git SHA.
Write ADR 0004 explaining the EC2-vs-Fargate split.
```

**Acceptance**
- [ ] Both services steady; `aws ecs describe-services` shows tasks in **both** AZs
- [ ] ALB DNS `/version` returns SHA and `DEPLOY_COLOR=blue`
- [ ] Worker host has no public IP; `aws ssm start-session --target <instance>` works
- [ ] WAF blocks `?q=' OR 1=1--` (403) and sampled requests show the rule
- [ ] Scheduled `nightly-report` writes a CSV to S3 (trigger it once manually)

---

## Phase 6 — Identity, API Gateway, SaaS pay tier · branch `phase-06-identity-paytier`

```
Implement modules/cognito (user pool, app client, hosted UI domain) and switch the api to Cognito JWT
validation in AWS mode. Implement lambdas/rewards and lambdas/revenue (Python 3.12, pytest, X-Ray) and
modules/apigw_lambda (HTTP API, JWT authorizer, routes, throttling, access logs, Lambdas in VPC with
lambda-sg and DB secret access). The worker calls the rewards API after settlement using a Cognito
client-credentials (M2M) token — propose the cleanest approach and an ADR.
Update scripts/smoke.ps1 to sign up a test user, get a token and exercise every route.
```

**Acceptance**
- [ ] Unauthenticated call → 401; authenticated → 200
- [ ] Winning an auction produces a `reward_ledger` row via the Lambda
- [ ] `/revenue/summary` totals equal a direct SQL sum

---

## Phase 7 — Observability · branch `phase-07-observability`

```
Implement modules/observability per spec §7.8: KMS-encrypted log groups with retention, Container Insights,
the dashboard JSON, all alarms with SNS email, Logs Insights saved queries. Add /metrics-demo endpoints
(dev only, behind a feature flag) to provoke latency and 5xx. Write docs/runbooks/02-alerts.md that
explains each alarm: meaning, first checks, likely fixes.
```

**Acceptance**
- [ ] Dashboard shows live data during a k6 baseline run (`k6 run tests/load/bids.js`)
- [ ] Hitting `/metrics-demo/error` in a loop fires `alb-5xx-high` → email received
- [ ] Logs Insights query returns slowest requests with request_id

---

## Phase 8 — CI/CD with blue/green & automated rollback · branch `phase-08-cicd`

```
Implement modules/codedeploy (ECS app + deployment group, blue/green target groups, prod + test listeners,
rollback on failure and on the alb-5xx-high and api-p95-high alarms, a lightweight canary/linear config
suitable for demos) and an AfterAllowTestTraffic hook Lambda that runs smoke checks against :8443.
Write .github/workflows/ci.yml, infra-plan.yml (plan as PR comment) and deploy.yml (OIDC role,
build/scan/push, render task def with new image + GIT_SHA + DEPLOY_COLOR, CodeDeploy deploy, wait).
Extend the github-deploy role with exactly the permissions these workflows need. Write
docs/runbooks/03-release-and-rollback.md.
```

**Acceptance**
- [ ] Merge to main → pipeline deploys; `/version` flips SHA and color (blue→green)
- [ ] k6 `during-deploy` scenario shows ~0 failed requests during cutover (save the summary)
- [ ] Deploying an image that returns 500 on `/` → alarm → CodeDeploy **auto-rollback** (screenshot)
- [ ] No AWS access keys exist in GitHub secrets

---

## Phase 9 — DNS, HTTPS & failover · branch `phase-09-dns-failover`

```
Implement modules/dns: hosted zone for var.subdomain (output the NS records I must add at my parent DNS),
ACM DNS validation, `app` failover records (PRIMARY alias to ALB with health check on /healthz, SECONDARY
alias to a CloudFront distribution serving maintenance.html from a private S3 bucket via OAC).
Lower TTLs as needed. Write docs/runbooks/04-cutover.md covering the legacy->AWS DNS cutover and rollback.
```

**Acceptance**
- [ ] `https://app.lab.<domain>/version` valid cert, TLS 1.2+ (`curl -vI`)
- [ ] Scale api to 0 → health check fails → maintenance page served; scale back → primary restored. Record timings.

---

## Phase 10 — Resilience, performance & cost review · branch `phase-10-resilience`

```
Write scripts/chaos.ps1 with subcommands: kill-az-tasks -Az us-east-1a, terminate-worker-host,
rds-failover, waf-probe. For each, run k6 in parallel, capture timings and error rates, and append results
to docs/results.md as a table. Run a ramp test to prove API autoscaling (show ECS events). Run a point-in-time
restore drill to a new instance and record RTO. Produce scripts/cost-check.ps1 using Cost Explorer
(group by service, last 7 days) and add a cost section to docs/results.md. Then list the top 5
improvements for a production version.
```

**Acceptance**
- [ ] `docs/results.md` has measured numbers for every NFR in spec §6
- [ ] Autoscaling observed (2 → ≥4 tasks) and scale-in afterwards
- [ ] PITR drill RTO recorded

---

## Phase 11 — Showcase · branch `phase-11-showcase`

```
Using docs/SHOWCASE.md as the brief, write README.md: problem, before/after diagrams (Mermaid + PNG),
architecture walkthrough by tier, key decisions linking to ADRs, results table from docs/results.md,
screenshots section (placeholders with exact filenames I need to capture), cost notes, how to run,
how to tear down, lessons learned, and a short "Built with Claude Code" section describing the workflow.
Keep it scannable; no marketing fluff.
```

**Acceptance**
- [ ] A stranger can clone, read README, and run `up.ps1` successfully
- [ ] All screenshots captured; repo pinned on your GitHub profile
- [ ] Final `destroy.ps1` run; Cost Explorer shows spend stopped next day

---

## Stretch goals (pick any)
- AWS DMS full-load + CDC for near-zero-downtime DB cutover
- RDS Proxy for Lambda connection pooling
- AWS Backup plan with cross-region copy
- ECS Service Connect between api and worker
- Graviton (arm64) images + cost comparison
- OpenTelemetry/ADOT collector with X-Ray traces end to end
- Terraform `terraform test` suites and Infracost in PR comments
- Second region pilot-light DR
