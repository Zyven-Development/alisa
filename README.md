<div align="center">
  <h1>Alisa</h1>
  <p><strong>Music, made personal.</strong></p>
  <p>A modern web music player with search, discovery, a playback queue, a personal library, and live synced lyrics.</p>
  <p>
    <a href="#community-support">Community & Support</a>
    ·
    <a href="#developers">Developers</a>
    ·
    <a href="#developers">Contact</a>
  </p>
</div>---

Overview

Alisa is a browser-based music player powered by a React interface and a Node.js server. It brings music discovery and playback into one interface, with the server handling catalog lookups and audio delivery.

Features

- Music search — search for tracks, albums, artists, and playlists.
- Music discovery — browse curated recommendations, editor's picks, and genre collections.
- Playback queue — add tracks, play the next track, and manage upcoming music.
- Personal library — save liked tracks locally on your device.
- Recently played — revisit tracks from your listening history.
- Synced lyrics — view time-synchronised lyrics when available through LRCLIB.
- Audio seeking — HTTP range-aware stream proxying supports seeking during playback.
- Appearance options — choose between dark and light themes.
- Responsive interface — use the player across modern desktop and mobile browsers.

«Availability of search results, artwork, streams, and lyrics depends on the configured services and the availability of the requested content.»

How It Works

Alisa uses a server-side playback flow. The browser communicates with the Alisa Node.js server; it does not connect directly to Lavalink.

1. React client provides the player interface and calls the local "/api" endpoints.
2. Node.js server handles catalog requests, playback resolution, caching, and stream delivery.
3. Lavalink v4 supplies search results and track metadata.
4. yt-dlp resolves playable audio sources on the server.
5. "/api/stream" proxies audio and supports HTTP range requests for seeking.
6. LRCLIB supplies synced lyrics through "/api/lyrics" when matching lyrics are available.

Keep Lavalink credentials on the server. Never place them in frontend code or commit your ".env" file.

Requirements

- Node.js 20 or newer
- npm
- A reachable Lavalink v4 node and its connection credentials
- "yt-dlp" installed on the server and available on "PATH"

The application does not include a hosted Lavalink node or a bundled "yt-dlp" executable. You must provide and maintain these dependencies yourself.

Getting Started

1. Clone the Repository

git clone https://github.com/kanha-24/alisa.git Alisa
cd Alisa

2. Install Dependencies

npm install

3. Configure Environment Variables

Copy the example environment file:

cp .env.example .env

Edit ".env" with your Lavalink configuration:

PORT=3000

LAVALINK_HOST=127.0.0.1
LAVALINK_PORT=2333
LAVALINK_AUTH=replace_with_your_lavalink_password
LAVALINK_SECURE=false

Variable| Description| Default
"PORT"| Port used by the Alisa web server| "3000"
"LAVALINK_HOST"| Lavalink hostname or IP address| "127.0.0.1"
"LAVALINK_PORT"| Lavalink REST port| "2333"
"LAVALINK_AUTH"| Lavalink authorization password| Example password
"LAVALINK_SECURE"| Use HTTPS to connect to Lavalink| "false"

Use the actual credentials configured on your Lavalink server. Never use example credentials in a public deployment.

4. Install yt-dlp

Install "yt-dlp" using the method recommended for your server operating system. Confirm that the command is available on "PATH" for the same operating-system user that runs Alisa.

5. Build and Start

npm run build
npm start

Open "http://localhost:3000" in your browser.

Development

Run the Node.js server in development mode:

npm run dev

The "npm run dev" command starts the Node.js backend.

In a second terminal, start Vite:

npx vite --config client/vite.config.js

The Vite configuration proxies "/api" requests to "http://127.0.0.1:3000".

The frontend build output is written to "client/www" and is served by the Node.js application.

API Overview

The server exposes application endpoints under "/api".

Endpoint| Purpose
"GET /api/health"| Basic server health response
"GET /api/search"| Search music and collections
"GET /api/genres"| Retrieve genre collections and artwork metadata
"GET /api/genre-meta"| Retrieve metadata for a genre
"GET /api/genre"| Retrieve tracks for a genre
"GET /api/lyrics"| Look up lyrics through LRCLIB
"GET /api/stream"| Resolve and proxy audio streams

The server implementation is the source of truth for request parameters and response formats.

Project Structure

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

Deployment

Alisa is a Node.js application with a server-side streaming component.

- Use an environment that supports persistent Node.js processes.
- Configure your Lavalink environment variables.
- Install "yt-dlp" on the server.
- Build the frontend with "npm run build".
- Start the application using "npm start".
- Keep ".env" and all credentials private.
- Use HTTPS for public deployments.

A static-only host cannot run the Node.js API or proxy audio streams. The frontend and server must be deployed together or configured with an equivalent backend arrangement.

Troubleshooting

Problem| Things to Check
Search returns no results| Check Lavalink connectivity and credentials.
Playback cannot resolve a track| Check that "yt-dlp" is installed and available on "PATH".
Seeking does not work| Check HTTP range request support.
Lyrics are unavailable| LRCLIB may not have matching lyrics.
API requests fail| Confirm that the Node.js server is running.

---

Developers

Kanha

Lead Developer

- GitHub: "@kanha-24" (https://github.com/kanha-24)
- Discord: "Peter.sx" (https://discord.com/users/1380157225921941537)
- Discord ID: "1380157225921941537"
- Additional identity: "_heavnlyimpact"

Soul

Developer

- GitHub: "@soulhuyaarqt" (https://github.com/soulhuyaarqt)
- Discord: "! Soul" (https://discord.com/users/1404355902441652235)
- Discord ID: "1404355902441652235"
- Additional identity: "urbby.ly"

---

Community & Support

Join our community for support, updates, discussions, and announcements.

"Join our Community" (https://discord.gg/safar)

---

License

See the ""LICENSE"" (LICENSE) file for the terms that apply to this repository.

---

<div align="center">
  <sub>Alisa · Music, made personal.</sub>
</div>
