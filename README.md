# GeoFS Passenger — Camera-only passenger view for GeoFS

This repository contains a starter Tampermonkey userscript, an optional Chrome extension scaffold, and a minimal Node.js WebSocket relay server to let two users share a camera view in GeoFS (host shares camera, passenger views it).

Warning: this project only syncs the camera (passenger view). It does NOT share flight controls or aircraft inputs.

Features
- Tampermonkey userscript to run on GeoFS and sync camera transforms.
- Chrome extension scaffold (manifest + content script) to inject the same functionality.
- Minimal WebSocket relay server (Node + ws) to relay camera messages between peers.
- Example test page for quick local testing.

Quick start (local testing)
1. Run the server locally:
   - Install dependencies: `npm install`
   - Start server: `npm start`
   - By default the server listens on ws://localhost:8080

2. Install the userscript:
   - In Tampermonkey, create a new script and paste `userscript/geofs-passenger.user.js`.
   - Edit the WS_URL constant in the script to point to your server (ws://localhost:8080 for local testing).

3. On two machines/browsers, open GeoFS (https://www.geoFS.com/) and use the UI injected by the script to create/join a room. One user "Share (host)" and the other "Watch (passenger)".

Deployment
- For public use, deploy the server to a host that supports WebSockets over WSS (Render, Railway, Replit, etc.) and update the script's WS_URL to a wss:// URL.

Next steps
- I recommend testing locally first. If you want, I can add a GitHub Actions workflow to build/publish a Chrome extension or add a one-click deploy button for Render.

See other files for usage and implementation details.
