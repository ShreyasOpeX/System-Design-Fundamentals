# File Storage + Upload — HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Requirements and boundaries

- Authorized users can initiate, resume, complete, download and delete their files.
- Keep the metadata request path lightweight; transfer bytes directly to object storage with narrowly scoped authorization.
- Mark the object READY only after required integrity and security checks. Expired or failed uploads need cleanup.

### 2. API contracts (illustrative)

| Interface | Input | Result |
|---|---|---|
| POST /uploads | fileName, expectedSize, checksum, contentType | 201 uploadId and scoped upload instructions |
| POST /uploads/{id}/parts | authorized part numbers | signed part operations with expiry |
| POST /uploads/{id}/complete | uploadId, part receipts | 202 VERIFYING or existing completion |
| GET /files/{id} | authorized file ID | metadata and state |
| GET /files/{id}/download | authorized file ID | short-lived signed GET or redirect |
| DELETE /files/{id} | authorized owner | revoked access, asynchronous deletion as required |

### 3. Logical data model

- File(file_id PK, owner_id, object_key UNIQUE, size_bytes, checksum, version, status, created_at).
- UploadSession(upload_id PK, file_id FK, provider_upload_id, expected_size, state, expires_at).
- UploadPart(upload_id, part_number, receipt/checksum, size_bytes); unique (upload_id, part_number) where tracked by application.
- Object storage holds bytes; DB holds ownership, lifecycle and references. Scanning tasks can use a separate queue.

### 4. Capacity example

- 100k uploads/day × 10 MB average = 1 TB/day logical bytes, ~30 TB over 30 days if all retained.
- Five downloads per upload at the same average size = 5 TB/day response payload before cache effects; prioritize direct transfer/CDN where suitable.
- At 2 GiB per large upload and 32 MiB per part, 64 parts; retry only failed parts and validate completion.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

## Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> API[Upload API]
    API --> META[(Metadata DB)]
    API --> URL[Presigned URL]
    URL --> OBJ[(Object Storage)]
    C -->|direct multipart upload| OBJ
    OBJ --> EVT[Object Event]
    EVT --> Q[Queue]
    Q --> W[Processing Workers]
    W --> SCAN[AV / Validation]
    W --> THUMB[Thumbnail / Transcoding]
    OBJ --> CDN[CDN]
    CDN --> C
