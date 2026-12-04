# AWS ECS Migration Lab (CloudLift)

> Work in progress. This README is rewritten in Phase 11 (see `docs/BUILD_PLAN.md`).

Migrating a legacy single-server marketplace app ("Harbor Goods") to a multi-AZ AWS platform:
VPC · ALB + WAF · ECS (EC2 + Fargate) · RDS Multi-AZ · Cognito · API Gateway + Lambda · Route 53 failover ·
KMS · CloudWatch · GitHub Actions OIDC → CodeDeploy blue/green — all in Terraform, built with Claude Code.

Start here:
1. `docs/PREREQUISITES.md` — accounts, tools, AWS profile
2. `CLAUDE.md` — project rules Claude Code follows
3. `docs/PROJECT_SPEC.md` — requirements and architecture
4. `docs/BUILD_PLAN.md` — 11 phases with prompts and acceptance checks
5. `docs/SHOWCASE.md` — screenshots, results table, post template, demo script
