# Spicetify Party

**Listen Together. Anywhere.**

Spicetify Party is an open-source Spotify Desktop extension that brings collaborative listening to Spotify. Create a party, invite friends using a unique code, synchronize playback, and enjoy music together without leaving Spotify.

Built for the [Spicetify](https://spicetify.app/) ecosystem, the project aims to make synchronized social listening accessible to everyone.

> **Project Status:** In Development
> **Platform:** Spotify Desktop (Windows & macOS)
> **Distribution Goal:** Spicetify Marketplace

---

## Features

### Implemented

- **Party Creation:** Create a listening party directly inside Spotify.
- **Party Joining:** Join an existing party using a unique 6-character party code.
- **Member Presence:** See who has joined your listening party.
- **Host Identification:** Identify the party host.
- **Playback Synchronization:** Synchronize music playback between party members.
- **Shared Queue:** Maintain a collaborative listening queue.
- **Spotify Integration:** Use Spotify's native player for actual music playback.
- **Party Interface:** Access party controls through a custom interface integrated into Spotify's Now Playing area.
- **User Profiles:** Display Spotify profile information for party members.
- **Session Management:** Manage party activity and session lifecycle.

### Planned

- Dedicated WebSocket communication for real-time playback events.
- Redis integration for temporary playback state, presence, and event distribution.
- Improved playback synchronization with lower latency.
- Efficient playback updates instead of frequent database writes.
- Better reconnection and playback-state recovery.
- Public installation through the Spicetify Marketplace.

---

## Tech Stack

| Technology           | Purpose                                |
| -------------------- | -------------------------------------- |
| Spicetify            | Spotify Desktop integration            |
| React                | User interface                         |
| TypeScript           | Application logic                      |
| Supabase Auth        | User authentication                    |
| PostgreSQL           | Persistent application database        |
| Supabase Realtime    | Current real-time communication        |
| Supabase RLS         | Database access control                |
| Redis (planned)      | Temporary state and event distribution |
| WebSockets (planned) | Dedicated real-time communication      |

---

## Current Architecture

The current implementation uses Supabase as its backend platform.

```text
Spotify Desktop
      |
      v
Spicetify Extension
      |
      v
React + TypeScript
      |
      v
Supabase
  ├── Authentication
  ├── PostgreSQL
  ├── REST API
  ├── Realtime
  └── Row Level Security
      |
      v
Party Members
```

Spotify handles the actual music playback, while the extension coordinates party membership, playback information, and shared queue data.

---

## Planned Architecture

We intend to separate persistent data storage from real-time communication.

```text
Spotify Desktop
      |
      v
Spicetify Extension
      |
      v
WebSocket Backend
      |
      ├── Redis
      |    ├── Playback Snapshots
      |    ├── Presence
      |    └── Event Distribution
      |
      └── Supabase PostgreSQL
           ├── Users
           ├── Parties
           ├── Memberships
           └── Persistent Queue Data
```

### Why this change?

The current playback synchronization implementation relies on Supabase Realtime and periodic updates. This can introduce noticeable delays between party members.

The planned architecture will use:

- Immediate events for track changes, play/pause, and seeking.
- WebSockets for low-latency communication.
- Redis for temporary playback state and presence.
- Occasional position updates instead of continuous database writes.
- Supabase PostgreSQL for persistent application data.

Our goal is to achieve sub-second event delivery and significantly improve perceived playback synchronization.

*These are architectural goals, not measured performance guarantees.*

---

## Project Structure

```text
extension/
├── dist/
│   └── jam.js
├── scripts/
├── src/
│   ├── components/
│   │   ├── MemberItem.tsx
│   │   ├── PartyButton.tsx
│   │   ├── PartyHeader.tsx
│   │   ├── PartyIcon.tsx
│   │   ├── PartyPlayback.tsx
│   │   └── PartyQueue.tsx
│   │
│   ├── icons/
│   │
│   ├── lib/
│   │   ├── auth.ts
│   │   ├── party.ts
│   │   ├── playback.ts
│   │   ├── player.ts
│   │   ├── profile.ts
│   │   ├── queue.ts
│   │   └── supabase.ts
│   │
│   ├── screens/
│   │   ├── Home.tsx
│   │   ├── JoinParty.tsx
│   │   └── Lobby.tsx
│   │
│   ├── services/
│   │   ├── partyServices.ts
│   │   └── spotifyService.ts
│   │
│   ├── state/
│   │   └── partyState.ts
│   │
│   ├── styles/
│   ├── types/
│   ├── utils/
│   ├── app.tsx
│   └── party.css
│
└── package.json
```

---

## Development Setup

### Prerequisites

- Spotify Desktop
- Spicetify CLI
- Node.js and npm
- A Supabase project with the required database configuration

### Installation

1. Install [Spotify Desktop](https://www.spotify.com/download/).
2. Install and configure [Spicetify CLI](https://spicetify.app/docs/getting-started).
3. Clone this repository.
4. Navigate to the extension directory.

```bash
git clone YOUR_REPOSITORY_URL
cd "Spicetify Jam/extension"
npm install
```

5. Configure the required Supabase environment values using the project's environment setup.
6. Build the extension using the project's configured build script.

```bash
npm run build
```

7. Follow the Spicetify extension installation instructions for local development.

**Note:** The exact local installation command depends on the extension's current Spicetify configuration. Marketplace installation is planned and is not yet available.

---

## Spicetify Marketplace Distribution

Our goal is to make Spicetify Party installable directly through the Spicetify Marketplace.

Users should eventually be able to:

1. Open Spotify Desktop.
2. Open Spicetify Marketplace.
3. Search for **Spicetify Party**.
4. Install the extension.
5. Create or join a party and start listening together.

No manual source-code setup should be necessary for regular users.

Marketplace compatibility, packaging, repository metadata, and publication still need to be completed.

---

## Roadmap

- [x] Spotify Desktop integration
- [x] Custom Party interface
- [x] Party creation and joining
- [x] Unique party codes
- [x] Member presence
- [x] Spotify profile integration
- [x] Shared queue functionality
- [x] Initial playback synchronization
- [ ] Audit and separate existing playback synchronization logic
- [ ] Design dedicated WebSocket backend
- [ ] Integrate Redis
- [ ] Replace Supabase Realtime for live playback communication
- [ ] Implement event-driven playback synchronization
- [ ] Improve reconnection and state recovery
- [ ] Test synchronization across multiple devices
- [ ] Prepare Spicetify Marketplace packaging
- [ ] Publish to Spicetify Marketplace

---

## Contributing

Contributions, ideas, and feedback are welcome!

If you encounter a bug or have a feature request, please open an issue in the repository.

For major changes, consider opening an issue first to discuss the proposed implementation.

---

## License

This project is open source and licensed under the MIT License.

See [LICENSE](LICENSE) for details.

---

**Spicetify Party — Music is better together.**
