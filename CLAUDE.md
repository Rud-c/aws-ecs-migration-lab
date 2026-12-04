# CLAUDE.md — AWS ECS Migration Lab ("CloudLift")

> Claude Code reads this file at the start of every session in this repo. Keep it accurate.
> Full requirements live in `docs/PROJECT_SPEC.md`. The phased build order lives in `docs/BUILD_PLAN.md`.
> When the two disagree with this file, ask the human before proceeding.

## 1. What this project is

A portfolio-grade practice project: migrate a legacy, single-server web application ("Harbor Goods",
a fictional marketplace with auctions/bidding, rewards and revenue reporting) from a single VM running
Docker Compose to a production-style, multi-AZ AWS architecture:

- **VPC** across `us-east-1a` and `us-east-1b` with public, private-app and private-data subnets
- **Public tier:** Application Load Balancer (ALB) + AWS WAF + NAT Gateway
- **App tier:** Amazon ECS — one cluster with an **EC2 Auto Scaling capacity provider** (the "node" workloads)
  and **Fargate** (the "application" workloads), with service auto scaling
- **Network tier:** Amazon API Gateway (HTTP API) fronting the SaaS pay tier; route tables per tier
- **SaaS pay tier:** AWS Lambda functions `rewards` and `revenue`
- **Identity:** Amazon Cognito user pool ("Identity Manager")
- **Data tier:** Amazon RDS for PostgreSQL **Multi-AZ**, encrypted with KMS, automated backups
- **Storage:** S3 for application files, logs and encrypted backups (SSE-KMS)
- **DNS:** Route 53 with health checks and **failover routing**
- **Security:** IAM least privilege, security groups, KMS at rest, TLS in transit
- **Observability:** CloudWatch logs, metrics, Container Insights, dashboards, alarms → SNS
- **Delivery:** GitHub Actions (OIDC, no static keys) → ECR → **CodeDeploy blue/green** with automated rollback

The human is an experienced infrastructure engineer (Oracle DBA background, AWS + Azure certified) who is
using this project to practise Claude Code and to showcase the result publicly. Explain *why* for
non-obvious design choices; skip explanations of basics.

## 2. Environment

- **Workstation OS:** Windows 11, **PowerShell 7** (`pwsh`). Write every shell command for PowerShell.
  - Use `;` or separate lines, not `&&` chaining in docs aimed at Windows PowerShell 5.1.
  - Helper scripts go in `scripts/*.ps1`. Do not add bash-only scripts unless also providing a `.ps1`.
  - Paths in docs use forward slashes inside Terraform/Docker, backslashes only in PowerShell examples.
- **Tools:** Git, Docker Desktop (WSL2 backend), AWS CLI v2, Terraform 1.17.x (modules pin `required_version = ">= 1.11"`,
  the first release where S3 native locking is GA), Python 3.12, Node 20+ (for Claude Code), k6, GitHub CLI,
  tflint, Trivy, pre-commit 4.x, checkov 3.4.x (via pipx — see the invocation note in §4).
- **AWS:** single sandbox account, region `us-east-1`, profile name `cloudlift-dev` (IAM Identity Center / SSO).
  Always pass `--profile cloudlift-dev` or rely on `$env:AWS_PROFILE = "cloudlift-dev"`.
- **Terraform state:** S3 backend with native lockfile (`use_lockfile = true`), bucket created by `infra/bootstrap`.
- **DNS:** delegated subdomain `lab.cheonwitech.com`; parent zone stays at the human's registrar (4 NS records added there
  by hand). The Route 53 hosted zone lives in `infra/bootstrap` so `destroy.ps1` never changes its NS set.

## 3. Repository layout (target)

