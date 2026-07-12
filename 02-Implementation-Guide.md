# Implementation Guide

## Phase 1 - Aurora
- Create Aurora PostgreSQL cluster
- Create sample database
- Create users
- Verify connectivity

## Phase 2 - Enable Database Activity Streams
- Enable DAS
- Configure KMS key
- Verify Kinesis stream creation

## Phase 3 - Generate Activity
Execute:
```sql
CREATE TABLE demo(id int);
INSERT INTO demo VALUES(1);
UPDATE demo SET id=2;
DELETE FROM demo;
SELECT * FROM demo;
DROP TABLE demo;
```

## Phase 4 - Lambda
Responsibilities:
- Read Kinesis event
- Decrypt payload
- Parse JSON
- Classify
- Store in S3

Suggested folder layout:
```text
audit/
 ├── ddl/
 ├── dml/
 ├── query/
 ├── auth/
 ├── admin/
 └── errors/
```

## Phase 5
- Create Athena external tables
- Validate queries

## Phase 6
- Build QuickSight dashboards

## Phase 7
- Configure SNS alerts for critical events

## Phase 8
- Integrate SIEM / AI
