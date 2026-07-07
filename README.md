# Clubbi Onboarding Prototype

A single-file, click-through HTML/CSS/JS prototype of the Clubbi signup and onboarding flow, covering all five organization types: League, Club, Team, Tournament Organization, and Vendor.

## What's inside

- `index.html` — the entire prototype (no build step, no dependencies). Open it directly in any browser to try it locally.

## Flow coverage

- Shared: organization type selection → create account → account ready
- League: 6-step workspace setup
- Club: 4-step workspace setup
- Team: 5-step workspace setup
- Tournament Organization: 5-step workspace setup
- Vendor: 3-step workspace setup

All screens are fully click-through (no field validation) so reviewers can move through every step freely.

## Publishing it for feedback

Pick whichever is easiest for you:

### Option 1 — Netlify Drop (fastest, no account needed)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder (or just `index.html`) onto the page
3. You'll get an instant public URL like `random-name.netlify.app`

### Option 2 — Surge.sh (free, gives a stable subdomain)
```
npm install -g surge
cd clubbi-prototype
surge
```
First run asks for an email/password (free account), then gives you a URL like `your-name.surge.sh`.

### Option 3 — GitHub Pages
1. Push this folder to a GitHub repo
2. In the repo Settings → Pages, enable Pages from the main branch
3. Your prototype will be live at `username.github.io/repo-name`

## Collecting feedback

Once it's live, consider adding a feedback link (a Google Form, Typeform, or even a `mailto:` link) — happy to wire one into the HTML if you share the link you want to use.
