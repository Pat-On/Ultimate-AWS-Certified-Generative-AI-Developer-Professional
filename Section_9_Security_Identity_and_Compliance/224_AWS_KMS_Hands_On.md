# 224. AWS KMS - Hands On

## AWS managed keys

- They appear once a service has used KMS encryption, for example the one for **EBS**.
- Their **key policy** limits use to your own account and, through a **`kms:ViaService`** condition, to the owning service (EC2 for the EBS key, SQS for the SQS key).
- The **cryptographic configuration** shows a **symmetric** key with origin **KMS**, used to encrypt and decrypt.

## Create a customer managed key

Costs **$1 per month**, so skip this to stay free.

| Step | Demo choice | Other options |
|---|---|---|
| Key type | **Symmetric**, encrypt and decrypt | Asymmetric (encrypt / decrypt or sign / verify) |
| Key origin | **KMS** | **External** (import), custom key store (**CloudHSM**, out of scope) |
| Regionality | **Single region** | Multi-region |
| Alias | `tutorial` | |
| Administrators and users | None selected | Naming them creates a **custom key policy** |
| Other AWS accounts | None | Needed e.g. to share an encrypted EBS snapshot |

With nobody selected you get the **default key policy**: it enables **IAM user permissions**, so anyone with the right IAM permissions can use the key.

## Manage the key

- View the **key policy** as JSON or in the default view (administrators, deletion, users, other accounts).
- **Rotation:** enable **automatic** rotation with a period from **90 to 2,560 days** (demo: one year), or **rotate on demand**. Both show in the **rotation history**. Available because KMS created the key material.
- **Key actions:** disable the key or **schedule its deletion**.

## Encrypt and decrypt with the CLI

Commands from the course script `kms-demo-cli.sh`. Put some text in `ExampleSecretFile.txt` and use your key's region.

```bash
# 1. Encrypt (output is base64 text)
aws kms encrypt --key-id alias/tutorial \
  --plaintext fileb://ExampleSecretFile.txt \
  --output text --query CiphertextBlob \
  --region eu-west-2 > ExampleSecretFileEncrypted.base64

# 2. Decode to the binary ciphertext (Linux / macOS)
cat ExampleSecretFileEncrypted.base64 \
  | base64 --decode > ExampleSecretFileEncrypted

# 3. Decrypt (output is base64 text)
aws kms decrypt \
  --ciphertext-blob fileb://ExampleSecretFileEncrypted \
  --output text --query Plaintext \
  --region eu-west-2 > ExampleFileDecrypted.base64

# 4. Decode to recover the original text
cat ExampleFileDecrypted.base64 \
  | base64 --decode > ExampleFileDecrypted.txt
```

On Windows, decode with `certutil -decode <input> <output>`.

- `--key-id` accepts the **alias**, the **key ID** or the **ARN**.
- `decrypt` needs **no key ID** here: the ciphertext records which key was used.
- These are low-level calls; the **SDK** hides some of the steps.

## Exam takeaways

1. **`kms:ViaService`** restricts a key to requests coming through a given service.
2. A key can be referred to by **alias**, **ID** or **ARN**.
3. Decrypting a symmetric ciphertext does not require naming the key.
