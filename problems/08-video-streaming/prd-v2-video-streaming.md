## PRD – Video Streaming Platform V2 (Transcoding Pipeline)

### 1. Summary

Add a **video transcoding pipeline** to convert uploaded videos into multiple formats and quality levels optimized for streaming playback.

### 2. Goals

- **Transcode videos** into streaming-optimized formats.
- Generate **multiple quality levels** (e.g., 480p, 720p, 1080p).
- Process videos **asynchronously** without blocking uploads.

### 3. Non-goals

- No adaptive bitrate streaming (ABR) yet (that comes with playback).
- No complex video editing or effects.
- No live streaming (focus on uploaded videos).

### 4. New/Updated Functional Requirements (on top of V1)

- **Transcoding Pipeline**
  - After video upload:
    - queue video for transcoding,
    - transcode into multiple formats/qualities,
    - store transcoded versions.
  - Support common streaming formats (H.264, VP9, etc.).

- **Quality Levels**
  - Generate multiple quality versions:
    - low quality (e.g., 360p or 480p),
    - medium quality (e.g., 720p),
    - high quality (e.g., 1080p or original).
  - Each quality level stored as separate file.

- **Transcoding Status**
  - Track transcoding status:
    - queued,
    - processing,
    - completed,
    - failed.
  - Users can see transcoding progress.

- **Background Processing**
  - Transcoding runs asynchronously:
    - upload completes immediately,
    - transcoding happens in background,
    - users notified when transcoding completes.

- **Thumbnail Generation**
  - Generate video thumbnails:
    - one or multiple thumbnails per video,
    - used for video previews.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Transcoding should not block uploads.
  - Transcoding completes within reasonable time (minutes to hours depending on video length).

- **Scalability**
  - Handle many concurrent transcoding jobs.
  - Scale transcoding workers based on queue depth.

- **Storage**
  - Transcoding increases storage requirements (multiple versions per video).
  - Efficiently manage storage for transcoded videos.

### 6. Success Metrics

- Videos are transcoded successfully into multiple quality levels.
- Transcoding completes within acceptable time.
- System handles transcoding queue without backlog buildup.

### 7. Open Questions (for you to decide)

- How do you prioritize transcoding jobs (FIFO, by video size, by user priority)?
- What transcoding formats and codecs do you support?
- How do you handle transcoding failures and retries?
