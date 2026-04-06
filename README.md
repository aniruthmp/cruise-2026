# cruise-2026

Static HTML tools for planning an **MSC World Europa** family cruise: **Apr 24–May 1, 2026** · Barcelona roundtrip · 7 nights.

## Pages

| File                               | Description                                             |
| ---------------------------------- | ------------------------------------------------------- |
| [`index.html`](index.html)         | Landing page — Family Cruise Planner (countdown, links) |
| [`guide.html`](guide.html)         | Full planner content (v1.2)                             |
| [`dashboard.html`](dashboard.html) | Family cruise dashboard                                 |
| [`checklist.html`](checklist.html) | Packing / prep checklist                                |
| [`cards.html`](cards.html)         | “Calm cards” cruise guide                               |

Older HTML snapshots may exist under `archive/`; that folder is git-ignored in this repo.

## Preview locally

No build step. Open any HTML file in a browser, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/index.html`.
