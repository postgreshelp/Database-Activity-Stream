# Validation and Testing

## Test Matrix

|Scenario|Expected Result|
|---|---|
|CREATE TABLE|DDL event|
|ALTER TABLE|DDL event|
|DROP TABLE|DDL event|
|INSERT|DML event|
|UPDATE|DML event|
|DELETE|DML event|
|SELECT|Query event|
|Login|Authentication event|
|Failed Login|Authentication failure|
|GRANT|Admin event|

## Validation Steps
1. Verify DAS enabled.
2. Verify Kinesis receives events.
3. Verify Lambda execution.
4. Verify S3 objects created.
5. Query data using Athena.
6. Confirm dashboards update.
7. Confirm SNS alerts.

## Troubleshooting
- No events → Verify DAS enabled.
- Lambda errors → Check CloudWatch Logs.
- No S3 objects → Verify IAM permissions.
- Athena errors → Check partitions and schema.
