# 221. AWS Control Tower

Easy way to **set up and govern** a secure, compliant **multi-account** environment based on best practices. It uses **AWS Organizations** to create the accounts.

## Benefits

- Set up the environment **in a few clicks**
- **Automate policy management** with **guardrails**
- **Detect violations** and **remediate** them
- **Monitor compliance** on a dashboard

## Guardrails

| Type | Purpose | Uses | Example |
|---|---|---|---|
| **Preventive** | **Stop** actions | **Service Control Policies (SCPs)** | Allow only `us-east-1` and `eu-west-2` in all accounts |
| **Detective** | **Find** non-compliance | **AWS Config** | Identify **untagged resources** |

Detective flow: **Config** rules in every member account → non-compliant → **SNS** (notify the administrator) → **Lambda** remediates, for example by adding the tags.

## Exam takeaways

1. **Preventive = SCP**, **detective = AWS Config**.
2. Governed multi-account setup → **Control Tower**.
