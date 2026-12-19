<div align="center">
  <h1>Alisa</h1>
  <p><strong>Music, made personal.</strong></p>
  <p>A modern web music player with search, discovery, a playback queue, a personal library, and live synced lyrics.</p>
  <p>
    <a href="https://discord.gg/safar">Community & Support</a>
    ·
    <a href="https://github.com/kanha-24">Developer GitHub</a>
    ·
    <a href="https://discord.com/users/1380157225921941537">Contact the developer</a>
  </p>
</div>

---

## Overview

Alisa is a browser-based music player powered by a React interface and a Node.js server. It brings music discovery and playback into one interface, with the server handling catalog lookups and audio delivery.

## Features

- **Music search** — search for tracks, albums, artists, and playlists.
- **Music discovery** — browse curated recommendations, editor's picks, and genre collections.
- **Playback queue** — add tracks, play the next track, and manage upcoming music.
- **Personal library** — save liked tracks locally on your device.
- **Recently played** — revisit tracks from your listening history.
- **Synced lyrics** — view time-synchronised lyrics when available through LRCLIB.
- **Audio seeking** — HTTP range-aware stream proxying supports seeking during playback.
- **Appearance options** — choose between the dark and light themes.
- **Responsive interface** — use the player across modern desktop and mobile browsers.

> Availability of search results, artwork, streams, and lyrics depends on the configured services and the availability of the requested content.

## How it works

Alisa uses a server-side playback flow. The browser communicates with the Alisa Node.js server; it does not connect directly to Lavalink.

1. **React client** provides the player interface and calls the local `/api` endpoints.
2. **Node.js server** handles catalog requests, playback resolution, caching, and stream delivery.
3. **Lavalink v4** supplies search results and track metadata.
4. **yt-dlp** resolves playable audio sources on the server.
5. **`/api/stream`** proxies audio and supports HTTP range requests for seeking.
6. **LRCLIB** supplies synced lyrics through `/api/lyrics` when matching lyrics are available.

Keep Lavalink credentials on the server. Never place them in frontend code or commit your `.env` file.

## Requirements

- Node.js 20 or newer
- npm
- A reachable Lavalink v4 node and its connection credentials
- `yt-dlp` installed on the server and available on `PATH`

The application does not include a hosted Lavalink node or a bundled `yt-dlp` executable. You must provide and maintain these dependencies yourself.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/kanha-24/alisa.git Alisa
cd Alisa
```

If your repository uses a different URL or folder name, use that URL and enter the extracted project directory.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the environment

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` with the details for your Lavalink node:

```env
PORT=3000

LAVALINK_HOST=127.0.0.1
LAVALINK_PORT=2333
LAVALINK_AUTH=replace_with_your_lavalink_password
LAVALINK_SECURE=false
```

| Variable | Description | Default |
|---|---|---|
| `PORT` | Port used by the Alisa web server | `3000` |
| `LAVALINK_HOST` | Lavalink hostname or IP address | `127.0.0.1` |
| `LAVALINK_PORT` | Lavalink REST port | `2333` |
| `LAVALINK_AUTH` | Lavalink authorization password | `youshallnotpass` in the example file |
| `LAVALINK_SECURE` | Use HTTPS to connect to Lavalink (`true` or `false`) | `false` |

Use the actual credentials configured on your Lavalink server. Do not use the example password in a public deployment.

### 4. Install yt-dlp

Install `yt-dlp` using the method recommended for your server operating system. Confirm that the `yt-dlp` command is available on `PATH` for the same operating-system user that runs Alisa.

### 5. Build and start

Build the frontend:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

Open `http://localhost:3000` in your browser, or replace the port with the value configured in `PORT`.

## Development

Run the Node.js server in development mode:

```bash
npm run dev
```

The `npm run dev` command starts the Node.js backend. In a second terminal, start Vite with `npx vite --config client/vite.config.js`. The Vite configuration proxies `/api` requests to `http://127.0.0.1:3000`. The frontend build output is written to `client/www` and is served by the Node.js application.

## API overview

The server exposes application endpoints under `/api`. The main endpoints include:

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Basic server health response |
| `GET /api/search` | Search music and collections |
| `GET /api/genres` | Retrieve genre collections and artwork metadata |
| `GET /api/genre-meta` | Retrieve metadata for a genre |
| `GET /api/genre` | Retrieve tracks for a genre |
| `GET /api/lyrics` | Look up lyrics through LRCLIB |
| `GET /api/stream` | Resolve and proxy audio streams |

The server implementation is the source of truth for request parameters and response formats.

## Project structure

