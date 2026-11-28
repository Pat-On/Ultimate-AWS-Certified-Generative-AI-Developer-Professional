# 227. AWS Secrets Manager - Hands On

Used to rotate, manage and retrieve secrets through their life cycle.

**Pricing:** 30-day free trial, then **$0.40 per secret per month** and **$0.05 per 10,000 API calls**. To stay free, delete any secret you create.

## Store a secret

1. Choose the **secret type**: credentials for **Amazon RDS**, DocumentDB, Redshift or another database, or **other type of secret**.
2. Enter **key / value pairs** (demo: `MySecretKey`, `API_KEY`), or edit them as a **JSON document**.
3. Choose the **encryption key**: the default or your own **KMS key**.
4. Name it (demo: `prod/my-secret`).
5. Optional **resource policy** (JSON, like an S3 bucket policy): controls who can access the secret, including **other AWS accounts**.
6. Optional **replication** to other regions, each with its encryption key.
7. Optional **automatic rotation**: set the schedule and the **Lambda rotation function**.
8. Review. The console offers **sample code** to retrieve the secret from your application.

Only callers with the right **IAM permissions** can read a secret. The demo cancels before creating it.

## RDS credentials

Enter a username and password and pick the database. Those credentials are used to **log in**, and when the secret is **rotated, the database is updated** as well.

## Exam takeaways

1. Rotating an **RDS** secret also **updates the database** credentials.
2. A **resource policy** can grant **cross-account** access to a secret.
