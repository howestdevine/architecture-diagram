# Architecture Diagram

Someone who has never seen your project should understand how it is built in 30 seconds: which devices and servers are involved, what runs on each of them, and how the data moves between them when someone uses it.

An architecture diagram shows exactly that. It's also the first thing you show whenever you explain your code: in a presentation, at a jury or in a code review.

![An architecture diagram with the four questions pointed out: where it runs, what it's built with, where it's deployed and how the data flows](images/overview.png)

## How

Add an architecture diagram to the README of your repo. Keep it to one screen. It answers four questions.

**1. Where does it run?**<br>
Every device, server and service involved: a phone, a laptop, a big screen, a Node server, a database, an Arduino, an external API.

**2. What is it built with?**<br>
The main libraries and Web APIs for each part, and the functions that do the work: Vite, GSAP, Three.js, Web Serial, `fetch()`, …

**3. Where is it deployed?**<br>
The host of every part, and how your code gets there from GitHub. Some parts aren't hosted: they run locally or are uploaded to a board.

**4. How does the data flow?**<br>
The numbered steps of your main interaction: what someone does, and what they get back, from the moment they act until they see the result. Show which parts pass it on to each other: your own files, the libraries and the services.

Too much for one diagram? Split it in two, like the examples below: one for the data flow (questions 1, 2 and 4) and one for deployment (question 3).

## How to draw it

Use any tool you like: pen and paper, Figma, Excalidraw, Mermaid, … There are no fixed rules for boxes or arrows, as long as the diagram answers the four questions. Check the examples below: each one is drawn in a different way.

## Examples

### Static website

Everything runs on the phone, after it loads the site. 

Drawn in Mermaid.

**Data flow**

```mermaid
flowchart LR
  person((Person))
  subgraph phone["Phone · Safari / Chrome · Vite app"]
    screen["Screen<br/>index.html · CSS"]
    main["main.js<br/>saveQuestion()<br/>answers from content.json"]
    gsap["GSAP<br/>reveal timeline"]
    store[("localStorage<br/>saved questions")]
  end

  person -->|1 types| screen
  screen -->|2 submit| main
  main -->|3 setItem| store
  main -->|4 play| gsap
  gsap -->|5 reveal| screen
```

1. Someone types a question they would never ask out loud.
2. On submit, the form hands the question to `main.js`.
3. `saveQuestion()` stores it with `localStorage.setItem()`, on this phone only. Nothing goes to a server.
4. `main.js` picks an answer from `content.json` and plays the GSAP reveal timeline.
5. GSAP animates the answer card onto the screen: "You're not the only one who wondered this."

**Deployment**

```mermaid
flowchart LR
  laptop["Your laptop<br/>npm run dev"]
  repo[("GitHub repo<br/>stores your code")]
  vercel["Vercel<br/>npm run build → dist/"]
  phone["Phone<br/>unsaid.vercel.app"]

  laptop -.->|git push| repo
  repo -.->|starts a build| vercel
  vercel -.->|HTML, CSS, JS| phone
```

GitHub stores your code. Every push starts a build on Vercel, which serves the files in `dist/` to the phone.

### API

A phone, a serverless function and an external API. 

Drawn as a sketch.

**Data flow**

![Data flow of Leafcheck: a phone, a serverless function and the Claude API](images/api-flow.png)

1. The person taps the snap button under the camera view.
2. `main.js` grabs the frame from the `<video>`, which `getUserMedia()` fills with the camera, and turns it into a JPEG with `canvas.toBlob()`.
3. `fetch()` posts the JPEG to `api/diagnose.js`, a serverless function.
4. The handler passes the image and a prompt to the Anthropic SDK.
5. `messages.create()` calls the Claude API over HTTPS, with the key from `process.env`.
6. The model answers with a short diagnosis.
7. The function sends the advice back to `main.js` as JSON.
8. `main.js` fills the result card and plays the GSAP timeline.
9. GSAP reveals the advice on the screen, next to the photo.

**Deployment**

![Deployment of Leafcheck: your laptop, GitHub and Vercel](images/api-deploy.png)

Every push to GitHub starts a build on Vercel. Vercel serves the built files in `dist/` and runs `api/diagnose.js` as a serverless function. The API key is never pushed: on your laptop it is in `.env.local`, which is in `.gitignore`, and on Vercel it is an environment variable. The Claude API isn't deployed by you: you only call it.

### Real-time

Many phones and one big screen, through a server. 

Drawn in the style of a design tool.

**Data flow**

![Data flow of Mosaic: many phones, a Node server and a big screen](images/realtime-flow.png)

1. Someone picks a colour in the UI on their phone.
2. A tap hands the tile to `main.js`.
3. `emit('tile')` sends it to the server over a WebSocket (`socket.io-client` → Socket.IO).
4. `server.js` writes the colour into `mosaic[]`, an array in memory.
5. `io.emit('state')` sends the new mosaic to the big screen.
6. On `'state'`, the big screen's `main.js` adds the new tile and hands it to GSAP.
7. GSAP scales the tile in, inside the Three.js scene (`InstancedMesh`).
8. Everyone in the room sees the mosaic grow.

