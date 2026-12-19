
<div align="center">
  <h1>Alisa</h1>
  <p><strong>Music, made personal.</strong></p>
  <p>A modern web music player with search, discovery, a playback queue, a personal library, and live synced lyrics.</p>

  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#api-overview">API</a> ·
  <a href="#developers">Developers</a> ·
  <a href="#community--support">Community</a>
</div>

---

## Overview

Alisa is a browser-based music player powered by a React interface and a Node.js server. It brings music discovery and playback into one interface, with the server handling catalog lookups and audio delivery.

## Features

- **Music Search** — Search for tracks, albums, artists, and playlists.
- **Music Discovery** — Browse curated recommendations and genre collections.
- **Playback Queue** — Add tracks, play next, and manage upcoming music.
- **Personal Library** — Save liked tracks locally on your device.
- **Recently Played** — Revisit tracks from your listening history.
- **Synced Lyrics** — View time-synchronised lyrics through LRCLIB when available.
- **Audio Seeking** — HTTP range-aware stream proxying.
- **Appearance Options** — Choose between dark and light themes.
- **Responsive Interface** — Optimised for desktop and mobile browsers.

## How It Works

Alisa uses a server-side playback flow.

1. **React Client** — Provides the player interface.
2. **Node.js Server** — Handles catalog requests, playback resolution, caching, and streaming.
3. **Lavalink v4** — Supplies search results and track metadata.
4. **yt-dlp** — Resolves playable audio sources on the server.
5. **Stream Proxy** — Handles audio delivery and HTTP range requests.
6. **LRCLIB** — Supplies synced lyrics when available.

## Requirements

- Node.js 20 or newer
- npm
- Lavalink v4 node
- yt-dlp

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/kanha-24/alisa.git
cd Alisa
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Configure your Lavalink connection:

```env
PORT=3000

LAVALINK_HOST=127.0.0.1
LAVALINK_PORT=2333
LAVALINK_AUTH=your_lavalink_password
LAVALINK_SECURE=false
```

Never commit your `.env` file or expose your credentials.

### 4. Install yt-dlp

Install yt-dlp on your server and make sure it is available through `PATH`.

### 5. Build and Start

```bash
npm run build
npm start
```

Open:

```text
http://localhost:3000
```

## Development

Start the backend:

```bash
npm run dev
```

Start the frontend in another terminal:

```bash
npx vite --config client/vite.config.js
```

## API Overview

| Endpoint | Description |
|---|---|
| `GET /api/health` | Server health |
| `GET /api/search` | Search music and collections |
| `GET /api/genres` | Retrieve genre collections |
| `GET /api/genre-meta` | Retrieve genre metadata |
| `GET /api/genre` | Retrieve genre tracks |
| `GET /api/lyrics` | Retrieve synced lyrics |
| `GET /api/stream` | Resolve and proxy audio streams |

## Project Structure

```text
Alisa/
├── client/
│   ├── public/
│   ├── src/
│   ├── index.html
│   └── vite.config.js
├── server/
│   └── index.js
├── .env.example
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## Deployment

Alisa requires a persistent Node.js environment with access to a Lavalink node.

- Configure the required environment variables.
- Install yt-dlp on the server.
- Build the frontend using `npm run build`.
- Start the application using `npm start`.
- Keep credentials private.
- Use HTTPS for public deployments.

Static-only hosting is not sufficient because Alisa requires its Node.js backend for API requests and audio streaming.

## Troubleshooting

| Problem | Possible Solution |
|---|---|
| Search returns no results | Check Lavalink connectivity and credentials. |
| Playback fails | Verify yt-dlp installation and availability. |
| Seeking does not work | Check HTTP range request support. |
| Lyrics unavailable | Matching lyrics may not exist in LRCLIB. |
| API requests fail | Verify that the Node.js server is running. |

---

## Developers

**Kanha** — Lead Developer

- GitHub: [@kanha-24](https://github.com/kanha-24)
- Discord: [Peter.sx](https://discord.com/users/1380157225921941537)
- Discord ID: `1380157225921941537`
- Additional Identity: `_heavnlyimpact`

**Soul** — Developer

- GitHub: [@soulhuyaarqt](https://github.com/soulhuyaarqt)
- Discord: [! Soul](https://discord.com/users/1404355902441652235)
- Discord ID: `1404355902441652235`
- Additional Identity: `urbby.ly`

---

## Community & Support

Join our community for support, updates, discussions, and announcements.

**[Join the Alisa Community](https://discord.gg/safar)**

---

## License

See the [LICENSE](LICENSE) file for the terms that apply to this repository.

---

<div align="center">
  <sub>Alisa · Music, made personal.</sub>
</div>
