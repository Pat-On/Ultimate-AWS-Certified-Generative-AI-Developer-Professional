# 234. AWS PrivateLink

**AWS PrivateLink** (VPC Endpoint Services) exposes a **service running in one VPC** to **other VPCs**, directly and **privately**. It suits a vendor, for example on the **AWS Marketplace**, who offers a service to **thousands of VPCs**.

- The most **secure and scalable** option for this.
- **VPC peering** would work but **does not scale** and is less secure.
- Needs **no** VPC peering, internet gateway, NAT or route tables.

## How it works

| Side | Creates |
|---|---|
| **Service provider** | A **Network Load Balancer** in front of the service |
| **Customer** | An **Elastic Network Interface (ENI)** in their VPC |

```mermaid
flowchart LR
    subgraph Customer["Your VPC"]
        App["Consumer application"] --> ENI["Elastic Network Interface"]
    end
    subgraph Provider["Vendor's VPC"]
        NLB["Network Load Balancer"] --> Svc["Application service"]
    end
    ENI -->|"AWS PrivateLink (private network)"| NLB
```

Traffic stays on the **private network** and never crosses the public internet. For each new customer, the provider adds another PrivateLink connection.

## Exam takeaways

1. **Expose a service privately to many VPCs** → **PrivateLink**.
2. It uses a **Network Load Balancer** on the provider side and an **ENI** on the consumer side.
3. No peering, internet gateway, NAT or route table changes are needed.
