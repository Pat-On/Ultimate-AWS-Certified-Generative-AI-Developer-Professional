# 300. Choosing a Vector Store

A likely exam task: pick the store that fits the requirements.

*Original tables: course slides, pages 657–660.*

## Quick decision

```mermaid
flowchart LR
    Q{"What does the<br/>question stress?"}
    Q -->|"SharePoint, Confluence,<br/>document permissions"| K["Amazon Kendra"]
    Q -->|"relationships: social,<br/>fraud rings, dependencies"| N["Neptune Analytics"]
    Q -->|"already on PostgreSQL,<br/>SQL joins, transactions"| A["Aurora + pgvector"]
    Q -->|"huge corpus, lowest cost,<br/>latency not critical"| S["S3 Vectors"]
    Q -->|"full search platform,<br/>tuning control"| M["OpenSearch managed"]
    Q -->|"unpredictable traffic,<br/>minimal operations"| SL["OpenSearch Serverless"]
```

## Fit, cost and operations

| Option | Best fit | Cost | Operations effort |
|---|---|---|---|
| **OpenSearch Service** (managed) | Custom RAG at scale with control | **$$–$$$**, always on | Medium |
| **OpenSearch Serverless** | Spiky or variable query traffic; the usual default for serverless RAG | **$–$$**, usage-based | Low |
| **Amazon Kendra** | Enterprise document search that respects permissions | **$$$** | **Very low** |
| **Aurora PostgreSQL + pgvector** | Vectors next to relational data | **$$**, by size and availability setup | Medium |
| **Neptune Analytics** | Graph relationships combined with vector search | **$$–$$$** | Medium |
| **S3 Vectors** | Massive, cost-driven storage, especially for data already in S3 | **$** | **Very low** |

## Strengths, security and limits

| Option | Why choose it | Security and compliance | Watch out for |
|---|---|---|---|
| **OpenSearch managed** | Mature search; control of performance, indexes and networking | VPC setups, fine-grained access control (depends on configuration) | You pay for provisioned capacity; tuning matters |
| **OpenSearch Serverless** | No clusters to manage | Mainly IAM-based; fewer settings | Less tuning control; performance can vary |
| **Kendra** | **Document-level ACLs**; **SharePoint, Confluence, Box** connectors | Strong enterprise security | Not built for vector tinkering; large deployments get expensive |
| **Aurora + pgvector** | Metadata filters, joins and transactions in the same database | Database governance; available in GovCloud | Needs the extension and a supported version; **scaling and index tuning are yours** |
| **Neptune Analytics** | Vector search inside graph traversals | Graph governance; suits regulated industries | An analytics engine; limits on loading vectors (e.g. not from Neptune database snapshots) |
| **S3 Vectors** | Very simple, no infrastructure, big savings; newest option | S3 durability and availability, IAM access | **Can be slow**; limits on metadata and filtering, e.g. with Bedrock Knowledge Bases |

**Kendra is not strictly a vector store:** you do not store embeddings in it. It can play the same role, for example when a Lambda function searches with it and adds the results to the prompt.

> **Outside the course:** Bedrock Knowledge Bases can also be built on an [Amazon Kendra GenAI index](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-kendra-genai-index.html).

## OpenSearch: managed or serverless

| Dimension | **Managed** | **Serverless** |
|---|---|---|
| Billing | Always-on provisioned nodes | Per request plus storage |
| Tuning | **Full control**, e.g. shards | Limited |
| Latency | **Predictable** | Variable |
| Scaling | Manual or automatic | Automatic |
| Exam clue | "Need fine-grained control" | "Unpredictable traffic" |

> **Outside the course:** the billing row is the course's wording. OpenSearch Serverless is in fact priced by **compute capacity (OCUs) per hour** plus storage, and can carry a minimum charge even when idle. Check the AWS pricing page.

## Exam takeaways

1. **Document permissions or SharePoint / Confluence** → **Kendra**.
2. **Graph relationships** → **Neptune Analytics**.
3. **Existing PostgreSQL with joins** → **Aurora + pgvector**.
4. **Cheapest, latency tolerant** → **S3 Vectors**.
5. **Fine-grained control or predictable latency** → **OpenSearch managed**; **spiky traffic, low operations** → **OpenSearch Serverless**.
