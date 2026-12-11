# ☁️ SKYSTACK SHOWDOWN

**60 seconds. Grab the 9-orbs. Dodge the storms. Chain the combo.**

A fast, spectator-friendly booth mini game built for event floors and queues:
zero learning curve, one-minute rounds, a big readable HUD, and instant restart
so the next player can step up immediately.

### ▶️ [Play the live demo](https://bubu-agent.github.io/skystack-showdown/)

![SKYSTACK SHOWDOWN gameplay](preview-final-1249.png)

![SKYSTACK SHOWDOWN title screen](preview-v6-title.png)

## How to play

- **Fly:** hold / drag with mouse or touch, or use `↑` / `↓` (or `W` / `S`) on the keyboard.
- **Grab the 9-orbs** to score and build your combo. Gold orbs are worth extra.
- **Every 9-combo triggers SKY NINE!** — a burst of points and **+3 seconds** on the clock.
- **Dodge the storm clouds.** A hit breaks your combo, costs points, and burns 4 seconds.
- **Skim past a storm** for a **NEAR MISS +75** bonus — risky flying pays off.
- Keep a combo of 6+ going and a **shield** can charge up to save you from one storm hit.
- When time runs out, enter your initials and claim your spot on the **booth leaderboard**
  (stored locally in the browser), then hit restart and go again.

## Why it works at a booth

- **Queue-friendly:** a full round is 60 seconds, plus whatever time you earn back.
- **Readable from a distance:** huge score/combo HUD and clear combo pips that fill toward SKY NINE.
- **Anyone can play:** hold-and-drag controls, touch + mouse + keyboard, no install, no sign-up.
- **Runs anywhere:** a single HTML file that works in any modern browser, online or offline.

## Tech

- **Vanilla HTML5 Canvas + JavaScript** — one self-contained `index.html`, zero dependencies, no build step.
- Procedurally drawn sky-surfer, orbs, storms, parallax clouds and floating islands — no image assets.
- Synthesized sound effects via the **Web Audio API** (no audio files).
- Leaderboard persisted with `localStorage`.
- Developed with **JetBrains tools** (Junie guidelines in [`.junie/guidelines.md`](.junie/guidelines.md);
  workflow log in [`AI_SHOWCASE.md`](AI_SHOWCASE.md)).

## Run locally

```bash
git clone https://github.com/bubu-agent/skystack-showdown.git
cd skystack-showdown
# then simply open index.html in your browser, or serve it:
python3 -m http.server 8000
# → http://localhost:8000
```

## License

[MIT](LICENSE) © 2026 bubu-agent
