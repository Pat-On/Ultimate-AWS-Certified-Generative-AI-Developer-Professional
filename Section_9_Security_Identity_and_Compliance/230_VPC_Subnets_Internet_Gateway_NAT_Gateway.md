# 230. VPC, Subnets, Internet Gateway, NAT Gateway

An overview at a high level, with no hands-on.

## VPC and subnets

- A **VPC** (Virtual Private Cloud) is your **private network** in AWS, where you deploy resources. It is a **regional** resource: two regions mean two VPCs.
- A VPC has a range of IP addresses, the **CIDR range**.
- **Subnets** partition the VPC and belong to **one Availability Zone**.

| Subnet | From the internet | To the internet |
|---|---|---|
| **Public** | Reachable | Direct route through an **internet gateway** |
| **Private** | **Not** reachable | Only outbound, through **NAT** |

**Route tables** define how traffic flows to the internet and between subnets.

```mermaid
flowchart TB
    subgraph Region
        subgraph VPC["VPC (CIDR range, e.g. 10.0.0.0/16)"]
            direction LR
            subgraph AZ1["Availability Zone 1"]
                direction TB
                Pub1["Public subnet<br/>EC2"] ~~~ Priv1["Private subnet<br/>EC2"]
            end
            subgraph AZ2["Availability Zone 2"]
                direction TB
                Pub2["Public subnet<br/>EC2"] ~~~ Priv2["Private subnet<br/>EC2"]
            end
            AZ1 ~~~ AZ2
        end
    end
```

### Default VPC

AWS creates one in **every region**, with **one public subnet per AZ** and **no private subnets**.

## Internet gateway and NAT

- An **internet gateway** lives in the VPC and connects its instances to the internet. A subnet with a **route to it** is what makes the subnet **public**.
- **NAT** lets instances in a **private** subnet reach the internet (for example for software updates) **without being reachable** from it.
- Place the NAT **in a public subnet** and add a route from the private subnet to it.

| | **NAT Gateway** | **NAT Instance** |
|---|---|---|
| Managed by | **AWS** (no provisioning or scaling) | **You** |

```mermaid
flowchart LR
    Net(("Internet"))
    subgraph VPC
        IGW["Internet gateway"]
        subgraph Public["Public subnet"]
            E1["EC2"]
            NAT["NAT gateway / instance"]
        end
        subgraph Private["Private subnet"]
            E2["EC2"]
        end
    end
    E1 <-->|"route to IGW"| IGW
    IGW <--> Net
    E2 -->|"route to NAT, outbound only"| NAT
    NAT --> IGW
```

NAT comes up again with **Lambda** functions later in the course.

## Exam takeaways

1. **VPC** → regional; **subnet** → one Availability Zone.
2. **Public subnet** = route to an **internet gateway**.
3. **Private instances need outbound internet access** → **NAT gateway** (managed) or NAT instance (self-managed), placed in a **public** subnet.
