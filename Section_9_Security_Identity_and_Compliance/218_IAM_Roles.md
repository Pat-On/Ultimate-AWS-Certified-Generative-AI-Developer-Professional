# 218. IAM Roles

Some **AWS services act on your behalf**, so they need permissions. An **IAM role** is like a user, but meant for **AWS services**, not people.

Example: an **EC2 instance** uses its role to call AWS; the call succeeds if the role's permissions allow it.

## Common roles

- **EC2 instance roles**
- **Lambda function roles**
- Roles for **CloudFormation**

## Exam takeaways

1. A service needs to access AWS → give it a **role**.
