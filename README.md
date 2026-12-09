# AC Digital

Landing page for **AC Digital** — סטודיו לצמיחה דיגיטלית.

Single-file, self-contained static site (HTML + Tailwind via CDN).
All assets — including the logo and founder photo — are inlined as base64,
so no external files are needed.

## Deploy to Vercel

1. Push this repository to GitHub.
2. On [vercel.com](https://vercel.com) → **Add New** → **Project**.
3. Import the GitHub repository.
4. Framework preset: **Other** (Vercel auto-detects the static `index.html`).
5. Click **Deploy**.

No build step, no environment variables required.

## Local preview

Just open `index.html` in a browser, or run any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Homepage restore point

The homepage before the web services section is preserved in commit `22a2da6bb75c79e27990897fcc5a509903ca54c5`.

## Restore point before reels and social packages

The production homepage verified on 2026-12-09, before the reels and social package update, is preserved in commit `d54c150b486a04016dc4cadef7ec0ce13b066f05`.
This backup commit retains that exact `index.html`; revert to it to restore the prior homepage.
