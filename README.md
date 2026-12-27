# WebCare Pro Intelligence

This repository stores distribution data for WebCare Pro Security & Firewall. The [plugin source](https://github.com/WebCarePro/webcare-pro-security) is maintained separately.

## Public behavior catalog

The [27 December 2026 snapshot](catalog/20261227/manifest.json) is an **unsigned preview**. Do not use it for access control, allowlisting, quarantine or firewall decisions.

| Bundle | Records |
| --- | ---: |
| [Plugins](catalog/20261227/plugin.ndjson.gz) | 25,641 |
| [Themes](catalog/20261227/theme.ndjson.gz) | 2,253 |

Each gzip archive expands to newline-delimited JSON, ordered by slug. Each row identifies one public WordPress.org release by slug, version and SHA-256 of the original ZIP. The bundle establishes the component type. The observed array lists static references to actions, filters, blocks, widgets, settings, theme APIs or scheduled tasks. An absent tag does not establish absence of the behavior. No runtime event or security verdict is implied.

These records come from reviewed WordPress.org development archives with recognized GPL declarations. They exclude private submissions, incomplete analyses and evaluation reserves. A checksum identifies bytes. It does not establish trust. Component code stays with the original distributors.

Use complete bundles for offline comparisons. Match locally and avoid sending installed site inventories. For a new snapshot, preserve immutable dated bundles, check counts and digests, and review the schema and data provenance before promotion.
