# Static website

Everything runs on the phone, after it loads the site.

## Data flow

![Data flow of Unsaid: everything runs on the phone](../images/static-flow.png)

1. Someone types a question they would never ask out loud.
2. On submit, the form hands the question to `main.js`.
3. `saveQuestion()` stores it with `localStorage.setItem()`, on this phone only. Nothing goes to a server.
4. `main.js` picks an answer from `content.json` and plays the GSAP reveal timeline.
5. GSAP animates the answer card onto the screen: "You're not the only one who wondered this."

## Deployment

![Deployment of Unsaid: your laptop, GitHub and Vercel](../images/static-deploy.png)

GitHub stores your code. Every push starts a build on Vercel, which serves the files in `dist/` to the phone.

[← All examples](../README.md#examples)
