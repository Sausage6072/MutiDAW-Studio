# MutiDAW-Studio

A browser-based, real-time collaborative Digital Audio Workstation (DAW) designed to recreate the energy and workflow of an in-person studio session.

## Vision

MutiDAW-Studio enables multiple users to join a single studio room and build music together live.

A host can:
- Create a room with a custom name
- Protect it with a password
- Share an invite link
- Control room permissions (edit/listen)
- Act as the "producer chair" (playback authority)

Participants can:
- Add and edit tracks in real time
- See each other's cursors and active tracks
- Chat and optionally voice chat
- Hear synchronized playback with latency compensation

## Product Scope

### 1) Multi-Track Beat Sequencer
- Step sequencer (16/32 steps, expandable)
- Piano roll for melodies/chords
- MIDI note editing and velocity
- Quantization and snap-to-grid

### 2) Built-In Sound Library
- Genre-focused drum kits (808, trap, boom bap, acoustic, hyperpop)
- Synth presets (pads, plucks, basses, retro leads)
- Sample packs (FX, risers, vocal chops, textures)
- Custom sample upload per session/user

### 3) Real-Time Collaboration
- Live cursor/presence indicators
- Track-level focus highlighting
- Activity feed (who added/changed what)
- In-app text chat
- Optional voice chat

### 4) Mixer Panel
- Volume, pan, mute, solo per track
- Basic inserts/sends:
  - Reverb
  - Delay
  - EQ
  - Compression
  - Distortion

### 5) Studio Mode (Immersive UI)
- Studio-themed layout and components
- Animated level meters/rack visuals
- User avatars in virtual studio space
- "Producer chair" lock for transport controls

## Suggested Technical Architecture

### Frontend
- **Framework:** React + TypeScript + Vite
- **State:** Zustand or Redux Toolkit for local/editor state
- **Audio:** Web Audio API + AudioWorklets + Tone.js (optional for rapid prototyping)
- **Realtime Client:** Socket.IO client or native WebSocket wrapper
- **Rendering:** Canvas/WebGL for piano-roll and studio meters (if needed for performance)

### Backend
- **Runtime:** Node.js + TypeScript
- **Realtime Gateway:** Socket.IO server or ws server
- **Authoritative Session Engine:** single source of truth for room state
- **Persistence:** PostgreSQL (sessions, users, room metadata) + Redis (ephemeral collaboration state)
- **Object Storage:** S3-compatible storage for uploaded samples and exports

### Realtime Sync Model
- Server-authoritative event processing
- Event types:
  - `track.create`, `track.update`, `track.delete`
  - `clip.create`, `clip.update`, `clip.delete`
  - `mixer.update`
  - `presence.cursor`, `presence.trackFocus`
  - `transport.play`, `transport.stop`, `transport.seek`
- Broadcast applied patch + revision number
- Client-side prediction only for low-risk UI actions
- Conflict policy: last-write-wins for non-musical metadata, timestamp/position-aware merge for MIDI clips

### Latency Strategy
- Shared transport clock with server timestamps
- Drift correction every N seconds
- Playback scheduling with look-ahead window
- Optional region-based relay scaling if global usage grows

## Data Model (Initial)

### Room
- `id`
- `name`
- `visibility` (`public` | `private`)
- `password_hash` (optional)
- `host_user_id`
- `created_at`, `updated_at`

### RoomMember
- `room_id`
- `user_id`
- `role` (`host` | `editor` | `listener`)
- `is_online`
- `last_seen_at`

### ProjectSession
- `id`
- `room_id`
- `tempo`
- `time_signature`
- `global_swing`
- `version`

### Track
- `id`
- `session_id`
- `name`
- `type` (`drum` | `instrument` | `audio`)
- `order_index`
- `volume`, `pan`, `mute`, `solo`

### Clip / Pattern
- `id`
- `track_id`
- `start_bar`, `length_bars`
- `steps` (for sequencer tracks)
- `midi_notes` (for piano roll tracks)

### EffectChain
- `track_id`
- ordered list of effects + params

### ActivityEvent
- `id`
- `room_id`
- `user_id`
- `event_type`
- `payload`
- `created_at`

## Permissions

- **Host:** full controls, invites, password, export, role management, producer chair
- **Editor:** can modify tracks/clips/mixer
- **Listener:** read-only audio playback and chat only

## Export Targets
- Full mix: WAV, MP3
- MIDI stems
- Individual audio stems per track

## MVP Roadmap

### Milestone 1: Core Room + Realtime Foundation
- Room create/join flow
- Permission roles
- WebSocket presence + heartbeat
- Authoritative room/session state

### Milestone 2: Sequencer + Basic Instruments
- 16-step drum sequencer
- Basic piano roll
- Starter drum kit + synth presets
- Host transport control

### Milestone 3: Collaboration UX
- Live cursors and track focus
- Activity feed
- In-app text chat

### Milestone 4: Mixer + Effects
- Volume/pan/mute/solo
- Reverb/delay/EQ/compression/distortion

### Milestone 5: Persistence + Export
- Auto-save session snapshots
- Version history + restore
- WAV/MP3 + stem export

## Non-Functional Requirements
- Sub-100ms perceived collaboration feedback for local region users
- Graceful reconnection and state recovery
- Audit-friendly event log per session version
- Horizontal scalability for realtime rooms
- Secure private rooms and file uploads

## Future Extensions
- Voice chat with spatial studio placement
- AI-assisted drum/chord suggestions
- Marketplace for shared kits and presets
- Plugin API for custom instruments/effects

