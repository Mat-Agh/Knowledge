# File storage and media grants

**Status:** Active
**Last updated:** 2026-12-01

Secure direct-to-object-storage pattern using presigned grants, integrity verification, and strict metadata control.

## Grant flow

Services must never proxy large multi-megabyte media blobs through application heap memory when object storage supports presigned URLs:
1. **Reserve grant (`POST /media/upload-grants`):** Validate caller authorization, declared MIME type allowlist, and maximum byte ceiling (`Content-Length` policy); store a `PENDING` media metadata record and issue a short-lived presigned `PUT` URL bound to exact key, content type, and SHA-256 digest (when supported).
2. **Direct client upload:** Client uploads encrypted/validated bytes directly to object storage (`MinIO` / S3-compatible).
3. **Confirm / finalize (`POST /media/{id}/complete`):** Service heads the object in storage (`HEAD`), verifies actual object size bounds and checksum metadata, transitions record to `READY`, and emits domain events if needed.
4. **Authorized download (`GET /media/{id}/download-grant`):** Enforce ACL on every request and mint a short-lived presigned `GET` URL (`Content-Disposition: attachment` for user uploads).

## Hard security rules

- Never trust client-supplied filenames or paths in object keys — generate opaque UUID/ULID storage keys internally.
- Strip or re-encode unsafe active content (e.g., reject arbitrary active SVG/HTML inline rendering on primary app origins).
- Schedule background cleanup jobs for expired `PENDING` grants and orphaned storage objects.

## Navigation

- Up: [Spring Boot Kotlin](README.md)
- Related: [security.md](security.md) · [Shared security](../../../../shared/security/README.md)
