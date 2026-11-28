# 226. AWS Secrets Manager

A newer service for **storing secrets**, mostly meant for **RDS integration**.

## What sets it apart from SSM Parameter Store

- **Forced rotation** of secrets every *X* days.
- **Automatic generation** of the new secret on rotation, by a **Lambda function** you define.
- **Integrated with databases**: Amazon **RDS** (MySQL, PostgreSQL, SQL Server) and **Aurora**, among others. The database username and password are stored in Secrets Manager and can be rotated.
- Secrets are encrypted with **KMS**.

## Multi-region secrets

- **Replicate** a secret from a primary region to other regions; Secrets Manager keeps the **read replicas in sync**.
- A replica can be **promoted** to a standalone secret, for example if the primary region has a problem.
- Use cases: **multi-region apps**, **disaster recovery**, and **replicated RDS databases** that use the same secret in each region.

## Exam takeaways

1. **Secrets with automatic rotation**, especially for **RDS or Aurora** → **Secrets Manager**.
2. Rotation uses a **Lambda function**; encryption uses **KMS**.
3. **Same secret in several regions** → **multi-region secrets**.
