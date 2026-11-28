# 219. IAM Roles - Hands On

Some roles may already exist in the account.

## Create a role for EC2

1. IAM → **Roles** → create.
2. Trusted entity type: **AWS service** (one of five types, and the one to know here).
3. Service and use case: **EC2**.
4. Attach a policy: **`IAMReadOnlyAccess`**.
5. Name it (demo: `DemoRoleForEC2`) and check the **trusted entity**: the **EC2 service may assume the role**.

The role is used later, in the EC2 section.

## Exam takeaways

1. A role has a **trusted entity** (who may assume it) and **permission policies** (what it may do).
