# 233. VPC Cheat Sheet & Closing Comments

A summary of the section.

```mermaid
flowchart TB
    Net(("Internet"))
    DC["On-premises data center"]
    subgraph VPC["VPC"]
        IGW["Internet gateway"]
        subgraph Public["Public subnet (one AZ)"]
            NAT["NAT gateway / instance"]
        end
        subgraph Private["Private subnet (one AZ)"]
            EC2["EC2<br/>(security group)"]
        end
        EP["VPC endpoint"]
    end
    Net <--> IGW
    IGW <--> Public
    EC2 -->|"outbound internet"| NAT
    EC2 -->|"private access"| EP
    EP --> SVC["AWS services"]
    Other["Another VPC"] <-->|"VPC peering"| VPC
    DC <-->|"Site-to-Site VPN or Direct Connect"| VPC
```

| Concept | What to remember |
|---|---|
| **VPC** | Virtual Private Cloud; one **default VPC per region** |
| **Subnet** | A network partition of the VPC, tied to **one Availability Zone** |
| **Internet Gateway** | At **VPC** level; internet access for **public** subnets |
| **NAT Gateway / Instance** | Internet access for **private** subnets |
| **NACL** | **Stateless** subnet firewall, inbound and outbound rules |
| **Security Group** | **Stateful**, at **EC2 instance / ENI** level; can reference other security groups |
| **VPC Peering** | Connects two VPCs; **no overlapping ranges**, **not transitive** |
| **VPC Endpoints** | **Private** access to AWS services from within the VPC |
| **VPC Flow Logs** | **Network traffic logs**, to debug allowed and denied traffic |
| **Site-to-Site VPN** | VPN to on-premises over the **public internet** |
| **Direct Connect** | **Direct private** connection from on-premises to AWS |

The lecture's advice: do not worry about mastering VPC now; the features that matter are highlighted later in the course.

## Exam takeaways

1. The table above covers the VPC questions the lecture expects.
2. **Stateful** → security group; **stateless** → NACL.
3. **Private subnet to the internet** → NAT; **to an AWS service privately** → VPC endpoint.
