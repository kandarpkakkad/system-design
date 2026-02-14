## PRD – Media Upload & Storage Service V4 (Versioning & Sharing)

### 1. Summary

Introduce **file versioning** and **sharing capabilities** so users can collaborate and safely modify files over time.

### 2. Goals

- Allow users to **maintain multiple versions** of the same file.
- Provide **sharing links** to grant others access to files or folders.
- Keep permissions and version history understandable and auditable.

### 3. Non-goals

- No real-time collaborative editing (Google Docs-style).
- No granular per-line diffing; focus on file-level versions.
- No sophisticated organizational RBAC hierarchies yet.

### 4. New/Updated Functional Requirements

- **File Versioning**
  - Each update to a file creates a **new version**.
  - Users can:
    - see version history (timestamps, size, metadata),
    - download specific versions,
    - optionally restore a previous version as the current one.

- **Sharing**
  - Users can generate **share links**:
    - view-only at minimum, edit access optional.
  - Share links may be:
    - public (anyone with link),
    - or restricted (authenticated users only), depending on your assumptions.
  - Support sharing individual files; folder-level sharing is a plus.

- **Access Control**
  - Creator/owner should always retain the ability to revoke share links.

### 5. Non-functional Requirements & Constraints

- **Storage Growth**
  - Versioning increases storage usage; consider:
    - full copy per version vs incremental storage (design choice).

- **Security**
  - Share links should be **hard to guess** and revocable.
  - Enforce access control on all versioned objects.

### 6. Success Metrics

- Users can safely modify files without losing old versions.
- Shared links behave predictably and securely.
- Revoked links immediately stop granting access.

### 7. Open Questions (for you to decide)

- Do you store full file copies per version or use diff/incremental storage?
- What default access level do share links have (public vs authenticated)?
- How do you expose and limit version history (max versions, retention policy)?
