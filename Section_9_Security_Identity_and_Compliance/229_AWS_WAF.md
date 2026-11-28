# 229. AWS WAF

**AWS WAF** (Web Application Firewall) protects web applications from common web exploits at **Layer 7 (HTTP)**. Layer 4, by comparison, is TCP and UDP.

## Where it can be deployed

```mermaid
flowchart LR
    WAF["AWS WAF<br/>web ACL"] --> ALB["Application Load Balancer"]
    WAF --> APIGW["API Gateway"]
    WAF --> CF["CloudFront"]
    WAF --> AS["AppSync GraphQL API"]
    WAF --> COG["Cognito User Pool"]
    WAF -. "not possible (Layer 4)" .-x NLB["Network Load Balancer"]
```

**Remember this list:** the exam may offer WAF on a **Network Load Balancer**, which is not possible.

## Web ACLs and rules

A **web ACL** (web access control list) holds the rules.

| Rule on | Use |
|---|---|
| **IP set** | Filter by IP address; **up to 10,000 addresses** per set, use more rules for more |
| **HTTP headers, body, URI strings** | Block common attacks such as **SQL injection** and **cross-site scripting (XSS)** |
| **Size constraints** | Limit request size, e.g. to 2 MB |
| **Geo match** | Allow or block **countries** |
| **Rate-based rules** | Count requests per IP, for **DDoS** protection |

- Web ACLs are **regional**, except for **CloudFront**, where they are **global**.
- A **rule group** is a **reusable set of rules** that can be added to several web ACLs.

> **Outside the course:** a rate-based rule counts requests over a **time window**, so a limit is set as a number of requests per window, not literally "per second".

## Use case: fixed IP with WAF on an ALB

- WAF does not support the **NLB** (Layer 4), so an **ALB** is needed.
- An ALB has **no fixed IP**.
- Put **AWS Global Accelerator** in front: it provides **2 static anycast IPs**. Attach the web ACL to the ALB, in the **ALB's region**.

```mermaid
flowchart LR
    U["Users"] -->|"fixed IPs"| GA["Global Accelerator"]
    subgraph R["Region"]
        ALB["Application Load Balancer"] --> EC2["EC2 instances"]
        ACL["AWS WAF web ACL<br/>(same region)"] -. attached to .-> ALB
    end
    GA --> ALB
```

## Exam takeaways

1. **Layer 7 attacks** (SQL injection, XSS) → **WAF**.
2. WAF **cannot** be attached to a **Network Load Balancer**.
3. Web ACLs are **regional**; for **CloudFront** they are global.
4. **Fixed IP plus WAF** → **Global Accelerator + ALB + WAF**.
