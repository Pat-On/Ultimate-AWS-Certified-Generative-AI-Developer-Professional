# 228. Amazon Cognito

**Amazon Cognito** gives users of a **web or mobile application** an identity. These users sit **outside your AWS account**.

| | **User Pools** | **Identity Pools** (Federated Identities) |
|---|---|---|
| Purpose | **Sign-in** for app users | **Temporary AWS credentials** for users |
| Gives the user | A **token** | Direct access to AWS resources |
| Integrates with | **API Gateway**, **Application Load Balancer** | **User Pools** and third-party logins |

**Cognito vs IAM:** look for "hundreds of users", "mobile users" or "authenticate with SAML".

## Cognito User Pools (CUP)

A **serverless user database** for web and mobile apps:

- Login with **username or email** and password.
- Password reset, **email and phone verification**, **MFA**.
- Federated sign-in: **Facebook, Google, SAML** and others.

### Integrations

**With API Gateway:**

```mermaid
sequenceDiagram
    participant U as User
    participant P as Cognito User Pool
    participant G as API Gateway
    participant L as Lambda
    U->>P: Authenticate
    P-->>U: Token
    U->>G: Request with token
    G->>P: Verify token
    G->>L: Request with user identity
```

**With Application Load Balancer** (configured in listener rules):

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application Load Balancer
    participant P as Cognito User Pool
    participant B as Backend
    U->>A: Request
    A->>P: Authenticate
    P-->>A: Login confirmed
    A->>B: Request with identity headers
```

The **API Gateway** or **ALB** verifies the login, so the backend does not have to.

## Cognito Identity Pools

Users get **temporary AWS credentials** and then call AWS services **directly** or through API Gateway.

1. The app logs in with a **User Pool**, a **social provider**, **SAML** or **OpenID Connect** and gets a **token**.
2. It exchanges the token at the **Identity Pool**, which **validates** it.
3. The pool returns temporary credentials with an **IAM policy**.
4. The app accesses, for example, a **private S3 bucket** or a **DynamoDB table** with no API Gateway or ALB in between.

- The **IAM policies** are defined in Cognito and can be **customized by user ID** for fine-grained control.
- **Default IAM roles** apply to **authenticated** and **guest** users without a more specific role.

### Row-level security in DynamoDB

A policy condition requires the table's **leading key** to equal the user's **Cognito identity ID**, so each user can read and write **only their own items**, not the whole table.

## Exam takeaways

1. **Sign-in for web or mobile users** → **User Pools**.
2. **Users need AWS credentials** to reach S3 or DynamoDB directly → **Identity Pools**.
3. **Authentication at API Gateway or ALB** → **User Pools**.
4. **Row-level security in DynamoDB** → Identity Pools policy with a **leading key** condition.
