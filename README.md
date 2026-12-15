# Architecture Diagram

Someone who has never seen your project should understand how it is built in 30 seconds.

 Which devices and servers are involved, what runs on each of them, and how the data moves between them when someone uses it. An architecture diagram shows exactly that. It's also the first thing you show whenever you explain your code: in a presentation, at a jury or in a code review.

## How?

Add an architecture diagram to the README of your repo.

Use any tool you like: pen and paper, Figma, Excalidraw, Mermaid, … There are no fixed rules for boxes or arrows, as long as the diagram answers the four questions. Check the examples below.

Keep it to one screen. It answers four questions:

**1. Where does it run?**\
Every device, server and service involved: a phone, a laptop, a big screen, a Node server, a database, an Arduino, an external API.

**2. What is it built with?**\
The main libraries and Web APIs for each part, and the functions that do the work: Vite, GSAP, Three.js, Web Serial, `fetch()`, …

**3. Where is it deployed?**\
The host of every part, and how your code gets there from GitHub. Some parts aren't hosted: they run locally or are uploaded to a board.

**4. How does the data flow?**\
The numbered steps of your main interaction: what someone does, and what they get back, from the moment they act until they see the result. Show which parts pass it on to each other: your own files, the libraries and the services.

Too much for one diagram? Split it in two, like the example below: one for the data flow (questions 1, 2 and 4) and one for deployment (question 3).

## Example

The examples all use the same sketch style and the same colours: blue for your own files, orange for libraries and Web APIs, purple for data and external services, green for hardware, yellow for your laptop and grey for GitHub and the hosts. Numbered arrows are the data flow, dashed arrows are deployment.

A web app, a serverless function and an external API.

#### Data flow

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

#### Deployment

![Deployment of Leafcheck: your laptop, GitHub and Vercel](images/api-deploy.png)

Every push to GitHub starts a build on Vercel. Vercel serves the built files in `dist/` and runs `api/diagnose.js` as a serverless function. The API key is never pushed: on your laptop it is in `.env.local`, which is in `.gitignore`, and on Vercel it is an environment variable. The Claude API isn't deployed by you: you only call it.

### More examples

Each one shows a different setup:

- [Static website](examples/static-website.md): everything runs on the phone, after it loads the site.
- [Real-time](examples/real-time.md): many phones and one big screen, through a server.
- [Hardware](examples/hardware.md): an Arduino, a laptop and a database.

## Prompts

AI may help you draw it, as long as the diagrams match your code and you can explain them. If your course asks you to document AI use, note these prompts. Use them in a tool that can read your repo (Claude Code, Copilot, Cursor).

- [Draft from code](prompts/draft-from-code.md): get a first version of both diagrams from your repo.
- [Check your diagrams](prompts/check-your-diagrams.md): find what's missing or wrong, once the diagrams are in your README.
- [Practise explaining it](prompts/practise-explaining.md): answer questions about your architecture, in your own words.
