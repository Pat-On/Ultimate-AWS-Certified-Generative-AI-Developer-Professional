# 220. AWS IAM Identity Center

The **successor to AWS Single Sign-On**: **one login** for

- all **AWS accounts in AWS Organizations**
- **business cloud applications** (Salesforce, Box, Microsoft 365 and others)
- any **SAML 2.0** application
- **EC2 Windows** instances

## Identity sources

| Source | Examples |
|---|---|
| **Built-in identity store** | Users and groups defined in Identity Center |
| **Third-party provider** | **Active Directory** (cloud or on premises), **OneLogin**, **Okta** |

Users sign in to the Identity Center portal and open accounts or applications from there, without further passwords.

## Permission sets

A **collection of IAM policies** assigned to users or groups, per account. Identity Center creates the matching **IAM role** in each account, which users **assume** when they enter it.

Example: Identity Center in the **management account**; a *Developers* group (Bob, Alice) gets **full access** to a development account and **read only** to production accounts.

## Features

| Feature | Meaning |
|---|---|
| **Multi-account permissions** | Manage access across the organisation with permission sets |
| **Application assignments** | Choose who can open which SAML 2.0 application; provides URLs, certificates and metadata |
| **Attribute-based access control (ABAC)** | Permissions from **user attributes** (cost centre, title, locale). Define permission sets **once**, then change access by changing attributes |

## Exam takeaways

1. **One login for many AWS accounts** → **IAM Identity Center**.
2. Access is defined by **permission sets**.
3. Attribute-driven access → **ABAC**.
