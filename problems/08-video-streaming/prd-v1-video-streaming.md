## PRD – Video Streaming Platform V1 (Basic Upload)

### 1. Summary

Build a **basic video upload service** where users can upload videos and store them. Focus on core upload functionality without playback or advanced features.

### 2. Goals

- Enable users to **upload video files**.
- **Store videos** reliably.
- Provide basic **video metadata** management.

### 3. Non-goals

- No video playback or streaming yet.
- No video transcoding or format conversion.
- No video processing or thumbnails.
- No CDN or edge distribution.

### 4. Users & Use Cases

- **Content Creators**
  - Upload video files.
  - View uploaded videos and metadata.

- **Platform Administrators**
  - Monitor uploads.
  - Manage video storage.

### 5. Functional Requirements

- **Video Upload**
  - Accept video file uploads via HTTP/HTTPS.
  - Support common video formats (MP4, MOV, AVI, etc.).
  - Enforce maximum file size limits (e.g., 1GB for V1).
  - Store video files in object storage.

- **Video Metadata**
  - Store metadata for each video:
    - video ID,
    - filename,
    - file size,
    - format/codec,
    - duration (if extractable),
    - upload timestamp,
    - uploader/user ID.
  - Store metadata in database.

- **Video Management**
  - Users can:
    - view list of their uploaded videos,
    - view video metadata,
    - delete their videos.

- **Upload Status**
  - Track upload progress and status:
    - uploading,
    - completed,
    - failed.
  - Provide upload progress feedback to users.

### 6. Non-functional Requirements & Constraints

- **Storage**
  - Videos stored in object storage (S3-like).
  - Efficient storage of large video files.
  - Durability guarantees for uploaded videos.

- **Performance**
  - Upload speed limited by network; service overhead should be minimal.
  - Support resumable uploads for large files (optional but recommended).

- **Reliability**
  - Videos must not be lost after successful upload.
  - Handle upload failures gracefully.

### 7. Success Metrics

- Videos are successfully uploaded and stored.
- Upload failures are handled gracefully.
- System handles expected upload volume without issues.

### 8. Open Questions (for you to decide)

- How do you handle large file uploads (chunked uploads, resumable)?
- What maximum file size do you support and why?
- How do you extract video metadata (duration, codec) during upload?
