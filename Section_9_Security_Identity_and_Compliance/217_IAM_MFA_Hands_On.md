# 217. IAM MFA - Hands On

## Password policy

IAM → **Account settings** → password policy: keep the **IAM default** or **customise** it (length, character types, expiration such as 90 days, expiry requiring an administrator reset, users changing their own password, no reuse).

## MFA on the root user

**Warning:** losing the MFA device can **lock you out**. Skip it if you risk losing the device; it can be removed later.

1. Account name → **Security credentials** (as root).
2. **Assign MFA device** and name it.
3. Choose the type: **authenticator app**, **security key** or **hardware TOTP token**.
4. In a compatible app (the demo uses **Twilio Authy**), **scan the QR code**.
5. Enter **two consecutive codes**, which confirms the setup.

Up to **8 MFA devices** can be registered.

## Sign in

After the password, enter the **current code** from the app.
