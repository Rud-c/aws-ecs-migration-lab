# Prerequisites — everything you need before Phase 1

Work top to bottom. Tick each box. Commands are PowerShell 7 on Windows.

## A. Accounts

| # | Item | Why | Notes |
|---|------|-----|-------|
| A1 | **AWS account** dedicated to this lab | Isolation + easy cleanup | Use a separate account (or an AWS Organizations member account) — not your employer's. |
| A2 | **Root user MFA**, no root access keys | Security baseline | Then never use root again. |
| A3 | **IAM Identity Center** user `rudric-admin` with `AdministratorAccess` permission set + MFA | Daily work without long-lived keys | `aws configure sso` uses this. |
| A4 | **AWS Budgets** alert (e.g. monthly cost budget with 50/80/100% email alerts) | Protect against forgotten resources | Can also be created by Terraform in `modules/budgets`. |
| A5 | **GitHub account** + new repo `aws-ecs-migration-lab` (public for showcase) | CI/CD + portfolio | Enable Dependabot + secret scanning. |
| A6 | **Domain** for HTTPS + Route 53 failover | ACM cert + DNS demo | Recommended: delegate a subdomain such as `lab.cheonwitech.com` to a new Route 53 hosted zone by adding 4 NS records at your current DNS host. No new domain purchase needed. Without a domain you can still finish everything except HTTPS-on-custom-name and failover. |
| A7 | **Claude Code** subscription access | The pair programmer | Pro/Max plan or API key. |

## B. Workstation tools (Windows)

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.PowerShell -e
winget install --id Docker.DockerDesktop -e          # enable WSL2 backend, then reboot
winget install --id Amazon.AWSCLI -e
winget install --id Hashicorp.Terraform -e
winget install --id Python.Python.3.12 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id GitHub.cli -e
winget install --id k6.k6 -e
winget install --id aquasecurity.trivy -e            # if not found, use: choco install trivy
pip install --upgrade ruff pytest checkov pre-commit
# tflint: choco install tflint   (or download release zip to a folder on PATH)
# Claude Code: follow the current install instructions at docs.claude.com (native installer or npm)
```

Verify:

```powershell
git --version; docker version; aws --version; terraform version; python --version
node --version; gh --version; k6 version; checkov --version; tflint --version; claude --version
```

Recommended VS Code extensions: HashiCorp Terraform, Python, Docker, YAML, Mermaid preview, GitHub Actions.

## C. AWS CLI profile (SSO)

```powershell
aws configure sso --profile cloudlift-dev
#   SSO start URL: (from IAM Identity Center)   SSO region: us-east-1
#   Default region: us-east-1   Output: json
aws sso login --profile cloudlift-dev
$env:AWS_PROFILE = "cloudlift-dev"
aws sts get-caller-identity
```

Add `$env:AWS_PROFILE = "cloudlift-dev"` to your PowerShell profile (`notepad $PROFILE`) if you like.

## D. One-time account hardening (can be codified in Phase 2)
- [ ] S3 Block Public Access — account level
- [ ] EBS encryption by default — `aws ec2 enable-ebs-encryption-by-default --region us-east-1`
- [ ] CloudTrail management events trail
- [ ] (Optional) GuardDuty, Security Hub with AWS Foundational Best Practices

## E. Service quotas to check (new accounts are sometimes low)
- EC2 On-Demand Standard vCPUs ≥ 8
- Elastic IPs ≥ 2 (NAT Gateways)
- Fargate On-Demand vCPU ≥ 6
- Lambda concurrent executions (`L-B99A9384`) — new accounts are often 10; reserved concurrency needs ≥ 105
- CloudFront — new accounts may need AWS verification before creating a distribution

`./scripts/preflight.ps1` (Phase 2) checks all of these read-only.

`aws service-quotas list-service-quotas --service-code ec2 --query "Quotas[?contains(QuotaName,'Standard')]"`

## F. Repo bootstrap

```powershell
cd C:\Users\rudri\projects\aws-ecs-migration-lab   # folder already created with this kit

git init -b main
gh repo create aws-ecs-migration-lab --public --source . --remote origin
git add . ; git commit -m "chore: project kit and specification" ; git push -u origin main
claude        # start Claude Code in the repo root, then paste the Kickoff prompt from BUILD_PLAN.md
```

## G. Skills this project exercises (for your résumé/LinkedIn)
AWS VPC design · ECS (EC2 + Fargate) · ALB/WAF · RDS Multi-AZ · KMS · IAM least privilege · Cognito · API Gateway + Lambda ·
Route 53 failover · CloudWatch observability · Terraform modules · GitHub Actions OIDC · CodeDeploy blue/green ·
database migration and reconciliation · resilience/chaos testing · cost governance · AI-assisted engineering with Claude Code.
