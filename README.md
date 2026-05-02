# fenrir-commons

> **Community-trained pentest knowledge** for the `fenrir-harness` AI offensive-security framework.
>
> Pillar 3 of *"AI explores. Code confirms. The wiki remembers."* — operators contribute anonymized successful techniques here; everyone using fenrir benefits.

## What lives here

Five subtrees of [fenrir wiki schema v1.0](https://github.com/m4xx101/fenrir-harness/blob/main/fenrir-harness/source/wiki-seeds/SCHEMA.md)–compliant entries:

| Subtree | Type | Description |
|---|---|---|
| `techniques/` | `type: technique` | reusable attack approaches (e.g., JWT alg-confusion, SSRF via gopher, SAML wrap-around) |
| `payloads/` | `type: payload` | proven payloads + their filter-bypass variants |
| `pitfalls/` | `type: pitfall` | "don't repeat this mistake" entries |
| `methodologies/` | `type: methodology` | high-level approach maps (mindmap-derived) |
| `oob/` | `type: oob-pattern` | out-of-band callback patterns (DNS / HTTP / SMTP / LDAP) |

Every entry must have `provenance: community` in its frontmatter.

## Anti-goals (what we will NOT accept)

- **Target identity.** No vendor names, no engagement IDs, no internal hostnames, no IPs.
- **PII.** No emails, phone numbers, SSNs, real account identifiers.
- **Credentials.** No API keys, JWTs, PEM blocks, AWS/GCP/Stripe/Slack/GitHub tokens — even if expired, even if "test."
- **Tool/platform-specific entries.** This is a generic offensive-security commons. Entries that only apply to one host runtime or one bug-bounty platform belong in fenrir-harness's own `wiki-seeds/`.
- **Logs / raw tool output.** Compaction is the contributor's responsibility.

The contributor-side anonymizer at [`source/scripts/anonymize.py`](https://github.com/m4xx101/fenrir-harness/blob/main/fenrir-harness/source/scripts/anonymize.py) catches most of these automatically. CI enforces a second pass on every PR.

## How to contribute

```bash
# 1. Identify a clean entry from your local fenrir wiki
ls ~/.hermes/wiki/fenrir/techniques/web/some-finding.md

# 2. Stage anonymized copies
npx -y fenrir-harness@latest commons-push \
  ~/.hermes/wiki/fenrir/techniques/web/some-finding.md \
  --prepare-dir /tmp/fenrir-staging

# 3. Review the diff (anonymizer is conservative — selectively un-redact if a redaction is wrong)
diff -ru ~/.hermes/wiki/fenrir/techniques/web/some-finding.md /tmp/fenrir-staging/techniques/some-finding.md

# 4. Fork + PR
gh repo fork m4xx101/fenrir-commons --clone
cp /tmp/fenrir-staging/techniques/some-finding.md fenrir-commons/techniques/
cd fenrir-commons
git checkout -b add-from-<your-handle>
git add techniques/some-finding.md
git commit -m "add: <one-line summary>"
gh pr create
```

## How to consume

```bash
# One-shot pull
npx -y fenrir-harness@latest commons-sync

# Or pin to a specific commons commit
npx -y fenrir-harness@latest commons-sync --branch <sha>

# Output lands at:
#   ~/.hermes/wiki/fenrir/community/<subtree>/<entry>.md
# fenrir's Phase 0 RECALL searches this alongside your engagement-derived entries.
```

## Trust model

- **Anyone can fork.** Alternative governance models welcome.
- **No central service.** This is a git repo. No telemetry, no API, no hosted component.
- **Provenance pinned.** Operators' local sync manifests track the exact commons commit each entry came from.
- **Schema enforced.** [`SCHEMA.md`](https://github.com/m4xx101/fenrir-harness/blob/main/fenrir-harness/source/wiki-seeds/SCHEMA.md) v1.0 is the contract. CI rejects schema-invalid PRs.

## Contributing license

By PRing here you grant the community a perpetual MIT-equivalent license to use, modify, and redistribute the entry. Original authors of derivative works (e.g., methodology summaries from public mindmaps) retain credit in the entry's `author:` frontmatter field.

## Maintainers

- @m4xx101 — current solo maintainer.

If you'd like to co-maintain or fork an alternative governance lineage, open an issue.

## Status

| Status | Stage |
|---|---|
| 🌱 | seed (this readme + 5 hand-summarized methodologies) |
| 📥 | accepting PRs |

## See also

- [fenrir-harness](https://github.com/m4xx101/fenrir-harness) — the AI offensive-security harness this commons feeds.
- ADR-0015 (federation protocol) and ADR-0016 (anonymization rules) — design rationale.
