# 223. AWS KMS

**AWS Key Management Service (KMS)** manages encryption keys for you. When an AWS service mentions encryption, it is **most likely KMS**.

## Why use it

- Integrated with **IAM** for authorization: an easy way to control access to data.
- **Every use of a key can be audited with CloudTrail** (exam topic).
- Built into most services that encrypt: **EBS, S3, RDS, SSM** and more.
- **Never store secrets in plaintext**, especially in code. Encrypt them with a KMS key through the **API, CLI or SDK**, then keep the encrypted value in code or environment variables.

## Symmetric and asymmetric keys

A **KMS key** was formerly called a **Customer Master Key (CMK)**.

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | **One** key encrypts and decrypts (**AES-256**) | **Public** and **private** pair (**RSA** or **ECC**) |
| Operations | Encrypt / decrypt | Encrypt / decrypt, or **sign / verify** |
| Access to the key | Never; used only through **KMS API calls** | **Public key downloadable**; private key only usable through the API |
| Typical use | **AWS services integrated with KMS** use these | Encryption **outside AWS** by users who cannot call the KMS API |

## Who owns the key

| Type | Cost | Notes |
|---|---|---|
| **AWS owned keys** | Free | Not visible to you; default for **SSE-S3**, **SSE-SQS**, DynamoDB |
| **AWS managed keys** | Free | Named **`aws/<service>`** (`aws/rds`, `aws/ebs`); usable only from that service |
| **Customer managed keys**, created in KMS | **$1 / month** | You control them |
| **Customer managed keys**, imported | **$1 / month** | You supply the key material |

API calls are charged too: about **$0.03 per 10,000**.

## Key rotation

| Key | Rotation |
|---|---|
| AWS managed | Automatic, **every year** |
| Customer managed | Automatic if **enabled** (period configurable), plus **on demand** |
| Imported | **Manual** only, by pointing an **alias** at a new key |

> **Outside the course:** since June 2025, AWS also offers [on-demand rotation for imported key material](https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-on-demand-key-rotation-imported-keys); automatic rotation is still not available for it. For the exam, expect the course's answer.

## Keys are per region

A KMS key belongs to **one region**. To copy an **encrypted EBS snapshot** to another region:

1. Snapshot the encrypted volume (**key A**); the snapshot is encrypted with **key A** too.
2. Copy the snapshot to the other region, **re-encrypted with key B** there (AWS does the re-encryption).
3. Restore the snapshot into a volume encrypted with **key B**.

> **Outside the course:** the rule that the same key cannot exist in two regions applies to **single-region** keys. KMS also offers **multi-region** keys (lecture 224 shows the option).

## Key policies

Access to a key is controlled by a **KMS key policy**, similar to an S3 bucket policy, with one difference: **without a key policy that allows it, no one can use the key**.

| Policy | Effect |
|---|---|
| **Default** (when you provide none) | Opens the key to the **whole account**: an IAM policy is then enough to grant a user or role access |
| **Custom** | Names the users and roles that can **use** the key and who can **administer** it; needed for **cross-account** access |

## Copying an encrypted snapshot to another account

1. Create the snapshot with your own **customer managed key** (required, to attach a custom key policy).
2. Add a **key policy** that authorizes the target account.
3. **Share** the encrypted snapshot with the target account.
4. In the target account, **copy** the snapshot, encrypting it with a customer managed key **of that account**.
5. Create a volume from the copy.

## Exam takeaways

1. **Encryption in an AWS service** → think **KMS**; **who used a key** → **CloudTrail**.
2. **Symmetric** is what AWS services use; **asymmetric** is for callers outside AWS who need a public key.
3. **Cross-region** snapshot copy → **re-encrypt** with a key in the target region.
4. **Cross-account** access → **customer managed key** with a **custom key policy**.
