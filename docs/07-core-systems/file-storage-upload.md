# File Storage + Upload — HLD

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