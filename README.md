# Architecture Diagram

Someone who has never seen your project should understand how it is built in 30 seconds: which devices and servers are involved, what runs on each of them, and how the data moves between them when someone uses it.

An architecture diagram shows exactly that. It's also the first thing you show whenever you explain your code: in a presentation, at a jury or in a code review.

![Architecture of Leafcheck: a phone, a serverless function and an AI API](images/api-flow.png)

## How

Add an architecture diagram to the README of your repo. Keep it to one screen. It answers four questions.

**1. Where does it run?**
Every device, server and service involved: a phone, a laptop, a big screen, a Node server, a database, an Arduino, an external API.

**2. What is it built with?**
The main libraries and Web APIs for each part, and the functions that do the work: Vite, GSAP, Three.js, Web Serial, `fetch()`, …

**3. Where is it deployed?**
The host of every part, and how your code gets there from GitHub. Some parts aren't hosted: they run locally or are uploaded to a board.

**4. How does the data flow?**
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

AI may help you draw it, as long as the diagram matches your code and you can explain it. If your course asks you to document AI use, note these prompts. Use them in a tool that can read your repo (Claude Code, Copilot, Cursor).

**Draft from code.** Get a first diagram from your repo. Fill in your main interaction first.

```text
Read this repository and draw its architecture as a Mermaid flowchart (flowchart LR) for my README.

My main interaction: [what someone does, and what they get back, in one sentence]

The diagram answers four questions:
1. Where does it run? One box per device, server or service: phone, laptop, big screen, Node server, database, Arduino, external API.
2. What is it built with? Inside each box, the main libraries and Web APIs it uses. Only what is in package.json or the code.
3. Where is it deployed? The host of each part, or how it gets there (local, Arduino IDE, …).
4. How does the data flow? Numbered arrows 1, 2, 3 for the main interaction, with one or two words each.

Keep it small: at most 6 boxes. Under the diagram, explain each number in one sentence.
If something isn't clear from the code, such as the host, ask me instead of guessing.
```

**Check your diagram.** Find what's missing or wrong, once the diagram is in your README.

```text
Compare the architecture diagram in my README with the code in this repository.

1. Which devices, servers, services, libraries or hosts are in the code but missing from the diagram?
2. What is in the diagram but not in the code?
3. Does each numbered step match what the code really does? Name the file and function for each step.

Don't redraw the diagram. Only list the differences.
```

**Practise explaining it.** Answer in your own words, without looking at the code.

```text
You are a reviewer (teacher, jury member or developer) of a student project. Read the architecture diagram in my README and the code in this repository.

Ask me 5 questions about this architecture, one at a time. Wait for my answer before the next one.
After each answer, tell me briefly what was right, and what was unclear or wrong, with a reference to the code.

Ask about things like: why this library or host, where data is stored, what happens when the connection, server or external service fails, and what the person sees while something loads.
```
