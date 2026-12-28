# Habit Tracker

A daily "+1" habit tracker in one HTML file. No build step, no server, no dependencies.

- **Week** tab: tick each pillar per day (full, half, or planned rest) and see a weekly score.
- **Year** tab: a calendar heatmap with monthly and yearly percentages.
- **Command** tab: a terminal-style dashboard with a draggable 3D ring, candle/line weekly chart, and Day / Week / Month / Year productivity.
- **Clean Streak** tab: streak timers for habits you are quitting, with slip/urge logging, danger-hours chart and a panic screen with breathing exercises.
- Light and dark mode. Works offline after the first load (fonts fall back to system fonts).

## Quick start

Open `index.html` in a browser. That's it.

Your data is saved in that browser's `localStorage`. It stays on your device.

## Make it yours

Open `index.html` in a text editor and find the `CONFIG` block near the top of the `<script>`:

| Field | What it does |
|---|---|
| `title`, `tagline` | Header text |
| `start` | First day of Week 1 (`'YYYY-MM-DD'`, a Sunday). Leave `''` to start from the Sunday of the week you first open it |
| `academicsFromWeek` | Week number the Academics pillar starts being scored |
| `currency` | Symbol used for "money saved" in Clean Streak |
| `pillars` | Your daily pillars: `k` (id), `name`, `per` (target per week, e.g. 7 days or 4 sessions), `unit` (`'days'` or `'sessions'`), `rule`, `cue`. Keep the five `k` ids |
| `ladder` | Optional exercise ladder (set `enabled:false` to hide it) |
| `dates` | Countdown dates shown on the timeline |
| `motto`, `quote` | Footer text |

Scoring: each pillar is days done divided by its target for the week. Half ticks count 50%. A planned rest lowers that week's target (max 2 per pillar per week). The overall score is the average of the scored pillars.

## Host it free on GitHub Pages

1. Create a new GitHub repository and upload `index.html`, `README.md` and `LICENSE`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute your tracker is live at `https://<your-username>.github.io/<repo-name>/`.

Each person who opens the link gets their **own** private tracker, because data lives in their browser, not in the repo.

## Back up and move your data

Use **Export** in the footer to download a JSON file with your ticks, cues and streaks. Use **Import** on another browser or device to load it. Browser storage can be cleared, so export now and then.

## Notes

- Data is per browser. Clearing site data or switching browsers starts fresh unless you import a backup.
- Fonts load from Google Fonts when online; offline it uses system fonts.
- Keep a fork per person if you want different pillars.

## Licence

MIT. See `LICENSE`.
