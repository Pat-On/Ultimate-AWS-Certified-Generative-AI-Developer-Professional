# 302. Simplified Internal and User-Facing Architectures

Two building-block designs. Logging, auditing (**CloudTrail**, **CloudWatch**) and VPC layout are left out for clarity.

*Original diagrams: course slides, pages 662–663.*

## Internal: legal Q&A chatbot

```mermaid
flowchart TB
    U["Employees"] --> API["API Gateway"]
    API --> L["Lambda<br/>orchestration"]
    L -->|"authenticate"| COG["Amazon Cognito"]
    L --> BR["Amazon Bedrock<br/>retrieval and generation"]
    BR -->|"retrieve, with user context"| K["Amazon Kendra"]
    K --> S3["Amazon S3"]
    K --> SP["SharePoint"]
```

| Decision | Reason |
|---|---|
| **No CloudFront or WAF** | Internal use only: no massive scale and no outside attackers expected |
| **Cognito** | Legal data needs a trail of who asked; a user profile with **permissions** is passed along |
| **Kendra** | **Document-level access control** and **SharePoint** integration |
| **User context passed to Kendra** | So each user only retrieves documents they may see |

## Customer-facing chatbot

```mermaid
flowchart TB
    U["Public users"] --> WAF["AWS WAF"]
    WAF --> CF["CloudFront"]
    CF --> API["API Gateway"]
    API --> L["Lambda<br/>orchestration"]
    L --> BR["Amazon Bedrock<br/>with Guardrails if required"]
    BR --> OS["OpenSearch<br/>probably Serverless"]
    L -.->|"optional"| OTHER["Other databases,<br/>OpenSearch directly, Kendra"]
    L -.->|"optional sign-in"| COG["Amazon Cognito"]
```

- **WAF and CloudFront** guard against bots that would run up the bill.
- **CloudFront** can also **cache** some API responses, which saves model **token cost**.
- Add **Cognito** if personal data is involved, or simply to control who may call an expensive model.
- **Guardrails** block harmful requests and responses.

> **Outside the course:** the diagram shows traffic passing through WAF and then CloudFront. In AWS terms, the WAF web ACL is **attached to** the CloudFront distribution (see lecture 229).

## Do not forget ingestion

One way to get data into the vector store:

```mermaid
flowchart TB
    S3["S3<br/>new or changed data"] --> EB["EventBridge"]
    EB --> L["Lambda"]
    L -->|"create embeddings"| BR["Amazon Bedrock"]
    L -->|"store vectors"| OS["OpenSearch"]
```

## Internal vs customer-facing

| | **Internal** | **Customer-facing** |
|---|---|---|
| Edge protection | Not needed in this example | **WAF + CloudFront** |
| Sign-in | **Cognito** | Cognito when data or cost calls for it |
| Retrieval | **Kendra** (ACLs, SharePoint) | **OpenSearch** knowledge base |
| Main worry | **Who may see which document** | **Abuse, cost, harmful content** |

## Exam takeaways

1. **Internal documents with permissions** → **Cognito + Kendra**.
2. **Public chatbot** → **WAF, CloudFront, API Gateway, Lambda, Bedrock**.
3. **Event-driven ingestion** → **S3 → EventBridge → Lambda → Bedrock embeddings → OpenSearch**.
