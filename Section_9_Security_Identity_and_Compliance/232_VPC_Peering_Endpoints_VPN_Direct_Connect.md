# 232. VPC Peering, Endpoints, VPN, Direct Connect

How a VPC connects to other VPCs, to AWS services and to your own data center.

## VPC peering

Connects **two VPCs privately** over the AWS network, so they behave as **one network**. The VPCs can be in **different accounts or regions**.

- Their IP (**CIDR**) ranges **must not overlap**, or traffic cannot be addressed.
- Peering is **not transitive**: each pair that needs to talk needs **its own connection**.

```mermaid
flowchart LR
    A["VPC A"] <-->|"peering"| B["VPC B"]
    A <-->|"peering"| C["VPC C"]
    B x-.-x|"no traffic: not transitive"| C
```

## VPC endpoints

AWS services are **public**: instances normally reach them over the public network. A **VPC endpoint** gives **private** access instead, with **better security and lower latency**. It is used **only from within your VPC**.

| Endpoint type | Services |
|---|---|
| **Gateway** | **S3** and **DynamoDB** only |
| **Interface** (an ENI in your subnet) | **Most services**, including S3 and DynamoDB, e.g. CloudWatch |

```mermaid
flowchart LR
    subgraph VPC
        subgraph Private["Private subnet"]
            EC2["EC2 instance"]
            IFE["Interface endpoint (ENI)"]
        end
        GWE["Gateway endpoint"]
    end
    EC2 --> GWE
    EC2 --> IFE
    GWE --> S3["Amazon S3"]
    GWE --> DDB["DynamoDB"]
    IFE --> CW["CloudWatch and most other services"]
```

The lecture treats the gateway vs interface difference as more relevant to other exams. The point to remember: **private access to an AWS service** → **VPC endpoint**.

## Connecting your data center

| | **Site-to-Site VPN** | **Direct Connect (DX)** |
|---|---|---|
| Connection | VPN from an on-premises appliance to AWS | **Physical** private line |
| Path | **Public internet** | **Private** network |
| Security | **Encrypted** automatically | Private, secure and fast |
| Time to set up | **Minutes** | **At least a month** |

```mermaid
flowchart LR
    DC["On-premises data center"]
    VPC["AWS VPC"]
    DC <-->|"Site-to-Site VPN: encrypted, public internet"| VPC
    DC <==>|"Direct Connect: private physical line"| VPC
```

> **Outside the course:** Direct Connect is private but **not encrypted by default**, unlike the VPN.

## Exam takeaways

1. **Connect two VPCs** → **peering**: no overlapping ranges, **not transitive**.
2. **Private access to an AWS service** → **VPC endpoint**; **gateway** for S3 and DynamoDB.
3. **Encrypted link over the internet, set up quickly** → **Site-to-Site VPN**.
4. **Private physical link** → **Direct Connect**, which takes at least a month.
