## PRD – Video Streaming Platform V3 (Streaming Playback)

### 1. Summary

Enable **video playback** so users can stream and watch videos in their browser or app with support for different quality levels.

### 2. Goals

- Enable users to **stream and watch videos**.
- Support **multiple quality levels** for adaptive playback.
- Provide **smooth playback** experience.

### 3. Non-goals

- No CDN integration yet (that comes in V4).
- No advanced features like subtitles, chapters, or playlists.
- No live streaming (still focus on uploaded videos).

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Video Playback**
  - Users can play videos:
    - via web player or mobile app,
    - select quality level manually, or
    - auto-select quality based on bandwidth.
  - Support HTML5 video player or similar.

- **Streaming Protocol**
  - Serve videos using HTTP progressive download or HLS/DASH:
    - support seeking (jump to any timestamp),
    - support quality switching,
    - efficient bandwidth usage.

- **Quality Selection**
  - Users can:
    - manually select quality (360p, 720p, 1080p),
    - auto-select quality based on connection speed.
  - System recommends quality based on:
    - available bandwidth,
    - device capabilities.

- **Playback Features**
  - Basic playback controls:
    - play/pause,
    - seek/scrub,
    - volume control,
    - fullscreen.
  - Show video progress and duration.

- **Video Metadata for Playback**
  - Expose video information:
    - title,
    - duration,
    - available quality levels,
    - thumbnail.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Video playback should start quickly (< 2–3 seconds).
  - Smooth playback without buffering (for users with adequate bandwidth).
  - Support seeking to any timestamp.

- **Bandwidth**
  - Efficient bandwidth usage:
    - serve appropriate quality for connection,
    - minimize unnecessary data transfer.

- **Scalability**
  - Handle many concurrent video streams.
  - Efficiently serve video files to many users.

### 6. Success Metrics

- Videos play smoothly for users.
- Playback starts quickly.
- System handles concurrent streams efficiently.

### 7. Open Questions (for you to decide)

- What streaming protocol do you use (HLS, DASH, progressive download)?
- How do you handle bandwidth detection and quality switching?
- How do you prevent unauthorized video access or downloading?
