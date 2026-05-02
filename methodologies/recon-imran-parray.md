---
id: recon-imran-parray
type: methodology
domain: web
title: My Recon (Imran Parray)
author: Imran Parray
source_image: https://github.com/imran-parray/Mind-Maps/blob/master/Recon%20-%20Imran%20parray/My-recon.png
source_image_sha256: external-reference
topics: [recon, subdomain-takeover, osint-github-leaks, osint-wayback]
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

# My Recon — Imran Parray

Hand-summarized derivative of Imran Parray's My Recon mindmap.

## Stage 1 — Passive

- Subdomain enum: `subfinder -all`, `amass enum -passive`, `assetfinder`.
- Cert transparency: `crt.sh`, `Censys`.
- Public repos: GitHub Code Search for `org:<target>`, `gitleaks` against discovered public repos.
- Wayback / CommonCrawl: `gau`, `waybackurls`.
- Cloud asset OSINT: `cloud_enum` for AWS/GCP/Azure buckets named after the org.

## Stage 2 — Active resolution

- DNS: `dnsx -resp -a -cname -silent`.
- Liveness: `httpx -status-code -title -tech-detect -json`.
- Port scan: `naabu -top-100 -silent` (or `masscan` for CIDR with `--rate 1000`).

## Stage 3 — Attack-surface mapping

- Crawl: `katana -jc -d 5` for JS endpoint extraction; `hakrawler` for link discovery.
- Parameter discovery: `arjun` against discovered endpoints.
- Tech-stack profiling: `httpx -tech-detect` + per-stack-specific probes.

## Stage 4 — Subdomain takeover hunting

- CNAME inspection: `dnsx -cname -silent` on every subdomain.
- Match against known fingerprints (EdgeOne CDN, AWS S3, Heroku, GitHub Pages, etc.).
- Validation: attempt to claim the dangling resource (gated; only on operator confirmation).

## Stage 5 — Output organization

- One file per recon stage in `<engagement>/recon/`.
- Live hosts → `live.txt`; subdomains → `subdomains.txt`; ports → `ports.txt`; tech → `tech.json`.
- Pre-input for Phase 3 specialist routing.

## Cross-references

- `wiki-seeds/methodologies/js-recon-imran-parray.md` — JS-specific subset.
- `references/chain-table.md` — Section "Discovery & enumeration slots" for what each recon finding can chain into.
