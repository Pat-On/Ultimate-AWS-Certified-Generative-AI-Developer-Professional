# 225. Amazon Macie

**Amazon Macie** is a fully managed **data security and data privacy** service that uses **machine learning** and **pattern matching** to **discover and protect sensitive data** in AWS, such as **PII** (personally identifiable information).

## How it works

```mermaid
flowchart LR
    S3["S3 buckets"] -->|"analyzed by"| M["Macie"]
    M -->|"findings"| EB["EventBridge"]
    EB --> SNS["SNS"]
    EB --> L["Lambda, ..."]
```

- Enable it in **one click** and choose the **S3 buckets** to scan.
- Its job here is finding sensitive data **in S3**.

## Exam takeaways

1. **Find PII or other sensitive data in S3** → **Macie**.
2. Findings reach other services through **EventBridge**.