```
CLAUDE.md                     # this file
README.md                     # public-facing showcase README (written in the final phase)
.claude/settings.json         # Claude Code permissions for this repo
docs/
  PROJECT_SPEC.md             # requirements — source of truth
  BUILD_PLAN.md               # phases, prompts, acceptance checks
  PREREQUISITES.md            # accounts, tools, cost guardrails
  SHOWCASE.md                 # how to present the finished work
  adr/                        # Architecture Decision Records (NNNN-title.md)
  runbooks/                   # data-migration, cutover, rollback, az-failure, teardown
  diagrams/                   # architecture.mmd (+ exported PNG)
  img/                        # showcase screenshots (filenames in SHOWCASE.md §1)
  results.md                  # measured NFR results (Phase 10)
app/
  legacy/                     # "before" state: docker-compose.yml (api + worker + postgres + nginx)
  api/                        # FastAPI service: auctions, bids, users, health  (runs on Fargate)
  worker/                     # bid-settlement + cron jobs                         (runs on ECS EC2 capacity)
  web/                        # minimal static front end served by api at /
  migrate/                    # one-off image: pg_restore into RDS + reconcile.sql; also runs Alembic pre-deploy
lambdas/
  rewards/                    # SaaS pay tier — loyalty points
  revenue/                    # SaaS pay tier — revenue reports
  codedeploy_hook/            # AfterAllowTestTraffic smoke checks against :8443
infra/
  bootstrap/                  # state bucket, KMS key for state, Route 53 hosted zone, GitHub OIDC provider,
                              # github-deploy role (main only) + github-plan role (PRs, read-only)
  modules/                    # network, security, kms, s3, rds, ecr, ecs_cluster, ecs_service,
                              # alb, waf, cognito, apigw_lambda, observability, dns, codedeploy, budgets
  envs/dev/                   # root module wiring modules together; terraform.tfvars.example
.github/workflows/            # ci.yml, infra-plan.yml, deploy.yml
scripts/                      # *.ps1 helpers: bootstrap, build-push, deploy, migrate-data, chaos, destroy
tests/
  unit/  integration/  smoke/  load/ (k6)
```

## 4. Commands (PowerShell)

```powershell
# local legacy stack
docker compose -f app/legacy/docker-compose.yml up -d --build
pytest -q app/api/tests

# lint / format
ruff check app lambdas ; ruff format app lambdas
terraform -chdir=infra/envs/dev fmt -recursive
terraform -chdir=infra/envs/dev validate
tflint --init ; tflint --recursive                    # config in .tflint.hcl (aws ruleset pinned)
pre-commit run --all-files                            # ruff, terraform fmt, tflint, checkov, gitleaks, EOF

# checkov: the pipx launcher (checkov.exe) is broken on this workstation — call the venv's python directly,
# or rely on the pre-commit hook (which uses its own venv).
& "C:\Users\rudri\AppData\Local\pipx\pipx\venvs\checkov\Scripts\python.exe" -m checkov.main -d infra --quiet

# infra
terraform -chdir=infra/envs/dev init
terraform -chdir=infra/envs/dev plan -out tfplan
terraform -chdir=infra/envs/dev apply tfplan          # HUMAN RUNS OR APPROVES — see guardrails

# images
./scripts/build-push.ps1 -Service api -Tag (git rev-parse --short HEAD)

# smoke + load
./scripts/smoke.ps1 -BaseUrl https://app.<domain>
k6 run tests/load/bids.js
```

## 5. Guardrails — follow strictly

1. **Never run `terraform apply`, `terraform destroy`, `aws ... delete-*`, or any command that creates billable
   resources without showing the plan summary and getting an explicit "yes" from the human.** Never use
   `-auto-approve`.
2. **Cost awareness.** NAT Gateway, ALB, RDS Multi-AZ, WAF and EC2 bill by the hour. Every phase that adds
   such a resource must state it. Support `var.lab_mode = true` (default) which picks the smallest sizes,
   a single NAT Gateway, 1-day log retention, and `deletion_protection = false` so the stack tears down cleanly.
   Lab mode also sets: S3 `force_destroy = true`, Secrets Manager `recovery_window_in_days = 0`, KMS 7-day
   deletion window, no ECS managed termination protection, and every log group pre-created in Terraform.
   `var.rds_multi_az` (default `false`) is separate from lab mode; turn it on for resilience sessions.
   Monthly AWS Budget: **$50** (`modules/budgets` is the source of truth; alert email lives only in the untracked tfvars).
   Remind the human to run `./scripts/destroy.ps1` at the end of each working session.
