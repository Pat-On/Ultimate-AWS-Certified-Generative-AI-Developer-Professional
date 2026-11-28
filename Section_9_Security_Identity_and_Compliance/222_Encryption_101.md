# 222. Encryption 101

Three ways to protect data with encryption in the cloud.

| Type | Where encryption and decryption happen | Can the server read the data? |
|---|---|---|
| **In flight (TLS / SSL)** | Encrypted by the sender, decrypted by the receiver | Only the **target** server |
| **Server-side, at rest** | On the **server** | Yes |
| **Client-side** | On the **client** | **No** |

## Encryption in flight (TLS / SSL)

- **TLS** is the newer version of SSL.
- Data is encrypted **before sending** and decrypted **after receiving**.
- **TLS certificates** are used; on websites this is **HTTPS**.
- Protects data crossing a network, often a public one, against **man-in-the-middle attacks**: servers in between see the traffic but cannot read it.
- Example: a username and password are encrypted on the client, and only the target server can decrypt them.

## Server-side encryption at rest

- The server encrypts data **after receiving it** and decrypts it **before sending it back**.
- It is stored encrypted with a key, usually a **data key**.
- The keys must be **managed somewhere**, and the server needs **access** to them.
- Example with **Amazon S3**: an object arrives over HTTP or HTTPS, S3 encrypts it with a data key and stores it; on download S3 decrypts it and sends it back.

## Client-side encryption

- The **client** encrypts the data, and a receiving client decrypts it. The server is **not trusted** and should never be able to decrypt.
- Can use **envelope encryption**.
- The encrypted object can go to **any storage**: S3, an EBS volume, an FTP server.
- After retrieval, only a client that has the **data key** can decrypt it.

## Exam takeaways

1. **Protect data on the network** → encryption **in flight** (TLS, HTTPS).
2. **Server stores data encrypted and handles the keys** → **server-side** encryption at rest.
3. **Server must never see the plaintext** → **client-side** encryption.
