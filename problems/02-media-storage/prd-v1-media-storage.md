## PRD – Media Upload & Storage Service V1 (Basic Upload/Download)

### 1. Summary

Build a **simple file storage service** where users can upload files and later download them via a link. Focus on correctness and basic durability, not scale or advanced features.

### 2. Goals

- Allow users to **upload files** (documents, images, videos) of modest size.
- Allow users to **download previously uploaded files** reliably.
- Store files in a way that is **durable and simple to operate**.

### 3. Non-goals

- No sharing, collaboration, or permissions beyond basic ownership.
- No file versioning.
- No sync clients or offline support.
- No deduplication or CDN/edge optimization yet.

### 4. Users & Use Cases

- **Registered users** (or simple single-tenant user for now):
  - Upload files for personal backup.
  - Download files later from the web UI or API.

### 5. Functional Requirements

- **Upload File**
  - Accept file uploads via HTTP/HTTPS.
  - Store file along with:
    - owner/user ID,
    - original filename,
    - size,
    - MIME type,
    - upload timestamp.
  - Return a file identifier or URL that can be used to download later.
  - Enforce a **maximum file size** appropriate for a basic MVP.

- **Download File**
  - Given a valid file identifier or URL:
    - authenticate the owner (if you assume auth in V1),
    - stream or return the file bytes to the client.

- **List Files (Optional but Recommended)**
  - For a user, list uploaded files with basic metadata.

### 6. Non-functional Requirements & Constraints

- **Traffic & Scale (V1)**
  - Modest number of users and daily uploads.
  - Assume single-region deployment.

- **Durability**
  - Uploaded files must not be lost.
  - Use **object storage** or a durable file store.

- **Performance**
  - Upload and download speeds limited mostly by network; service overhead should be small.

- **Security**
  - Access control: users should not be able to access other users’ files.
  - Basic authentication/authorization (or document your simplifying assumption).

### 7. Success Metrics

- Files uploaded are reliably downloadable after creation.
- No unauthorized access to other users’ files.
- Service supports expected small/medium traffic without issues.

### 8. Open Questions (for you to decide)

- How do you authenticate users in V1 (simple vs full auth)?
- Do you support public links or only authenticated downloads?
- What max file size do you choose and why?

