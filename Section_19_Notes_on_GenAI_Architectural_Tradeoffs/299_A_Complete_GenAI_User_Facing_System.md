# 299. A Complete GenAI User-Facing System

The exam asks how services **fit together** into larger applications, and a production system is **more than just Bedrock**. This example comes from [Generative AI Application Builder on AWS](https://docs.aws.amazon.com/solutions/latest/generative-ai-application-builder-on-aws/architecture-overview.html), a set of **CloudFormation templates** for common GenAI patterns.

*Original diagram: course slides, page 656. The numbers below follow it.*

## 1. Loading the app and signing in

```mermaid
flowchart TB
    U["Business users"] -->|"1"| C["Client<br/>web or mobile app"]
    C -->|"2 load the UI"| CF["CloudFront"]
    CF --> S3["S3<br/>web app files"]
    C -->|"sign in"| COG["Amazon Cognito<br/>issues a JWT"]
    C -->|"connect with the token"| WS["API Gateway<br/>WebSocket endpoint"]
    WS -->|"3"| AUTH["Lambda authorizer"]
    AUTH -->|"4 validate the JWT"| COG
    AUTH -->|"5 look up permissions"| POL["DynamoDB<br/>policy store"]
```

- **Static content** (HTML, images, code) sits in **S3** behind **CloudFront**, for scale.
- Users are **authenticated** because the application handles data tied to a person.
- Cognito is not the front door: requests arrive through **API Gateway**. A **custom Lambda authorizer** checks the **Cognito token** and reads from **DynamoDB** which **policies** apply to that user.

## 2. Answering a request

```mermaid
flowchart TB
    C["Client"] -->|"request"| WS["API Gateway<br/>WebSocket"]
    WS --> Q["SQS FIFO queue"]
    Q --> L["Lambda<br/>LangChain orchestrator"]
    L -->|"into the VPC"| ENI["Network interface<br/>private subnet"]
    ENI --> GWE["Gateway endpoint"]
    ENI --> IFE["Interface endpoint"]
    GWE -->|"6"| CFG["DynamoDB<br/>configuration store"]
    IFE -->|"7"| BR["Bedrock Agent"]
    L -.->|"8 stream the answer"| WS
    WS -.-> C
```

- The **SQS queue** buffers requests if Lambda falls behind or traffic surges.
- The **orchestrator** here is **LangChain**; **Bedrock Flows**, **Strands Agents** or another framework could do the same job.
- It may also fetch context from **DynamoDB**, **Kendra** or a **Bedrock Knowledge Base**.
- The answer is **streamed back** over the **WebSocket** connection.

## 3. Feedback and monitoring

```mermaid
flowchart TB
    C["Client"] -->|"10 send feedback"| WAF["AWS WAF web ACL"]
    WAF --> API["API Gateway<br/>REST endpoint"]
    API -->|"11a"| L["Lambda"]
    L -->|"through the VPC<br/>gateway endpoint"| FB["S3<br/>11b feedback store"]
    VPC["VPC"] -->|"9 interface endpoint"| CW["CloudWatch"]
```

- Users rate the quality of answers; the feedback is stored in **S3** for later analysis.
- **WAF** protects the feedback API, for example against flooding.
- **CloudWatch** logs activity for **auditing and debugging**.

## Network layout

| Element | Role |
|---|---|
| **One region, two Availability Zones** | Resilience; the whole stack could be duplicated in more regions |
| **VPC** with public and private subnets | Keeps the traffic to back-end services controlled |
| **NAT gateway** (public subnet) and **internet gateway** | Outbound internet access |
| **Gateway endpoints** | Private access to **S3** and **DynamoDB** |
| **Interface endpoints** | Private access to other services, such as **Bedrock** and **CloudWatch** |

## Exam takeaways

1. **Static UI** → **S3 + CloudFront**.
2. **Custom token check at API Gateway** → **Lambda authorizer** with **Cognito**.
3. **Absorb traffic spikes** → **SQS** between API Gateway and Lambda.
4. **Stream answers to the client** → **WebSocket** API.
5. **Reach AWS services privately** → **VPC endpoints**; **protect a public API** → **WAF**.
