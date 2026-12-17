# StudySprint — Smart Study Planner

StudySprint is a fast, offline-ready web application designed to help students plan study sessions, track weekly hour targets, spot weak subjects early, and build daily study consistency — with zero login required. All data is stored locally and privately in the user's browser via `localStorage`.

## Features

- **F1 — Log Study Sessions:** Add sessions with date, subject, topic, minutes studied, and confidence rating (1–5), complete with input validation (`"Please enter a valid number."` for invalid/zero/blank minutes).
- **F2 — Persistent Saved History:** Entries appear newest-first and remain saved across page refreshes and browser restarts using `localStorage`.
- **F3 — Instant Edit & Delete:** Update any logged session or delete it (with an Undo toast) and watch all totals, charts, and alerts recalculate immediately.
- **F4 — Filter & Search:** Filter history by subject, topic/subject keyword search, and custom date ranges.
- **F5 — Weekly Goal & Interactive Dashboard:** Track hours studied in the rolling 7-day week (today + previous 6 days), view an Hours-per-Subject bar chart, identify your weakest subject (lowest average confidence), and monitor progress against your customizable weekly hour goal.
- **F6 — Smart Alerts:** Dynamic alerts that adapt automatically:
  1. A date-based alert highlighting subjects not studied recently (automatically clears once a session is logged).
  2. A weekly target progress alert showing remaining hours or goal completion.
- **Bonus — Focus Sprint Timer & Study Streak:** Built-in 15/25/45-minute Pomodoro timer with quick session logging and a consecutive-day streak counter.
- **Pip — Smart On-Device Study Assistant:** Scroll-reactive SVG mascot that zig-zags across sections and opens an interactive, 100% local AI study coach capable of planning your day, identifying revision priorities, explaining key topics, and executing commands (`add 45 min Maths - Algebra, confidence 2`, `set goal 12 hours`, `start 25 min timer`).

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, Firefox) — no build tools, Node.js, servers, or API keys required.

## Built With (AI Tools & Technologies Used)

- **Core Web Technologies:** Vanilla HTML5, CSS3 (CSS 3D transforms, Glassmorphism, `prefers-reduced-motion` support), and Vanilla JavaScript (ES6+, `localStorage`, `IntersectionObserver`, Web Audio API).
- **External Libraries:** None (zero external packages or API dependencies).
- **AI Tools Used:** Muse and Gemini (used to help generate, structure, and refine the HTML/CSS/JavaScript implementation, on-device assistant logic, and documentation).
