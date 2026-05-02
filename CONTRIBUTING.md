# Contributing to fenrir-commons

## TL;DR

1. Run `npx -y fenrir-harness@latest commons-push <entry>` against your local entry.
2. Review the staged copy diff — selectively un-redact false positives.
3. Fork this repo, copy the staged entry into the matching subtree.
4. Open a PR.

CI runs `anonymize.py validate` + schema check on every PR. PRs with high-severity matches are auto-blocked until the contributor amends.

## Required frontmatter

Every entry MUST include:

```yaml
---
id: <slug>
type: technique | payload | pitfall | methodology | oob-pattern
domain: web | api | network | cloud | pwn | crypto | rev | mobile | iot | hardware | ml | blockchain | osint | supply-chain | infra
provenance: community
last_seen: <ISO 8601>
last_validated: <ISO 8601>
stale: false
---
```

Per-type extra fields are documented in [SCHEMA.md](https://github.com/m4xx101/fenrir-harness/blob/main/fenrir-harness/source/wiki-seeds/SCHEMA.md) (fenrir-harness repo).

## Anonymization checklist

Before you PR, confirm none of the following appear in your entry:

- [ ] Vendor / program names (Tesla, PayPal, Google, ...)
- [ ] Internal hostnames (`*.internal`, `*.corp`, `*.intranet`, `*.lan`)
- [ ] RFC 1918 IPs (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- [ ] Loopback (127.0.0.0/8, `localhost` — context-dependent; cloud-metadata 169.254.169.254 IS allowed)
- [ ] Email addresses (`@vendor.com` etc.)
- [ ] AWS/GCP/Azure resource ARNs / instance IDs
- [ ] AWS access keys (`AKIA...`), GitHub tokens (`ghp_...`), Stripe keys (`sk_live_...`), JWTs (`eyJ...`)
- [ ] PEM blocks
- [ ] Credit-card-shaped numbers, US SSN-shaped numbers
- [ ] Frontmatter target / engagement / program / asset / host fields

Exceptions deliberately allowed:
- 169.254.169.254 (cloud metadata IP — public knowledge, educational reference)
- Public CVE identifiers
- Public RFC numbers
- Common public-domain example endpoints (`/api/v1/users`, `/admin/`)

## What makes a good entry

- **Reusable across engagements.** The entry should help any operator on a similar surface, not just retell your specific finding.
- **Concrete enough to act on.** Pseudo-code, payload templates, slot-type analysis are great. Vague "test for IDORs" is not.
- **Cross-referenced.** Link to relevant slot types in `references/slot-type-taxonomy.md`, related techniques, related pitfalls.

## Review process

PRs are merged when:
1. CI passes (anonymize-validate + schema check).
2. The entry is genuinely reusable (judgment call by maintainer).
3. The entry doesn't duplicate an existing one (or — if it does — meaningfully extends it).

Maintainer aims for ≤ 7-day turnaround on first review.

## Author attribution

Contributors who derive entries from public mindmaps / writeups MUST retain the original author's credit in the `author:` frontmatter field. The 5 seed methodologies in `methodologies/` show the convention.

## Code of conduct

The CONTRIBUTOR's local engagements are confidential. Don't ask them to share original artifacts. Don't speculate about what target an anonymized entry came from. This commons exists to compound knowledge without compromising operator confidentiality.
