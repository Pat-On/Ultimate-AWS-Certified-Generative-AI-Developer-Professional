# 216. IAM MFA

Two defences for users and groups: a **password policy** and **multi-factor authentication**.

## Password policy

A strong policy helps against **brute force** attacks.

- **Minimum length**
- Required **character types**: uppercase, lowercase, number, non-alphanumeric
- Allow users to **change their own password**
- **Expiration** (for example every 90 days)
- **Prevent reuse**

## MFA

**A password you know + a device you own.** A stolen or hacked password alone is not enough. Protect **at least the root account**, ideally every IAM user.

| Device | Notes |
|---|---|
| **Virtual MFA device** | Authenticator app, such as **Google Authenticator** (one phone) or **Authy** (several tokens on one device); one device can hold many accounts and users |
| **U2F security key** | Physical key, for example **YubiKey** (third party); **one key for several root and IAM users** |
| **Hardware key fob** | For example from **Gemalto** (third party) |
| **Key fob for AWS GovCloud (US)** | From **SurePassID** (third party) |

Outside the course: AWS now calls the security key option **passkeys and security keys**.

## Exam takeaways

1. **MFA** = know + own.
2. Know the **device options**.
3. A **password policy** sets length, character types, expiry and reuse.
