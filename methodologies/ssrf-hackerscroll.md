---
id: ssrf-hackerscroll
type: methodology
domain: web
title: SSRF Mindmap
author: hackerscroll
source_image: https://github.com/imran-parray/Mind-Maps/blob/master/SSRF%20-%20Hackerscroll/ssrf.jpeg
source_image_sha256: external-reference
topics: [ssrf, imds-ssrf, open-redirect, request-smuggling]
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

# SSRF — hackerscroll

Hand-summarized derivative of hackerscroll's SSRF mindmap.

## Discovery — where SSRF lives

- URL params: `?url=`, `?image=`, `?file=`, `?webhook=`, `?callback=`, `?fetch=`.
- Body fields: `image_url`, `avatar_url`, `redirect`, `next`.
- Headers: `Referer`, `X-Forwarded-Host`, `X-Forwarded-Server`, `X-Original-URL`.
- File-upload endpoints that fetch by URL (vs. binary upload).
- Webhook configuration UIs.
- Markdown / HTML rendering pipelines that fetch images server-side.

## Confirmation — proving SSRF

- OOB callback (interactsh): mint a unique subdomain, point the param at it, watch for hit.
- Time-based: large file URL on a slow server → measurable latency delta.
- Status-code differential: `localhost:22` → connection-refused/timeout vs `localhost:80` → response.
- Banner capture: pointing to internal services that echo banners (Redis, Memcached).

## Exploitation paths

- **Cloud metadata** — `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>` → IAM creds (AWS).
  - GCP: `http://metadata.google.internal/` with `Metadata-Flavor: Google` header.
  - Azure: `http://169.254.169.254/metadata/instance?api-version=2021-02-01` with `Metadata: true`.
- **Internal services** — `localhost:6379` (Redis), `localhost:11211` (Memcached), `localhost:9200` (ES).
- **Protocol smuggling** — `gopher://` for raw TCP (Redis, SMTP), `dict://`, `ftp://`, `file://`.
- **DNS rebind** — first DNS resolves to public, second to loopback; bypass IP allowlists.
- **Internal admin panels** — `localhost:8080/admin`, `127.0.0.1:9090/`.

## Filter bypass

- IP encoding: decimal (`2130706433` = 127.0.0.1), octal (`0177.0.0.1`), hex (`0x7f.0.0.1`).
- IPv6: `[::1]`, `[::ffff:127.0.0.1]`.
- DNS to IP: `localtest.me`, `nip.io`, `xip.io` — point custom hostnames at internal IPs.
- URL parser confusion: `http://attacker.com#@victim.internal/`, `http://attacker.com\\@victim/`.
- Open redirect chain: target redirects to attacker domain that 302s to internal.

## Blind SSRF — when no response is reflected

- Use OOB canaries with timing-based confirmation.
- Use timing oracles to classify (per `wiki-seeds/pitfalls/PIT-WEB-use-timing-oracles-to-classify-blind-ssrf-quantitatively.md`).
- Pivot to RCE via Redis-write to cron/.bashrc (per `references/chain-table.md` Section 1, URL-target row).

## Reporting

- Always include the OOB callback hit as evidence.
- Demonstrate impact: cloud metadata response, internal admin panel screenshot, internal-IP banner.
- Per `pitfalls/PIT-WEB-dns-only-ssrf-is-on-never-submit-dont-chase-it-alone.md`: DNS-only SSRF needs additional impact vector before submission.

## Cross-references

- `references/chain-table.md` rows: URL-target (multiple variants).
- `references/slot-type-taxonomy.md` — URL-target slot.
- `wiki-seeds/pitfalls/PIT-WEB-use-timing-oracles-to-classify-blind-ssrf-quantitatively.md`.
