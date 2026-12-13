# Cricket Rush — 60 FPS T20 Stadium Game

A fast-paced, single-file 60 FPS HTML5 Canvas T20 cricket batting and chase game featuring live stadium atmospheres, timing-based shot mechanics, smart running between wickets, a Wagon Wheel shot map, and peer-to-peer friend duels.

**Play Live:** [https://cricket-game-3kh.pages.dev](https://cricket-game-3kh.pages.dev)

---

## Features & Highlights

- **6 Game Modes:**
  - **Death Over** (30 off 12 balls)
  - **Super Over** (16 off 6 balls)
  - **5 Overs** (65 off 30 balls) & **10 Overs** (135 off 60 balls)
  - **Practice Nets** (unlimited practice)
  - **Custom Chase** (configure 1–500 runs, 1–120 balls, and 1–10 wickets)
- **4 Difficulty Levels:** *Easy*, *Medium Easy*, *Hard*, and *Very Hard* — adjusting timing sweet spots, bowling pace/swing/spin, air drag, and outfielder speed & catching.
- **7 Delivery Types & Pitch Indicators:** Face Fast Seam, Outswinger, Inswinger, Yorker, Bouncer, Slower Ball, and Off-Spin with color-coded pitch bounce rings (red for pace/seam, purple for spin) and Free Hit bonuses.
- **Timing & Shot Control:** Visual Early / Perfect / Late timing gauge, **LOFT** vs **GROUNDED** shot toggle, crease footwork positioning, live field radar, and interactive single/two running between wickets.
- **Stadium & Team Customization:** Switch between **Floodlit Night** (with beams & fireworks), **Golden Dusk**, and **Classic Day** themes, plus 4 franchise kits (**Jaipur Jaguars**, **Mumbai Titans**, **Bengaluru Blaze**, **Chennai Kings**).
- **Analytics & Audio:** Interactive **Wagon Wheel** shot map, **Top Chasers** leaderboard, persistent **Career Stats** (`localStorage`), distraction-free **Theater Mode**, and synthesized Web Audio sound effects (bat crack, crowd roar, boundary fanfare, wicket rattle) with mute toggle.
- **Multiplayer & Friend Challenges:**
  - **Live Same-Time Duel (PeerJS):** Real-time WebRTC duel with a synced 3-2-1 countdown, identical Mulberry32-seeded deliveries, and a live rival score bar.
  - **Beat-My-Score Link:** Shareable URL with seeded match parameters (`seed`, `mode`, `diff`, `beat`) so friends face the exact same bowling sequence.

---

## Controls

| Action | Desktop Keyboard | Mobile / On-Screen Deck |
| --- | --- | --- |
| Move in Crease | `←` / `→` or `A` / `D` | `◀ Left` / `▶ Right` buttons or swipe canvas |
| Toggle Loft / Grounded | `Shift` or `W` | `🚀 LOFT` button |
| Swing Bat / Sprint Run | `Space` | `🏏 HIT` / `TAP : RUN` button or tap canvas |
| Pause / Resume | `P` or `Esc` | `❚❚` HUD button |

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts:** Tuned for 360px–430px portrait phones and compact landscape screens with `env(safe-area-inset-*)` padding for notched displays and touch-friendly (`touch-action: manipulation`) controls.
- **Toggleable Ergonomic Touch Deck:** Dedicated thumb controls for crease footwork, shot lofting, and hitting/running below the stadium canvas.
- **Virtual Keyboard Viewport Stability:** Uses `interactive-widget=overlays-content`, a width-locked `--stable-vh` (`100svh`) height controller, `16px` minimum input font sizing to prevent iOS Safari auto-zoom, and focus scroll-restoration so the page and modals never jump when opening or closing the keyboard (e.g., entering a player name or custom chase rules).

---

## Tech Stack

- **Core:** Static HTML5, Canvas 2D (60 FPS game loop), Vanilla JavaScript, Web Audio API
- **Styling:** Tailwind CSS (CDN), Google Fonts (`Inter`, `Teko`)
- **Multiplayer & Persistence:** PeerJS (`1.5.4`) for WebRTC duels, browser `localStorage` for career stats and preferences
- **Hosting:** Cloudflare Pages ([https://cricket-game-3kh.pages.dev](https://cricket-game-3kh.pages.dev))

---

## Run Locally

No build step or dependencies are required:

1. Clone or download the repository:
   ```bash
   git clone https://github.com/belikemustafa/Cricket-game.git
   cd Cricket-game
   ```
2. Open `index.html` directly in your browser, or serve it with a local static server:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.
