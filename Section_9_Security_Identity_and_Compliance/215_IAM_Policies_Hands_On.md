# 215. IAM Policies - Hands On

## Losing and restoring access

1. Remove the user from the **`admin`** group: listing users now gives **access denied** (`iam:ListUsers`).
2. Attach **`IAMReadOnlyAccess`** **directly** to the user: users and groups can be viewed again.
3. Creating a group **fails**: read only. A wider policy such as `IAMFullAccess` would be needed.

## Several sources of permissions

With the user in `admin` and in a `developers` group (with any managed policy), plus the direct policy, the user shows **three** policies: two **inherited from groups**, one **attached directly**.

## Reading managed policies

| Policy | JSON |
|---|---|
| **`AdministratorAccess`** | `Allow`, `Action: "*"`, `Resource: "*"` (`*` means anything) |
| **`IAMReadOnlyAccess`** | `Allow` with a list of actions including **`iam:Get*`** and **`iam:List*`**, on `*` |

The summary view shows the access level per service and the individual API calls.

## Creating a policy

- Use the **visual editor** or **JSON**.
- Demo: allow `iam:ListUsers` and `iam:GetUser` on all resources, name it, then attach it to users or groups.

## Clean up

Delete the `developers` group and detach the direct policy, leaving the user in `admin`.

## Exam takeaways

1. **Wildcards** (`Get*`, `List*`) group many actions.
2. A user's permissions are the **sum** of direct and group policies (unless something denies).
