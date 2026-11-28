# 214. IAM Policies

## Inheritance

- A policy on a **group** applies to **every member**.
- A user in **several groups** inherits the policies of **all** of them (for example *Developers* and *Audit team*).
- An **inline policy** is attached to **a single user**, whether or not the user is in a group.

## Structure

A **JSON document**:

| Element | Meaning | Required |
|---|---|---|
| `Version` | Policy language version, use `2012-10-17` | Include it |
| `Id` | Identifier of the policy | Optional |
| `Statement` | One or more statements | **Yes** |

Each statement:

| Element | Meaning |
|---|---|
| `Sid` | Statement identifier (optional) |
| **`Effect`** | `Allow` or `Deny` |
| **`Principal`** | The account, user or role it applies to |
| **`Action`** | The API calls allowed or denied |
| **`Resource`** | What the actions apply to |
| `Condition` | When the statement applies (optional) |

Example of a policy attached to a bucket:

```json
{
  "Version": "2012-10-17",
  "Id": "ExampleBucketPolicy",
  "Statement": [
    {
      "Sid": "LetOneAccountRead",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

Outside the course: `Principal` appears in **resource-based policies** (such as bucket policies). A policy attached to a user, group or role has no `Principal`, as it applies to whoever holds it.

## Exam takeaways

1. Know **Effect, Principal, Action, Resource**.
2. Users inherit **all** group policies; **inline** policies belong to one identity.