**Deployment**

![Deployment of Mosaic: your laptop, GitHub, Netlify and Render](images/realtime-deploy.png)

Every push to GitHub updates two hosts. Netlify builds the Vite app and serves it to the phones and the big screen. `VITE_SERVER_URL` tells the app where the server is. Render runs the Node server with `node server.js`. The mosaic only lives in the server's memory, so a restart clears it.

### Hardware

An Arduino, a laptop and a database. 

Drawn in the style of pen and paper.

**Data flow**

![Data flow of Doomwheel: an Arduino, a laptop and a database](images/hardware-flow.png)

1. The visitor turns the wheel to scroll a fictional feed, or presses the button when it starts to feel off.
2. `sketch.ino` reads the encoder and button pins.
3. It sends the values over USB with `Serial.println()`. In Chrome, `serial.js` reads them with Web Serial.
4. The wheel position goes to GSAP.
5. `gsap.to(feed)` scrolls the feed on the screen.
6. A button press goes to `db.js`.
7. `supabase-js` inserts the post number into the `noticed` table.
8. `rpc('average')` returns the average post number of all visitors.
9. `db.js` puts the result on the screen.
10. The visitor sees: "You noticed at post 12. Most visitors: post 19."

**Deployment**

![Deployment of Doomwheel: your laptop, GitHub, Vercel, the Arduino and Supabase](images/hardware-deploy.png)

The web app goes from GitHub to Vercel on every push. The laptop in the hallway opens it full screen in Chrome. The `noticed` table and the `average()` function are migrations in `supabase/migrations/`, and a GitHub Action runs `supabase db push`. The Supabase keys are environment variables in Vercel. The Arduino sketch is uploaded from the Arduino IDE over USB.

## Prompts

AI may help you draw it, as long as the diagrams match your code and you can explain them. If your course asks you to document AI use, note these prompts. Use them in a tool that can read your repo (Claude Code, Copilot, Cursor).

**Draft from code**<br>
Get a first version of both diagrams from your repo. Fill in your main interaction, and pick a format:

- **Mermaid**: code you paste in your README, where GitHub draws it. You can also paste it into Excalidraw (*Mermaid to Excalidraw*) or [mermaid.live](https://mermaid.live) to restyle it or export an image.
- **SVG**: an image file you add to your repo and show in your README.
- **Drawing plan**: a list of every box, part and arrow, so you draw it yourself on paper, in Figma or in Excalidraw.

```text
Read this repository and make two architecture diagrams for my README: one for the data flow, one for deployment.

My main interaction: [what someone does, and what they get back, in one sentence]
Format: [Mermaid flowcharts (flowchart LR) | one SVG file per diagram in docs/ | a drawing plan: a list of every box, part and arrow, so I can draw it myself]

Diagram 1: data flow
- One frame per device, server or service where the code runs: phone, laptop, big screen, Node server, database, Arduino, external API. Put the browser or runtime in its title.
- Inside each frame, one box per part that plays a role in the main interaction: my own files (main.js, server.js, …), the libraries (GSAP, Three.js, Socket.IO, supabase-js, …), Web APIs (Web Serial, getUserMedia, localStorage, …) and database tables. In each box, the function that does the work, such as fetch(), socket.emit('tile') or gsap.to().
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

**Check your diagrams**<br>
Find what's missing or wrong, once the diagrams are in your README.

```text
Compare the architecture diagrams in my README with the code and the config in this repository.

Data flow
1. Which devices, servers, services, files, libraries or Web APIs play a role in the main interaction but are missing from the diagram?
2. What is in the diagram but not in the code, or named differently (files, functions, tables, events)?
3. Does each numbered step match what the code really does, in that order? Name the file and function for each step.
4. Is there a step back to the person, showing what they see?

Deployment
5. Does each part have a host, and does the diagram show how the code gets there (git push, build command, Arduino IDE, migrations)?
6. Do the build commands, start commands and environment variables match package.json and the config files?
7. Is any secret (API key, password, .env file) committed to the repository?

Don't redraw the diagrams. Only list the differences, with a reference to the file.
```

**Practise explaining it**<br>
Answer in your own words, without looking at the code.

```text
You are a reviewer (teacher, jury member or developer) of a student project. Read the architecture diagrams in my README and the code in this repository.

Ask me 6 questions about this architecture, one at a time. Wait for my answer before the next one.
After each answer, tell me briefly what was right, and what was unclear or wrong, with a reference to the code.

Ask at least one question about each of these:
- the data flow: what happens between two numbered steps, and which file or function does it
- a library choice: why this library, and what it does that you couldn't easily do yourself
- data: where it is stored, and what is lost on a reload or a restart
- failure: what happens when the connection, the server or an external service fails, and what the person sees while something loads
- deployment: what happens after a git push, and how the database or the board gets its code
- secrets: where the keys live, and why they are not in the repository
```
