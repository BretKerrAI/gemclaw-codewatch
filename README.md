# Codewatch · The Third Agent · Dispatch 007

Standalone single-page editorial artifact for
**https://dispatch-007.gemclaw.click/**

Filed 22 April 2026 · Bret Kerr · ACRA Insight (Franklin, MA)

## What this is

A self-contained HTML file documenting "codewatch" — an agentic design
critic that watches Claude Code builds in real time, feeding Opus 4.7
reviews back through Channels into the writing session.

No build step. No framework. Fonts from Google CDN at runtime, everything
else inline. Seven sections: masthead, thesis, architecture diagram, the
full reference code, three wire-up commands, prose on closing the loop,
colophon.

Pattern matches Dispatches 004 / 005 / 006 — a parallel subdomain under
gemclaw.click, **unlisted** from the main site navigation but
**indexable** (robots.txt + sitemap.xml allow-list all major search + AI
retrieval crawlers).

## Layout

```
dispatch-007/
├── index.html       The artifact — single file
├── robots.txt       Open allow-list (Google, Bing, GPTBot, Claude, etc.)
├── sitemap.xml      Self-referential, one URL
├── llms.txt         Curated summary for AI retrieval agents
├── vercel.json      Static deploy config + security headers
└── README.md        This file
```

## Deploy · Vercel

From this directory:

```bash
vercel --prod --scope bret-kerrs-projects
```

Then alias to the subdomain:

```bash
vercel alias set <deployment-url> dispatch-007.gemclaw.click
```

New Vercel projects inherit SSO/Password protection by default — disable
via the REST API after the first deploy so the dispatch is public.

## DNS

Add a CNAME record at the `gemclaw.click` DNS zone:

```
dispatch-007    CNAME    cname.vercel-dns.com.    TTL 300
```

Vercel provisions + renews the TLS certificate automatically.

## Local preview

Any static file server works — e.g.:

```bash
python3 -m http.server 5007
# then open http://localhost:5007/
```

## Design system

Inherited from the GemClaw hero "Mother" variant (Mother-leaning, serif-
dominant). Void Black + Cream + Amber + Blue tokens. DM Serif Display
for display, Inter for body, JetBrains Mono for code/utility. 9% outer
margins. Hairline rules only — no gradients, no shadows, no rounded
cards. Amber is reserved for one strategic callout per section.

## Editing the artifact

Single file, all styles inline in `<style>`, all behavior inline in one
`<script>` at the end (syntax tint + copy buttons, <40 lines total).

To update the embedded Python reference, edit the raw source inside
`<pre id="main-code">`. The tint pass runs once on load and preserves
the original source via `dataset.source` for correct copy-button output.
