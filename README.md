# Tumble Guys — Multiplayer Server

WebSocket relay server for the Tumble Guys online race game.

## Deploy to Render (free, always-on)

1. Put these files in a GitHub repo.
2. On [render.com](https://render.com): **New → Blueprint** → pick the repo.
3. Render reads `render.yaml` and provisions the server automatically.
4. Copy the public URL it gives you (e.g. `tumble-guys-server.onrender.com`)
   and paste it into the game's **PLAY ONLINE** server box.

## Run locally

```bash
npm install
node server.js
```

Server listens on `PORT` (default 8080). Health check at `/health`.
