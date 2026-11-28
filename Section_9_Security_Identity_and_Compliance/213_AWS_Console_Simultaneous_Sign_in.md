# 213. AWS Console Simultaneous Sign-in

**Multi-session support** lets **one browser** be signed in to **several identities** (accounts, roles or root) at once.

## Use it

1. Turn on **multi-session support** from the account menu.
2. **Add a session** and sign in with another account ID or as root.
3. Switch between the sessions.

Each window works in its **own account**: an EBS volume created in one account does not appear in the other.

Useful when working with AWS at scale; before this, a second browser or a private window was needed.
