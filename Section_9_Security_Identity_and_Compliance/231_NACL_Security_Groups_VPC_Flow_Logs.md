# 231. NACL, Security Groups, VPC Flow Logs

## Two layers of defence

```mermaid
flowchart LR
    Net(("Internet"))
    subgraph VPC
        IGW["Internet gateway"]
        NACL["Network ACL<br/>guards the subnet"]
        subgraph Subnet["Public subnet"]
            SG["Security group<br/>guards the instance"]
            EC2["EC2 instance"]
        end
    end
    Net <--> IGW
    IGW <--> NACL
    NACL <--> SG
    SG <--> EC2
```

- **Network ACL (NACL):** a firewall for traffic to and from a **subnet**, the **first** line of defence. It has **allow and deny** rules, which use **IP addresses** only.
- **Security group:** a firewall for traffic to and from an **EC2 instance** or **ENI** (elastic network interface), the **second** line. It has **allow rules only**, referencing **IP addresses or other security groups**.
- The **default NACL** of the default VPC **allows everything** in and out, so the course never had to change it.

| | **Security group** | **Network ACL** |
|---|---|---|
| Level | Instance / ENI | Subnet |
| Rules | Allow only | Allow and deny |
| State | **Stateful**: return traffic is allowed automatically | **Stateless**: return traffic needs its own rule |
| Evaluation | **All rules** are considered before deciding | Rules are processed **in number order** |
| Applies to | Instances it is **assigned to**, at launch or later | **Every instance** in the associated subnets |

The lecture treats the detailed comparison as more relevant to the Solutions Architect and SysOps exams.

## VPC Flow Logs

Logs of the **IP traffic going through network interfaces**, at **VPC**, **subnet** or **ENI** level.

- Used to **monitor and troubleshoot connectivity**: subnet to internet, subnet to subnet, internet to subnet.
- Record both **allowed and denied** traffic.
- Also cover interfaces managed by AWS: **Elastic Load Balancers, ElastiCache, RDS, Aurora** and others.

```mermaid
flowchart LR
    V["VPC flow logs"] --> FL["Flow log data"]
    S["Subnet flow logs"] --> FL
    E["ENI flow logs"] --> FL
    FL --> S3["Amazon S3"]
    FL --> CW["CloudWatch Logs"]
    FL --> KDF["Kinesis Data Firehose"]
```

> **Outside the course:** flow logs record traffic only **after you create a flow log**; they are not on by default.

## Exam takeaways

1. **Subnet** level with **deny** rules → **NACL**; **instance** level, allow only → **security group**.
2. **Security groups are stateful**, **NACLs are stateless**.
3. **Connectivity problem in a VPC** → check **VPC Flow Logs**.
4. Flow logs can go to **S3, CloudWatch Logs** or **Kinesis Data Firehose**.
