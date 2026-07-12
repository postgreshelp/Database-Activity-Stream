# Cleanup Guide

Delete resources in this order to avoid dependency issues.

1. Disable Database Activity Streams.
2. Delete Lambda.
3. Delete SNS topics.
4. Delete Athena workgroup (optional).
5. Empty S3 bucket.
6. Delete Kinesis stream.
7. Delete Aurora cluster.
8. Delete KMS key (only if no longer used).
9. Remove IAM roles created for the project.

## Cost Optimization
- Stop idle clusters.
- Apply S3 lifecycle rules.
- Delete unused CloudWatch logs.
- Remove test snapshots.
- Delete unused QuickSight datasets.

## Final Checklist
- No active Aurora clusters
- No Kinesis streams
- No Lambda functions
- Empty S3 bucket
- No SNS topics
- No unused KMS keys
