# Hardware

An Arduino, a laptop and a database.

## Data flow

![Data flow of Doomwheel: an Arduino, a laptop and a database](../images/hardware-flow.png)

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

## Deployment

![Deployment of Doomwheel: your laptop, GitHub, Vercel, the Arduino and Supabase](../images/hardware-deploy.png)

The web app goes from GitHub to Vercel on every push. The laptop in the hallway opens it full screen in Chrome. The `noticed` table and the `average()` function are migrations in `supabase/migrations/`, and a GitHub Action runs `supabase db push`. The Supabase keys are environment variables in Vercel. The Arduino sketch is uploaded from the Arduino IDE over USB.

[← All examples](../README.md#examples)
