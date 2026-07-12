# Aurora Database Activity Streams Monitoring Platform

## Purpose
This document describes the overall architecture, goals, components, data flow, AWS services, phases, and success criteria for building an Aurora PostgreSQL Database Activity Streams (DAS) monitoring platform.

## Objectives
- Capture Aurora DAS events
- Classify audit events
- Store categorized events in Amazon S3
- Query using Athena
- Visualize using QuickSight
- Generate alerts using SNS
- Provide a foundation for SIEM and AI integration

## High-Level Architecture
```text
Aurora PostgreSQL
      │
Database Activity Streams
      │
 Amazon Kinesis
      │
    Lambda
      │
 ┌────┼──────────────┐
 │    │              │
DDL  DML     Authentication
 │    │              │
 └────┼──────────────┘
      │
      S3
      │
 Athena
      │
QuickSight / SNS / SIEM
```

## AWS Services
|Service|Purpose|
|---|---|
|Aurora PostgreSQL|Database|
|Database Activity Streams|Audit source|
|Kinesis|Streaming|
|Lambda|Classification|
|S3|Storage|
|Athena|Analytics|
|QuickSight|Dashboards|
|SNS|Alerts|
|CloudWatch|Monitoring|
|KMS|Encryption|

## Project Phases
1. Aurora setup
2. Enable DAS
3. Inspect raw events
4. Build Lambda classifier
5. Store in S3
6. Athena analytics
7. Dashboards
8. Alerting
9. AI enhancements

## Success Criteria
- Events captured
- Events classified
- Data queryable in Athena
- Dashboards available
- Critical alerts generated
