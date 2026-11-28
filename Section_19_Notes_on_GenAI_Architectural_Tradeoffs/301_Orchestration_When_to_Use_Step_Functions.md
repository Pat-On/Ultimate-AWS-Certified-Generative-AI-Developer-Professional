# 301. Orchestration: When to Use Step Functions

Agentic frameworks (**Strands Agents**, the OpenAI Agents SDK, Anthropic's SDK) and **Bedrock Flows** already orchestrate. **Step Functions**, an older service, still appears often in the exam.

## When Step Functions is the right choice

| Need | Why Step Functions |
|---|---|
| **Auditable state transitions** | A record of what happened at each step; important in **regulated** fields such as healthcare |
| **Retries and failure isolation** | Built in |
| **Approval steps**, including **human approval** | The workflow can wait for a decision, also from an outside system |
| **A wider system** | Orchestrates other services too, not only calls to models |

**Serverless alone is not a reason** to pick it: Bedrock, for example, is serverless too.

```mermaid
flowchart TB
    Q{"Do you need auditable states,<br/>retries and failure isolation,<br/>approvals, or non-AI services?"}
    Q -->|"yes"| SF["Step Functions"]
    Q -->|"no"| FW["An agent framework<br/>or Bedrock Flows"]
```

## Example: clinical GenAI workflow

*Original diagram: course slides, page 661; described in [Orchestrating clinical generative AI workflows using AWS Step Functions](https://aws.amazon.com/blogs/industries/orchestrating-clinical-generative-ai-workflows-using-aws-step-functions).*

```mermaid
flowchart TB
    S(["Start"]) --> P["1 Get parameters<br/>Parameter Store"]
    P --> I["2–3 Query record IDs<br/>Athena"]
    I --> R["5–6 Get one record<br/>Athena"]
    subgraph MAP["4 Map state: for each record"]
        R --> D{"7 Has data?"}
        D -->|"yes"| F["8 Format record<br/>Lambda"]
        F --> PR["9 Get prompt<br/>Parameter Store"]
        PR --> AI["10 Call the model<br/>Bedrock InvokeModel"]
        AI --> O["11 Process output<br/>Lambda"]
        O --> SAVE["12 Save results<br/>DynamoDB"]
        D -->|"no"| NONE["13 No data found"]
    end
    SAVE --> MORE{"14 More results?"}
    NONE --> MORE
    MORE -->|"yes"| NEXT["15 Next page of IDs<br/>Athena NextToken"]
    NEXT --> R
    MORE -->|"no"| E(["16 Success"])
```

What the example shows:

- A **Map state** runs the same steps for **each record** of a page of results, then the workflow fetches the next page.
- **Choice states** branch on missing data and on further pages.
- Prompts live in **Parameter Store**, apart from the workflow.
- Step Functions calls **Athena, Bedrock and DynamoDB directly**, using **Lambda** only for formatting and processing.

## Exam takeaways

1. **Audit trail of workflow steps** → **Step Functions**.
2. **Built-in retries, error isolation, human approval** → **Step Functions**.
3. **"Serverless" by itself** does not point to Step Functions.
