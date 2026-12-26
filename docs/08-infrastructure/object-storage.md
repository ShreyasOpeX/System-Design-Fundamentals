# Object Storage

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Store a large image or video in an object store, but keep its owner, status and business metadata in a database.
- **Object:** blob plus metadata addressed by key.
- **Presigned URL:** time-limited authorized operation.
- **Multipart upload:** send parts and assemble one object.
- **Range request:** request selected bytes.
- **Checksum:** integrity check.
- **versioning:** retain previous versions.
- **durability:** data survival, not the same as availability.

### Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> API[Application API]
    API --> META[(Metadata DB)]
    API --> URL[Presigned URL]
    URL --> OBJ[(Object Storage)]
    OBJ --> VER[Versioning]
    OBJ --> LIFE[Lifecycle / Tiering]
    OBJ --> REPL[Replication]
    OBJ --> CDN[CDN]
    CDN --> C
```

### What is it?
Object storage stores large blobs as objects addressed by keys.

It is designed for massive scale and durability.

### Good use cases
Images, videos, PDFs, backups, archives, and datasets.

It is not a direct replacement for a transactional relational database.

### Metadata vs bytes
Database stores file_id, owner, name, size, and object_key. Object storage holds the actual bytes.

### Pre-signed URLs
- The application authorizes a client and returns a temporary signed URL for direct upload/download.
- This avoids routing huge files through application servers.

### Multipart upload
Large files are split into parts for parallelism, resumability, and per-part retries.

### Durability
- Providers may use replication and/or erasure coding internally.
- Rely on documented provider guarantees rather than assuming a particular internal mechanism.

### Lifecycle
Objects can move from hot to cool to archive storage classes as access patterns change.

### Versioning
Versioning protects against overwrites/deletes where supported.

### Common mistakes
Storing multi-GB blobs in the transactional DB by default; permanent public URLs for private data; proxying every byte through application servers; forgetting lifecycle cleanup.

### Object key design

Object storage commonly addresses data using a bucket/container plus an object key.

The key should be stable, unique, and suitable for the access pattern.

Do not put sensitive information into object names if logs, URLs, or operational tools may expose those names.

### Pre-signed URL flow

The server first authenticates the user and checks authorization.

It then creates a short-lived signed URL scoped to the intended operation.

The client uses that URL directly with object storage.

This keeps authorization in the application while moving large bytes through the storage service.

### Foundation recap and interview prompts

#### Quick revision
**Object storage = durable, scalable blob storage addressed by object keys.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Security
Encryption at rest, TLS, access policies, signed URLs, least privilege, and audit logging.

#### Multipart upload lifecycle

Initialize upload → upload parts → verify checksums → complete multipart upload → mark metadata READY.

If the client abandons the operation, the system needs expiration and cleanup.

#### Object storage is not transactional metadata

Object storage is excellent for blobs but does not replace the relational metadata needed for ownership, permissions, version state, or application relationships.

A file system design normally combines both.

### What, why and where

- Object storage stores blobs under keys with metadata rather than POSIX filesystem semantics.
- It excels for files, backups, media and immutable artifacts; relational DB owns authorization, business metadata and associations.
- Provider guarantees differ; do not assume list/read consistency or rename semantics universally.
- Object stores often support versioning, lifecycle, checksums, encryption and access policy.

### Internal working and architecture

- API authorizes upload, creates metadata row and short-lived presigned operation scoped to key/method.
- Client uploads directly, including multipart for large objects.
- For multipart, initiate upload ID, upload numbered parts (parallel/resumable), then complete with required part metadata; abort unused uploads.
- Verify object identity, size, checksum and scanning result before setting READY in DB.
- Download requires authorization followed by signed URL or controlled CDN.
- Presigned URL generally reusable until expiry unless additional controls prevent it.

```mermaid
sequenceDiagram
 participant C as Client
 participant A as API
 participant D as Metadata DB
 participant O as Object store
 C->>A: Create upload
 A->>D: PENDING metadata with owner and key
 A-->>C: Scoped signed upload instructions
 C->>O: Upload parts
 C->>A: Complete upload
 A->>O: Complete / verify object
 A->>D: Mark scanning then READY
 C->>A: Authorized download request
 A-->>C: Short-lived signed GET
```

### Algorithms, design choices and worked example

- Example 2 GiB file in 32 MiB parts =64 parts; parallel 4–8 uploads depending measured bandwidth and memory, retry only failed part with same upload ID/part number as provider permits.
- Validate provider part size/count constraints before allocation.
- ETag is not universally raw MD5 (multipart/encryption/provider variations); use supported explicit checksum.
- Range GET retrieves needed bytes, useful resumable downloads.
- Versioning protects accidental overwrite/delete within policy; lifecycle expires versions/incomplete multipart and tiers cold data.
- Durability is data survival, availability is access success; backups, cross-region replication and restore objectives require separate design.

### Production failures and recovery

| Failure | Response |
|---|---|
| Client dies mid multipart | Persist upload session, resume until deadline or abort; lifecycle sweeper removes abandoned parts. |
| Object exists but metadata PENDING | Verify upload ID/ownership/checksum; idempotent completion/reconciler promotes or cleans orphan after grace. |
| URL expired | Reauthorize and issue fresh scoped URL; never disclose storage credentials. |
| File malicious/oversized | Enforce size/content restrictions, quarantine and scan before download; avoid trusting user MIME. |
| Object deleted/corrupted | Versioning and independent backup/replication policy, restore test and audit. |

### Interview questions and answers

**Q: Why store metadata in DB?** Business ownership/query/transactions different from blob access.

**Q: Multipart vs HTTP range?** Multipart is part-wise upload; range is partial download.

**Q: Is signed URL single-use?** Often no until expiry; enforce single-use at app or additional policy if needed.

**Q: Can ETag prove file MD5?** Not universally; use explicit checksum verification.

### Related concepts and further reading

[File upload HLD](../07-core-systems/file-storage-upload.md) · [CDN](cdn.md) · [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
