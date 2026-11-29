# Elbow PT Timer

A mobile-friendly physical therapy timer app, used to time and track elbow exercise sessions.

## How it's built

- `index.html` — the app itself (timer logic, exercise list, UI)
- Installable as a PWA (`manifest.json` plus app icons)
- Progress/session data syncs to a Google Sheet via a Google Apps Script web app
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/exercises/`

## Making changes

Edit `index.html` and push to `main` for frontend changes. Changes to how data is saved require updating the Apps Script project (`Code.gs`, deployed separately from Google Sheets) and, after redeploying, updating the `SCRIPT_URL` constant in `index.html` to the new deployment URL.
