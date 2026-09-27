# Object Storage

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