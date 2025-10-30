# Compliance Automation on AWS (Terraform + AWS Config + SSM)

Professional, production-style framework to detect non-compliant resources and auto-remediate using SSM Automation runbooks - with alerts and reporting.

![Architecture](assets/architecture.png)

## What's included
- AWS Config: managed rules (SSH open, S3 encryption, CloudTrail) + custom Lambda rules
- EventBridge -> SSM Automation targets to fix findings automatically
- 5 Runbooks: RevokeOpenSSHIngress, EnableS3DefaultEncryption, EnsureEc2RequiredTags, ReEnableCloudTrail, QuarantineOverPermissiveIamRole
- Alerts via SNS (email); weekly CSV report in S3
- Makefile + CI (fmt/validate)

## Quickstart

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# set: region, sns_email
terraform init
terraform apply -auto-approve
```
Confirm the SNS email subscription.

Register runbooks (YAML documents):
```bash
./scripts/register_runbooks.sh <region>
```

## Flow example (SSH -> auto-revoke)
![Flow](assets/flow-ssh.png)

## Repo layout
```
assets/                  # diagrams for GitHub & LinkedIn
lambda/                  # custom config rules + weekly report
ssm-runbooks/            # 5 automation documents (YAML)
terraform/               # infra (Config, EventBridge, IAM, S3, SNS, etc.)
.github/workflows/       # CI
scripts/                 # helper scripts
```

## Cleanup
```bash
cd terraform
terraform destroy -auto-approve
```

---

### LinkedIn caption (copy/paste)

Shipped a hands-on Compliance Automation Framework on AWS.
Stack: Terraform, AWS Config (managed + custom), EventBridge -> SSM Automation runbooks, Lambda, SNS.
Auto-remediations demoed: open SSH revoked, S3 encryption enforced, EC2 tags added, CloudTrail re-enabled, IAM role quarantined.
Extras: weekly compliance CSV in S3 + email alerts.
Repo: <your GitHub link> - happy to share notes with anyone building security guardrails on AWS.
