---
id: js-recon-imran-parray
type: methodology
domain: web
title: Javascript Recon Methodology (Imran Parray)
author: Imran Parray
source_image: https://github.com/imran-parray/Mind-Maps/blob/master/Js%20Recon%20-%20Imran%20Parray/Javascript-file-methodology.png
source_image_sha256: external-reference
topics: [recon, osint-github-leaks, dom-xss, mass-assignment, idor]
stacks: []
outcome: theory
fetched_at: 2026-05-02
content_sha256: hand-summarized
classifier_confidence: 0.95
ingested_by: community-seed-v1.7
stage: finalized
last_seen: 2026-05-02
last_validated: 2026-05-02
stale: false
provenance: community
---

# JavaScript Recon Methodology — Imran Parray

Hand-summarized derivative of Imran Parray's JS Recon mindmap.

## Phase 1 — Discover JS files

- `getJS --url <target> --complete --resolve` — inline + script-src extraction.
- `katana -jc` — deep JS crawl including dynamic loads.
- `gau --providers wayback,otx` filtered by `\.js$` — historical JS files.

## Phase 2 — Extract value from JS

- **Endpoints:** regex hunt — `/api/[^"']+`, `'/v\d+/[^"']+'`, `fetch\(['"]([^'"]+)`.
- **Secrets:** `trufflehog filesystem` + `gitleaks dir` against the JS dir.
- **Hardcoded keys:** Stripe `sk_live_*`, Algolia, AWS, Mapbox tokens.
- **Comments:** TODOs, deprecated endpoints, debug switches.

## Phase 3 — Recover source-maps

- Look for `//# sourceMappingURL=...` at the bottom of `.min.js` files.
- Fetch the `.map`; reconstruct unminified source via `unmap` or `webcrack`.
- Often reveals: API base URLs, debug endpoints, environment config.

## Phase 4 — Reverse the routes

- Frontend frameworks (React Router, Vue Router, Angular) — list routes from JS.
- Match routes to backend endpoints (often `/api/<route-name>`).
- Identify admin routes that frontend has but doesn't link to.

## Phase 5 — DOM-XSS hunting

- Sources: `location.hash`, `location.search`, `document.referrer`, `postMessage`.
- Sinks: `innerHTML`, `eval`, `setTimeout(string)`, jQuery `$()`, `document.write`.
- Static scan via `semgrep --config p/dom-xss` on the recovered JS.
- Confirm reflectively per references/slot-type-taxonomy.md → `JS-string` / `HTML-text` slot.

## Phase 6 — Mass-assignment / IDOR signals from JS

- Look for fetch calls with structured payloads → mass-assignment candidates.
- Look for ID-shaped params in URLs / payloads → IDOR sweep targets.

## Cross-references

- `wiki-seeds/methodologies/recon-imran-parray.md` — broader recon parent.
- `references/slot-type-taxonomy.md` — slot determination after JS-extracted endpoint is hit.
- `wiki-seeds/pitfalls/PIT-WEB-source-maps-arent-auto-submit-prove-contents-cause-harm.md`.
