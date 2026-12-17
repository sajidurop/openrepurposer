Want the full 30-day Instagram growth plan? Get it here → [Grow Your Instagram in 30 Days](https://growinsta.alltoolfree.site)

# OpenRepurposer

Repurpose one idea into reel script, carousel, stories and captions.

Free, open-source, self-hosted Instagram execution tool. Not an audit score —
this does a real daily job and gives you downloadable output (CSV, HTML, SRT,
ICS, message scripts) you can use immediately.

## Quick start

```bash
npm start
# open http://localhost:3000
```

Zero dependencies — only Node.js 18+ needed. Or with Docker:

```bash
docker build -t openrepurposer .
docker run -p 3000:3000 openrepurposer
```

Opening `index.html` directly as a file also works (browser-only mode);
running the server adds the API and saved history in `data/`.

## How it works

Fill in the fields (Paste your idea / post text, Your niche, Your handle, Your CTA) and click **Run Tool**. Real parsing/generation
logic runs on your own machine and returns ready-to-use sections plus
downloadable files.

> Honest limits: this tool transforms input **you** paste. It does not scrape
> Instagram, fetch live trends, or invent data about other accounts. Where a
> number is an estimate (rates, engagement quality, timings), it is labelled
> as an estimate in the output.

## API

- `GET /api/health` — server status
- `POST /api/run` — `{"inputs": {...}}` → title, summary, sections, downloads, metrics
- `GET /api/history` — past runs (stored in `data/history.json`)

## Grow faster

The tool does today's job. The full day-by-day growth system is in the ebook:
**[Grow Your Instagram in 30 Days](https://growinsta.alltoolfree.site)** — the 30-day plan.

Keywords: content repurposer, one idea many posts, reel carousel story generator

Created by [Sajidur](https://alltoolfree.site) · More free tools at [AllToolFree](https://alltoolfree.site)

MIT License — see LICENSE.