```


## Core principle
Separate metadata, file bytes, and events: Database → metadata; Object Storage → bytes; Kafka → processing events.

## Requirements
Upload/download, large files, resumable multipart upload, sharing/access control, versioning, trash/deletion, async scanning/indexing, durability.

## Architecture
- Client → Gateway → File Service → Metadata DB/Redis.
- File Service returns a pre-signed URL; client uploads directly to Object Storage.
- Upload events flow to Kafka for scanning, thumbnails, extraction, and indexing.

## Why pre-signed URLs?
- The backend authenticates and authorizes the operation, then the client transfers bytes directly to object storage.
- This prevents application servers from becoming the bandwidth bottleneck.

## Multipart upload
- Split a large file into parts for parallel upload, per-part retry, and resumability.
- If one part fails, retry that part instead of the entire file.

## Upload session
Persist upload ID, file ID, owner, expected parts, expiry, and state. A reconnecting client can discover missing parts.

## Lifecycle
INITIATED → UPLOADING → UPLOADED → PROCESSING → READY. Failure and expiry states should be explicit.

## Checksums
- Use checksums to detect corruption.
- SHA-256 can act as a content fingerprint; providers may expose their own multipart checksum semantics.

## Async processing
- FILE_UPLOADED → Kafka → malware scanner / thumbnail generator / metadata extractor / search indexer.
- For security-sensitive systems, keep files quarantined until scanning passes.

## Downloads
Client → File Service → authorization → temporary signed URL → CDN/Object Storage.

## Versioning
Use immutable objects per version and metadata pointing to the current version.

## Deletion
- Soft delete/trash can provide recovery.
- Physical object deletion can happen asynchronously.
- A garbage collector should clean abandoned multipart uploads and orphaned objects.

## Security
TLS, encryption at rest, authentication/authorization, signed URLs, malware scanning, least privilege, and audit logging.

## Scaling
- Metadata DB can use indexes, replicas, partitioning, or sharding.
- Object storage handles massive byte storage and durability.
- Redis can cache metadata and permissions.

## Interview point
> The application layer manages metadata, authorization, and upload sessions; large file bytes move directly between clients and object storage using temporary signed URLs.

## Quick revision
**DB answers “what is this file?” Object storage answers “where are the bytes?” Kafka answers “what processing should happen?”**

## Why application servers should not carry large files

If thousands of clients upload large files through application servers, the application tier becomes a bandwidth bottleneck.

- Instead, the application authenticates the operation and returns a temporary signed URL.
- The client then transfers bytes directly to object storage.

The application handles metadata and authorization while object storage handles bulk bytes.

## Multipart upload

A large file is split into many parts. If one part fails, only that part needs retrying.

The upload session records the upload ID, expected parts, completed parts, expiry, and current state so the client can resume after interruption.

## Security pipeline

Uploaded files should not necessarily become immediately downloadable.

A safer flow is:

Upload → Quarantine → Malware scan → READY or REJECTED.

This is especially important for user-generated files.

## Object cleanup

Abandoned multipart uploads and objects with no metadata record create storage leaks.

A background garbage collector should identify and clean orphaned data according to a safe retention policy.

## Interview takeaway

> The file service owns metadata, authorization, upload sessions, and lifecycle state. Object storage owns the bytes.

---

## Part 2 — Advanced production engineering appendix: Large file lifecycle and failure recovery

### What, why and where

- File storage separates metadata and authorization from byte transfer.
- Direct object upload avoids proxying large files through JVM heap/network, supports parallel resumable transfers and isolates bandwidth.
- Never expose broad bucket credentials; user sees only authorized scope and short lifetime.

### Internal working and architecture

- Create upload session with owner, expected size/checksum/type and object key.
- Return signed part URLs or provider upload instructions.
- Client uploads numbered parts, records success receipts, retries failed part.
- Complete via authenticated API or secure provider workflow; validate actual object and ownership, scan if required, mark READY after success.
- Downloads use authorized signed GET/CDN and range support.
- Async metadata processing should be idempotent.

```mermaid
stateDiagram-v2
 [*] --> INITIATED
 INITIATED --> UPLOADING
 UPLOADING --> VERIFYING: completion requested
 VERIFYING --> SCANNING: checks pass
 SCANNING --> READY: safe content
 SCANNING --> QUARANTINED: policy or malware failure
 UPLOADING --> EXPIRED: deadline
 VERIFYING --> FAILED: invalid object
 READY --> DELETED: authorized removal
```

### Algorithms, design choices and worked example

2 GiB at 32 MiB parts →64 parts; choose part size/count within provider limits, parallelize bounded number by network throughput/memory. A retry only resends unsuccessful part, not entire file. Preserve upload ID and part list in durable session or provider list-parts API. Checksum verify explicit provider-supported algorithm; multipart ETag not always MD5. For video-on-demand, transcoder asynchronously writes segments and manifest; manifest becomes available only once required segments are durable. Live streaming generates small ordered segments and evolving manifest; multipart upload itself is not the live streaming protocol. CDN cache immutable segments, apply shorter manifest TTL. Deletion order: revoke authorization, mark tombstone, asynchronously delete object/version as retention permits; reconciler handles mismatch.

### Production failures and recovery

| Failure | Response |
|---|---|
| Client disconnects | Resume by upload ID and part list; abort stale sessions with lifecycle cleanup. |
| Complete response lost | Query object/upload status and session, idempotently return existing result. |
| Malware scan backlog | Keep private/QUARANTINED, bound worker pool, alert pending age; never make unscanned file public. |
| Object stored, DB update crashes | Reconciliation checks durable session/object, verifies metadata then completes or cleans orphan. |
| Download partial | Range-resume with version/ETag condition where supported to avoid mixing versions. |

### Interview questions and answers

**Q: Why signed upload?** Direct transfer with limited authority, keeps app on metadata path.

**Q: Multipart vs streaming?** Multipart assembles parts into one object; streaming delivers incremental media/bytes to consumer through suitable protocol.

**Q: Why background scanning?** Avoid blocking uploads while ensuring unauthorized or unsafe content never becomes READY.

### Related concepts and further reading

[Object storage](../08-infrastructure/object-storage.md) · [CDN](../08-infrastructure/cdn.md) · [Scheduler](../08-infrastructure/scheduler-task-queue.md)
