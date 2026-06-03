# 3DISC — Social Performance Report (AVA Launch · May 2026)

A single, self-contained `index.html` social performance dashboard for **3DISC USA**, covering the **AVA launch month** across **Instagram, LinkedIn, Facebook and X**. No build step, no dependencies — fonts load from Google Fonts, everything else is inline.

Prepared by **Figment Creative**.

---

## Run locally
Just open `index.html` in any browser. That's it.

---

## Deploy: new GitHub repo → Vercel

### 1. Create the GitHub repo
```bash
cd 3disc-report
git init
git add index.html README.md
git commit -m "3DISC social performance report — AVA launch May 2026"
# create an empty repo on github.com first (e.g. 3disc-social-report), then:
git branch -M main
git remote add origin https://github.com/<your-username>/3disc-social-report.git
git push -u origin main
```

### 2. Deploy on Vercel (no config needed)
- Go to **vercel.com → Add New… → Project**
- **Import** the `3disc-social-report` repo
- Framework preset: **Other** · Build command: *(leave empty)* · Output directory: *(leave empty / root)*
- Click **Deploy**

Vercel serves `index.html` at the root automatically — a static site needs no `vercel.json`. You'll get a `*.vercel.app` URL in ~20 seconds, and every `git push` to `main` redeploys.

> Prefer the CLI? `npm i -g vercel` then run `vercel` in this folder and accept the defaults.

---

## What's inside
- **4 channel tabs** — Instagram, LinkedIn, Facebook, X — each with topline KPIs, content/audience breakdowns, top content, and a "Story Behind the Numbers" insight.
- **LinkedIn** carries the full audience demographics and the real daily-impressions chart (the May 19 "Meet AVA" peak).
- **Closing executive summary** + prioritised recommendations.
- Light 3DISC skin (orange `#FF6B0B` / charcoal `#484C54`), Jost + Hanken Grotesk type, styled after the AVA launch deck.

## Editing data
All numbers are inline in `index.html` — search for the metric or the channel comment block (e.g. `<!-- ═══ LINKEDIN PANEL ═══ -->`) and edit in place.
