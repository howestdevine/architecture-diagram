# Real-time

Many phones and one big screen, through a server.

## Data flow

![Data flow of Mosaic: many phones, a Node server and a big screen](../images/realtime-flow.png)

1. Someone picks a colour in the UI on their phone.
2. A tap hands the tile to `main.js`.
3. `emit('tile')` sends it to the server over a WebSocket (`socket.io-client` → Socket.IO).
4. `server.js` writes the colour into `mosaic[]`, an array in memory.
5. `io.emit('state')` sends the new mosaic to the big screen.
6. On `'state'`, the big screen's `main.js` adds the new tile and hands it to GSAP.
7. GSAP scales the tile in, inside the Three.js scene (`InstancedMesh`).
8. Everyone in the room sees the mosaic grow.

## Deployment

![Deployment of Mosaic: your laptop, GitHub, Netlify and Render](../images/realtime-deploy.png)

Every push to GitHub updates two hosts. Netlify builds the Vite app and serves it to the phones and the big screen. `VITE_SERVER_URL` tells the app where the server is. Render runs the Node server with `node server.js`. The mosaic only lives in the server's memory, so a restart clears it.

[← All examples](../README.md#examples)
