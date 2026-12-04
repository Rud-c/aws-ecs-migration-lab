# Showcase Guide — how to present the finished project

## 1. Screenshots to capture (save to `docs/img/`)
| File | What it shows |
|------|---------------|
| `01-architecture.png` | Final architecture diagram (export Mermaid or redraw in draw.io with AWS icons) |
| `02-before-after.png` | Legacy single host vs multi-AZ target, side by side |
| `03-ecs-services-two-azs.png` | ECS console: api + worker tasks spread across us-east-1a / 1b |
| `04-alb-targets-healthy.png` | Blue/green target groups with healthy targets |
| `05-codedeploy-bluegreen.png` | CodeDeploy deployment in progress: traffic shifting |
| `06-codedeploy-rollback.png` | Broken release stopped by alarm and rolled back automatically |
| `07-k6-during-deploy.png` | k6 summary: requests, p95, 0 failures during cutover |
| `08-dashboard.png` | CloudWatch dashboard during load |
| `09-alarm-email.png` | Alarm notification email |
| `10-waf-blocked.png` | WAF sampled requests showing a blocked SQLi probe |
| `11-rds-multiaz-failover.png` | RDS events: failover started/completed with timestamps |
| `12-reconciliation.png` | Data migration reconciliation output: all tables match |
| `13-route53-failover.png` | Maintenance page served during primary outage |
| `14-github-actions.png` | Green pipeline: CI → deploy |
| `15-cost-explorer.png` | Spend by service for the lab period |

## 2. README results table (fill with your measured numbers)
| Test | Target | Result |
|------|--------|--------|
| Blue/green deploy under load | 0 failed requests | … |
| Auto-rollback after bad release | < 10 min, no manual action | … |
| Loss of all tasks in one AZ | < 1 min elevated errors | … |
| RDS forced failover | app recovers automatically | … s |
| p95 latency `GET /auctions` @ 50 RPS | < 300 ms | … ms |
| Data migration | 100% rows reconciled | … |
| PITR restore drill | RTO ≤ 30 min | … min |
| Lab-mode cost | — | ~$… /day while running |

## 3. LinkedIn post template
Write it in your own voice; adjust numbers to what you measured.

> Built a hands-on AWS migration lab: moved a legacy single-server marketplace app to a multi-AZ ECS platform — fully in Terraform, built with Claude Code as my pair programmer.
>
> What's inside:
> • VPC across 2 AZs with public / app / data tiers, ALB + WAF, NAT
> • ECS with both EC2 Auto Scaling capacity and Fargate
> • RDS PostgreSQL Multi-AZ, KMS encryption everywhere, Secrets Manager
> • Cognito + API Gateway + Lambda for the rewards/revenue tier
> • Route 53 health-checked failover
> • GitHub Actions (OIDC, no keys) → CodeDeploy blue/green with alarm-based auto-rollback
>
> Results: 0 failed requests during a blue/green deploy under load, automatic rollback of a broken release in X min, app recovered from an RDS failover in X s, 100% of rows reconciled after migration.
>
> Repo + diagrams + runbooks: <link>
> #AWS #ECS #Terraform #DevOps #CloudMigration #ClaudeCode

## 4. Five-minute demo script (interviews / client calls)
1. **Problem (30 s):** legacy box, downtime deploys, no backups — show `00-assessment.md`.
2. **Architecture (60 s):** walk the diagram tier by tier, one sentence each.
3. **Live or recorded deploy (90 s):** push a commit, show `/version` flipping blue→green while k6 runs.
4. **Failure (60 s):** show the rollback screenshot and alarm email; explain the alarm thresholds.
5. **Ops & cost (45 s):** dashboard, runbooks, `destroy.ps1`, cost per day.
6. **How you worked (15 s):** CLAUDE.md guardrails, plan-mode, ADRs — you reviewed every apply.

## 5. Interview talking points (be ready to defend)
- Why ECS over EKS for this workload; why both EC2 capacity and Fargate.
- Blue/green vs rolling vs canary trade-offs; what the test listener is for.
- How Multi-AZ RDS differs from a read replica; what failover looks like to the app (DNS + reconnect).
- NAT Gateway cost and when to use VPC endpoints instead.
- KMS key policy vs IAM policy; why ALB logs need SSE-S3.
- OIDC trust conditions and why static keys in CI are a risk.
- What you'd change for production (second NAT, interface endpoints, AWS Backup, multi-account, SCPs).
- Mapping to your DBA background: Data Guard ↔ Multi-AZ, RMAN ↔ PITR/snapshots, GoldenGate ↔ DMS CDC.