```text
Alisa/
├── client/
│   ├── public/          # Static assets
│   ├── src/             # React application, API client, styles, and icons
│   ├── index.html       # Frontend HTML entry point
│   └── vite.config.js   # Vite configuration
├── server/
│   └── index.js         # Node.js API, Lavalink integration, and stream proxy
├── .env.example        # Environment variable template
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## Deployment notes

Alisa is a Node.js application with a server-side streaming component. Deploy it to an environment that can run a persistent Node.js process and reach your Lavalink node. The deployment environment must also have `yt-dlp` installed and available on `PATH`.

- Set `PORT` using the port assigned by your hosting provider.
- Configure the four Lavalink environment variables in the hosting provider's secret/environment settings.
- Build the frontend with `npm run build` during deployment.
- Start the application with `npm start`.
- Keep `.env`, Lavalink passwords, and other secrets out of Git.
- Use HTTPS for the public website and secure the connection to Lavalink when your node supports it.

A static-only host cannot run the Node.js API or proxy audio streams. The frontend and server must be deployed together or configured with an equivalent backend arrangement.

## Troubleshooting

| Problem | Things to check |
|---|---|
| Search returns no results | Confirm Lavalink is reachable and the host, port, and password are correct. |
| Playback cannot resolve a track | Check that `yt-dlp` is installed, executable, and available on the server's `PATH`. |
| Seeking does not work | Check that the stream source and hosting proxy allow HTTP range requests. |
| Lyrics are unavailable | LRCLIB may not have a matching entry for the selected track. |
| The website loads but API calls fail | Confirm the Node.js server is running and the frontend is using the correct server origin. |

## Credits

<div align="center">

### Development Team

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/kanha-24">
        <img src="https://github.com/kanha-24.png" width="100px" alt="Kanha"/>
        <br/>
        <strong>Kanha</strong>
      </a>
      <br/>
      <sub>Lead Developer</sub>
      <br/><br/>
      <sub>Discord: Peter.sx</sub>
      <br/>
      <sub>ID: 1380157225921941537</sub>
      <br/>
      <sub>_heavnlyimpact</sub>
    </td>
    <td align="center">
      <a href="https://github.com/soulhuyaarqt">
        <img src="https://github.com/soulhuyaarqt.png" width="100px" alt="Soul"/>
        <br/>
        <strong>Soul</strong>
      </a>
      <br/>
      <sub>Developer</sub>
      <br/><br/>
      <sub>Discord: ! Soul</sub>
      <br/>
      <sub>ID: 1404355902441652235</sub>
      <br/>
      <sub>urbby.ly</sub>
    </td>
  </tr>
</table>

</div>

- Community & support: [discord.gg/safar](https://discord.gg/safar)

## License

See the [`LICENSE`](LICENSE) file for the terms that apply to this repository. The README branding does not change the legal ownership or license terms stated in that file.

---

<div align="center">
  <sub>Alisa · Music, made personal.</sub>
</div>

## Android / Termux setup

You can prepare and run Alisa from an Android device using Termux. Install Termux from a trusted source such as F-Droid or the official Termux GitHub releases, then open it and run:

### 1. Install the required tools

```bash
pkg update -y && pkg upgrade -y
pkg install nodejs-lts git unzip nano -y
termux-setup-storage
```

Allow Termux storage access when Android asks. If `nodejs-lts` is unavailable in your configured repositories, try `pkg install nodejs -y` instead.

### 2. Extract the project

If `Alisa-Sakura-Glass.zip` is in your Android Downloads folder:

```bash
cd ~/storage/downloads
unzip Alisa-Sakura-Glass.zip -d Alisa
cd Alisa
```

If you placed the ZIP somewhere else, change the path to its actual location. You can also extract it with your file manager and `cd` into the extracted `Alisa` folder.

### 3. Install packages and configure Alisa

```bash
npm install
cp .env.example .env
nano .env
```

Update the Lavalink host, port, password, and secure setting in `.env`. Save in nano with `Ctrl+O`, press Enter, then exit with `Ctrl+X`. Keep `.env` private; it is excluded from Git.

### 4. Build and run

```bash
npm run build
npm start
```

Open `http://127.0.0.1:3000` in the browser on the same device. If you changed `PORT` in `.env`, use that port instead. Keep the Termux session running while using the server. Android may stop background processes to save battery.

For development, use two Termux sessions. In the first session:

```bash
cd ~/storage/downloads/Alisa
npm run dev
```

In the second session:

```bash
cd ~/storage/downloads/Alisa
npx vite --config client/vite.config.js
```

Open the Vite address printed in the second session. The Vite configuration proxies API requests to the backend on port `3000`.

## Push Alisa to GitHub from Termux

These steps publish the project source to your own GitHub repository. First create a **new empty repository** named `alisa` under your GitHub account at <https://github.com/new>. Do not initialize it with a README, license, or `.gitignore`, because this project already contains those files.

In Termux, enter the project folder and configure Git:

```bash
cd ~/storage/downloads/Alisa
git config --global user.name "kanha-24"
git config --global user.email "shubhamhande204@gmail.com"
git init
git add .
git commit -m "Initial Alisa release"
git branch -M main
git remote add origin https://github.com/kanha-24/alisa.git
git push -u origin main
```

If you created the repository under a different GitHub username or name, replace the remote URL with your repository's HTTPS URL. GitHub does not accept your account password for HTTPS Git operations. If Git prompts for credentials, enter your GitHub username and use a Personal Access Token with repository access as the password. Never put the token directly into the remote URL or commit it to the project.

### Push later updates

After editing files, run:

```bash
cd ~/storage/downloads/Alisa
git status
git add .
git commit -m "Describe your update"
git push
```

If Git says there is nothing to commit, there are no new tracked changes to publish. If `origin` is already configured, do not run `git remote add origin` again. Check it with:

```bash
git remote -v
```

### Important Git safety checks

Before pushing, verify that `.env` is not staged:

```bash
git status --short
git check-ignore .env
```

The `.env` file should be ignored. Do not force-add it with `git add -f`, and never publish Lavalink passwords, API keys, access tokens, or other secrets. If a secret was accidentally committed, removing the file in a later commit does not erase it from Git history; rotate the exposed credential immediately.
