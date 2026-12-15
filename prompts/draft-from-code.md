# Draft from code

Get a first version of both diagrams from your repo. Fill in your main interaction, and pick a format:

- **Sketch, like the examples**: ask for Mermaid and paste it into Excalidraw (*More tools → Mermaid to Excalidraw*). Tidy it up, colour the boxes and export a PNG.
- **Mermaid**: code you paste in your README, where GitHub draws it. You can also restyle it or export an image on [mermaid.live](https://mermaid.live).
- **SVG**: an image file you add to your repo and show in your README.
- **Drawing plan**: a list of every box, part and arrow, so you draw it yourself on paper, in Figma or in Excalidraw.

```text
Read this repository and make two architecture diagrams for my README: one for the data flow, one for deployment.

My main interaction: [what someone does, and what they get back, in one sentence]
Format: [Mermaid flowcharts (flowchart LR) | one SVG file per diagram in docs/ | a drawing plan: a list of every box, part and arrow, so I can draw it myself]

Diagram 1: data flow
- One frame per device, server or service where the code runs: phone, laptop, big screen, Node server, database, Arduino, external API. Put the browser or runtime in its title.
- Inside each frame, one box per part that plays a role in the main interaction: my own files (main.js, server.js, …), the libraries (GSAP, Three.js, Socket.IO, supabase-js, …), Web APIs (Web Serial, getUserMedia, localStorage, …) and database tables. In each box, the function that does the work, such as fetch(), socket.emit('tile') or gsap.to().
- Colour the boxes by kind: blue for my own files, orange for libraries and Web APIs, purple for data and external services, green for hardware.
- Numbered arrows 1, 2, 3, … between those parts, in the order the code runs, from the moment the person acts until they see the result. Label each with one or two words, and add the protocol where data leaves a device (HTTPS, WebSocket, USB serial).
- End with an arrow back to the person: what they see or hear.

Diagram 2: deployment
- Dotted arrows from my laptop to the GitHub repo to each host (Vercel, Netlify, Render, Supabase, …) to the device that uses it.
- In each box: the build or start command (npm run build, node server.js, …) and the URL if the code or config shows it.
- Name the environment variables each host needs, never their values.
- Also show what doesn't come from GitHub: code uploaded to a board with the Arduino IDE, tables created in a dashboard instead of with migrations, external APIs you only call.

Only use what is in package.json, the config files or the code. Leave out parts that don't play a role in the main interaction.
Under each diagram, explain it in one sentence per number (data flow) or per host (deployment), naming the file and function.
If something isn't clear from the code, such as the host, a URL or how the database is set up, ask me instead of guessing.
```

[← Back to the README](../README.md)
