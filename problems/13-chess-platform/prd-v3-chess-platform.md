## PRD – Chess Platform V3 (Matchmaking Engine)

### 1. Summary

Add an **automatic matchmaking engine** that pairs players of similar skill levels for games, eliminating the need for manual invitations.

### 2. Goals

- Automatically **match players** for games.
- Match players with **similar skill levels** (even if ratings not implemented yet, use basic matching).
- Provide **quick game start** without waiting for invitations.
- Support **different game modes** (rated, casual, time controls).

### 3. Non-goals

- No sophisticated rating system yet (that comes in V4).
- No complex matching algorithms (focus on basic skill-based matching).
- No tournament or league features.

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Matchmaking Queue**
  - Players can join matchmaking queue:
    - select game preferences (time control, rated/casual),
    - enter queue,
    - wait for match.
  - Players can leave queue at any time.

- **Matching Algorithm**
  - Match players based on:
    - skill level (basic rating or estimated skill),
    - game preferences (time control),
    - queue wait time (expand search if waiting long).
  - Match players quickly (< 30 seconds target).

- **Match Found**
  - When match found:
    - notify both players,
    - create game,
    - assign colors (random or based on rating),
    - start game automatically.
  - Players have short time to accept match (or auto-accept).

- **Game Modes**
  - Support different game modes:
    - **Casual**: no rating impact,
    - **Rated**: affects rating (even if basic rating system),
    - **Blitz**: fast time controls (e.g., 5+0, 3+2),
    - **Rapid**: moderate time controls (e.g., 10+0, 15+10),
    - **Classical**: longer time controls (e.g., 30+0).

- **Time Controls**
  - Implement chess clocks:
    - initial time (e.g., 5 minutes),
    - increment per move (e.g., +2 seconds),
    - time runs down on player's turn,
    - game ends if time runs out (timeout loss).
  - Display remaining time for both players.

- **Queue Management**
  - Efficiently manage matchmaking queue:
    - add/remove players,
    - find matches quickly,
    - handle players leaving queue.

### 5. Non-functional Requirements & Constraints

- **Matchmaking Speed**
  - Players should find matches quickly (< 30 seconds average).
  - Matching should be fair (similar skill levels).

- **Performance**
  - Matchmaking algorithm should be efficient.
  - Support many players in queue simultaneously.

- **User Experience**
  - Clear indication of queue status (waiting, match found).
  - Smooth transition from queue to game.

### 6. Success Metrics

- Players find matches quickly (< 30 seconds average wait time).
- Matched players have similar skill levels.
- Matchmaking system handles high player volume.

### 7. Open Questions (for you to decide)

- How do you estimate player skill for matching (if ratings not implemented)?
- How do you handle players with very high or very low skill (small player pool)?
- What matching algorithm do you use (ELO-based, rating range, etc.)?
