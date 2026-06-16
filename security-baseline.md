cat > security-baseline.md << EOF
# AWS Security Baseline — Verification Report

**Date:** $(date -u +"%Y-%m-%dT%H:%M:%SZ")
**Engineer:** dieciocho
**Account ID:** $ACCOUNT_ID
**Region:** $REGION

---

## Controls Implemented

| Control | Description | Status | Command to Verify |
|---|---|---|---|
| Least-privilege SG | SSH from $MY_IP/32 only | ✅ Active | aws ec2 describe-security-groups --group-ids $SG_ID |
| VPC Flow Logs | ALL traffic captured to CloudWatch | ✅ Active | aws ec2 describe-flow-logs |
| EBS encryption by default | New volumes auto-encrypted | ✅ Enabled | aws ec2 get-ebs-encryption-by-default |
| CloudTrail | All API calls logged to S3 | ✅ Logging | aws cloudtrail get-trail-status --name lab-m8-08-security-trail |

---

## Resources Created

- Security Group: $SG_ID
- VPC Flow Logs: /aws/vpc/flow-logs (CloudWatch)
- CloudTrail: lab-m8-08-security-trail → s3://$TRAIL_BUCKET
- EC2 Instance: i-0a057e956c21baf7f (13.220.40.59)

---

## Test Results

- SSH connection to EC2 instance: ✅ Successful
- SSH ACCEPT event visible in VPC Flow Logs: ✅ Confirmed
- RunInstances event visible in CloudTrail: ✅ Confirmed
- EBS volume on instance is encrypted: ✅ Default encryption enabled before launch

---

## Security Design Decisions

| Decision | Rationale |
|---|---|
| SSH restricted to /32 | Least-privilege: no wider than necessary |
| ALL traffic type in Flow Logs | Capture both accepted and rejected traffic for full visibility |
| Multi-region trail | CloudTrail covers all regions not just the one you are working in |
| 30-day log retention | Balance between cost and forensic investigation windows |
EOF