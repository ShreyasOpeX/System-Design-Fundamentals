# Object Storage

## Architecture Diagram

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


## What is it?
Object storage stores large blobs as objects addressed by keys.

It is designed for massive scale and durability.

## Good use cases
Images, videos, PDFs, backups, archives, and datasets.

It is not a direct replacement for a transactional relational database.

## Metadata vs bytes
Database stores file_id, owner, name, size, and object_key. Object storage holds the actual bytes.

## Pre-signed URLs
The application authorizes a client and returns a temporary signed URL for direct upload/download. This avoids routing huge files through application servers.

## Multipart upload
Large files are split into parts for parallelism, resumability, and per-part retries.

## Durability
Providers may use replication and/or erasure coding internally. Rely on documented provider guarantees rather than assuming a particular internal mechanism.

## Lifecycle
Objects can move from hot to cool to archive storage classes as access patterns change.

## Versioning
Versioning protects against overwrites/deletes where supported.

## Security
Encryption at rest, TLS, access policies, signed URLs, least privilege, and audit logging.

## Common mistakes
Storing multi-GB blobs in the transactional DB by default; permanent public URLs for private data; proxying every byte through application servers; forgetting lifecycle cleanup.

## Quick revision
**Object storage = durable, scalable blob storage addressed by object keys.**

## Object key design

Object storage commonly addresses data using a bucket/container plus an object key.

The key should be stable, unique, and suitable for the access pattern.

Do not put sensitive information into object names if logs, URLs, or operational tools may expose those names.

## Pre-signed URL flow

The server first authenticates the user and checks authorization.

It then creates a short-lived signed URL scoped to the intended operation.

The client uses that URL directly with object storage.

This keeps authorization in the application while moving large bytes through the storage service.

## Multipart upload lifecycle

Initialize upload → upload parts → verify checksums → complete multipart upload → mark metadata READY.

If the client abandons the operation, the system needs expiration and cleanup.

## Object storage is not transactional metadata

Object storage is excellent for blobs but does not replace the relational metadata needed for ownership, permissions, version state, or application relationships.

A file system design normally combines both.
