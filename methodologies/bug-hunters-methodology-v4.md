---
id: bug-hunters-methodology-v4
type: methodology
domain: web
title: Bug Hunters Methodology v4
author: Jhaddix
source_image: https://github.com/imran-parray/Mind-Maps/blob/master/Bug%20Hunters%20Methodology%20v4/MindMap.png
source_image_sha256: external-reference
topics: [recon, idor, xss, ssrf, oauth-misconfig, jwt-confusion, mass-assignment, request-smuggling, cors-misconfig]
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

# Bug Hunters Methodology v4

Hand-summarized derivative of Jhaddix's BHM v4 mindmap. Original mindmap retains full attribution.

## Phase 1 — Recon & enumeration

- Wildcard scope expansion via `subfinder` + `amass` + `gau`.
- DNS resolution: `dnsx -resp -silent`. Filter live hosts via `httpx -tech-detect`.
- ASN/CIDR enumeration for broad scopes.
- JS file extraction via `getJS` and `katana -jc` for endpoint discovery.

## Phase 2 — Surface mapping

- Tech fingerprinting (Wappalyzer-style via `httpx -tech-detect`).
- Common entry points: `/api`, `/admin`, `/v1`, `/v2`, `/graphql`, `/rest`.
- Known platform-as-a-service signatures (Auth0, Stripe, Algolia) → check for misconfig.
- Stale assets: `gau` + `waybackurls` for retired endpoints still live.

## Phase 3 — Per-class hunting

- **IDOR / BAC:** sibling-rule (test every adjacent endpoint, method, field, alias). Cross-account from day one.
- **OAuth:** redirect_uri tampering, scope upgrade, code interception, subdomain-takeover chain.
- **SSRF:** cloud metadata IMDS, internal services on `localhost`, gopher to redis, DNS rebind.
- **XSS:** reflected via marker probe → slot-type identification → context-appropriate payload (per references/slot-type-taxonomy.md).
- **JWT:** alg=none, RS→HS confusion, kid injection. Combine with auth-ordering.
- **Mass-assignment:** profile-update body extra fields → role escalation.
- **GraphQL:** introspection query → discover hidden mutations → BFLA.

## Phase 4 — Chains

- Reference `references/chain-table.md` for capability → next-bug lookup.
- Always run `/chain` (when v1.4 chain-builder ships) before submitting a primary report — terminal impacts (ATO / RCE / cloud takeover) pay 5× the standalone finding.

## Phase 5 — Reporting

- 7-Question Gate validation before report writing (per pitfall PIT-WEB-run-validate-7-question-gate-before-writing-any-report).
- Demonstrate impact with real data, not theoretical phrasing.
- CVSS version per platform (HackerOne 3.1, Bugcrowd/Intigriti/Immunefi 4.0).

## Cross-references

- `references/chain-table.md` — capability composition table.
- `wiki-seeds/methodologies/recon-imran-parray.md` — recon-specific subset.
- `wiki-seeds/pitfalls/PIT-WEB-*.md` — domain-specific don'ts.
