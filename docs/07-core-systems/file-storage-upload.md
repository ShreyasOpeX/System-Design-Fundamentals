# File Storage + Upload — HLD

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
Client → Gateway → File Service → Metadata DB/Redis. File Service returns a pre-signed URL; client uploads directly to Object Storage. Upload events flow to Kafka for scanning, thumbnails, extraction, and indexing.

## Why pre-signed URLs?
The backend authenticates and authorizes the operation, then the client transfers bytes directly to object storage. This prevents application servers from becoming the bandwidth bottleneck.

## Multipart upload
Split a large file into parts for parallel upload, per-part retry, and resumability. If one part fails, retry that part instead of the entire file.

## Upload session
Persist upload ID, file ID, owner, expected parts, expiry, and state. A reconnecting client can discover missing parts.

## Lifecycle
INITIATED → UPLOADING → UPLOADED → PROCESSING → READY. Failure and expiry states should be explicit.

## Checksums
Use checksums to detect corruption. SHA-256 can act as a content fingerprint; providers may expose their own multipart checksum semantics.

## Async processing
FILE_UPLOADED → Kafka → malware scanner / thumbnail generator / metadata extractor / search indexer. For security-sensitive systems, keep files quarantined until scanning passes.

## Downloads
Client → File Service → authorization → temporary signed URL → CDN/Object Storage.

## Versioning
Use immutable objects per version and metadata pointing to the current version.

## Deletion
Soft delete/trash can provide recovery. Physical object deletion can happen asynchronously. A garbage collector should clean abandoned multipart uploads and orphaned objects.

## Security
TLS, encryption at rest, authentication/authorization, signed URLs, malware scanning, least privilege, and audit logging.

## Scaling
Metadata DB can use indexes, replicas, partitioning, or sharding. Object storage handles massive byte storage and durability. Redis can cache metadata and permissions.

## Interview point
> The application layer manages metadata, authorization, and upload sessions; large file bytes move directly between clients and object storage using temporary signed URLs.

## Quick revision
**DB answers “what is this file?” Object storage answers “where are the bytes?” Kafka answers “what processing should happen?”**

## Why application servers should not carry large files

If thousands of clients upload large files through application servers, the application tier becomes a bandwidth bottleneck.

Instead, the application authenticates the operation and returns a temporary signed URL. The client then transfers bytes directly to object storage.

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
