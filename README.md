# Classroom Prototype

Clickable prototype for the AI-graded open-response classroom activity.

**Live demo:** _Once GitHub Pages is enabled, this will be at_ `https://<your-username>.github.io/<repo-name>/`

## What's here

- `index.html` — single self-contained HTML file with everything inlined (CSS, JSX, icons, cheer-all animation). Open it directly in a browser, no build step required.

## Flow

1. **Grading** — 3-second loading screen with a floating magnifier sweeping over skeleton response cards.
2. **Result page** — question on the left, color-grouped answer cards (correct, incorrect, others) on the right. Click any card to expand its AI summary; only one is open at a time.
3. **Cheer all** — on the correct card, runs the classroom-ranking podium animation. Press SKIP to return.
4. **View examples** — paginated 2×2 grid of student explanations. Cheer fires a mini confetti burst.

## Stack

React 18 + Babel Standalone via CDN. No build tools, no package.json — just open `index.html`.