3. **No secrets in Git.** No access keys anywhere. DB credentials live in Secrets Manager (RDS-managed master
   password). `.env`, `*.tfvars` (except `*.tfvars.example`), `*.tfstate*`, `tfplan` are git-ignored.
4. **Least privilege.** No `"Action": "*"` or `"Resource": "*"` in IAM unless the AWS API requires it; comment why.
5. **Everything is code.** No console click-ops except: creating the AWS account, enabling IAM Identity Center,
   and buying/delegating a domain. If you need a manual step, write it into the relevant runbook.
6. **Tag everything** via provider `default_tags`: `Project=cloudlift`, `Env=dev`, `Owner=rudric`, `ManagedBy=terraform`.
7. **Small, reviewable changes.** One phase per branch (`phase-NN-name`), conventional commits
   (`feat(infra): ...`, `fix(api): ...`). Run fmt/validate/tflint/checkov/tests before saying a phase is done.
8. **Verify, don't assume.** After an apply, prove the outcome with an AWS CLI command or a curl/smoke test and
   show the output. A phase is done only when its acceptance checks in `docs/BUILD_PLAN.md` pass.
9. **Write an ADR** in `docs/adr/` for every meaningful choice (e.g. EC2 vs Fargate split, CodeDeploy vs rolling).
10. Ask before adding a new AWS service, a new third-party dependency, or anything not in `docs/PROJECT_SPEC.md`.

## 6. Conventions

- **Terraform:** AWS provider `~> 6.0` (pin exact minor in `.terraform.lock.hcl`), one module per concern,
  `variables.tf` / `outputs.tf` / `main.tf` / `versions.tf` per module, every variable has `description` and `type`,
  validations where sensible. Prefer `for_each` over `count`. Names: `${var.project}-${var.env}-<thing>`.
- **Python:** 3.12, FastAPI, SQLAlchemy 2.x + Alembic, pydantic v2, pytest, ruff. Structured JSON logs to stdout
  with `request_id`, `service`, `level`. Health endpoints: `GET /healthz` (liveness), `GET /readyz` (checks DB).
- **Containers:** multi-stage Dockerfiles, non-root user, `HEALTHCHECK`, pinned base image digests, image scan on push.
- **Lambdas:** Python 3.12, one handler per function, packaged by Terraform `archive_file`, X-Ray tracing on.
- **Docs:** Markdown, Mermaid for diagrams, runbooks written as numbered steps with expected output.

## 7. Network plan (do not change without an ADR)

| Tier          | us-east-1a      | us-east-1b      | Route to internet        |
|---------------|-----------------|-----------------|--------------------------|
| VPC           | 10.20.0.0/16    |                 |                          |
| Public        | 10.20.0.0/24    | 10.20.1.0/24    | Internet Gateway         |
| Private app   | 10.20.10.0/24   | 10.20.11.0/24   | NAT GW (1 in lab mode, 1 per AZ otherwise) |
| Private data  | 10.20.20.0/24   | 10.20.21.0/24   | none                     |

VPC endpoints (gateway): S3. Interface endpoints (optional, off in lab mode to save cost): ECR api/dkr, Logs, Secrets Manager, KMS.

## 8. Definition of done (whole project)

See `docs/PROJECT_SPEC.md` §12. In short: one-command bring-up and tear-down, HTTPS app behind WAF,
Multi-AZ survives an AZ-style failure test, blue/green deploy with a demonstrated automatic rollback,
dashboards + alarms firing to email, data migrated from the legacy stack with row counts reconciled,
and a public README with diagram, screenshots and results.
