# Lab M8.08 - Architecting a Secure Cloud Environment

## What I built
Implemented a security baseline on AWS from scratch using CLI:
least-privilege security groups, VPC Flow Logs, EBS default encryption,
and CloudTrail — all verified with a test EC2 instance.

## Security Controls

| Control | Status |
|---------|--------|
| Security Group - SSH from my IP only | Active |
| VPC Flow Logs - ALL traffic to CloudWatch | Active |
| EBS Encryption by default | Enabled |
| CloudTrail - multi-region trail | Logging |

## Verification

- Launched EC2 with the secure security group
- SSH connection confirmed
- RunInstances event visible in CloudTrail
- SSH ACCEPT event visible in VPC Flow Logs
- EBS volume encrypted automatically

## Why This Matters

IBM Cost of a Data Breach report shows breaches detected within 200 days
cost $1.1 million less than those detected later. The difference is logging
and monitoring — which is exactly what this baseline builds.

## Screenshots

- screenshots/security-group-rules.png
- screenshots/flow-logs-active.png
- screenshots/ebs-encryption-enabled.png
- screenshots/cloudtrail-active.png
- screenshots/cloudtrail-runinstances-event.png