# FAQ

## When does this plugin make sense?

The common thread: the data is owned and maintained somewhere else, it's too large or too dynamic to hardcode, and your channels just need fast read access.

**Reference data in external platforms** — Facility configs, site settings, routing rules managed in an EHR or master data platform by another team. They edit it in their tools; your channels just need to look it up.

**Large standard nomenclature / mapping tables** — ICD, LOINC, SNOMED, zip codes. Tables with tens or hundreds of thousands of rows, but statistically only a small percentage of keys are ever looked up in practice. Lazy loading keeps memory proportional to actual use.

**Code translation tables** — HL7 table value mappings, local-to-standard code conversions, payer/insurance ID mappings maintained by an interface team in a shared database.

**Message routing and tenant configuration** — Facility routing tables, multi-site deployments where each site has different transformation rules stored in a shared config database.

**Enrichment lookups** — Zip-to-state/county/region, drug formulary, charge master lookups from a pharmacy or billing system's database.

**Provider/NPI lookups** — Resolving provider identifiers to names, specialties, or routing destinations from a provider directory.

**Compliance and filtering** — Reportable condition lists, suppression/exclusion lists maintained in an external system that change periodically.

> For small, static lookups that rarely change, manually building a map in channel code or using OIE's built-in features is perfectly fine. This plugin is for when the data lives elsewhere, is too large to hardcode, or changes independently of your channels.

## Why no manual put/insert API?

The plugin is a caching layer, not a data store. Manual inserts would create data that exists only in memory — lost on restart, invisible to other systems, no audit trail. The external database is the source of truth.

## Why external database instead of a built-in store?

Reference data already lives in an existing database maintained by another team. Duplicating it creates two sources of truth with no sync guarantee. Let the data owners manage it with their existing tools.

## Why read-only from channel code?

A write API would bypass governance, validation, and audit controls on the source database. The cache should always reflect the authoritative source.

## Why lazy loading instead of pre-loading?

Many tables are large but only a fraction of keys are used. Lazy loading keeps memory proportional to demand. Cold-start cost is spread across the first few messages rather than blocking server startup.

## Why per-cache connection pools?

Each cache may point at a different database with different capacity. Per-cache pools allow independent tuning and isolate failures. See [Connection Ballooning During Cold Cache](Troubleshooting#connection-ballooning-during-cold-cache) for tuning guidance.

## How fast is it?

Cache hits are served directly from memory — no network round-trip, no database query, no connection overhead.

The [Cache Inspector](Cache-Inspector) shows real performance numbers: hit rate, average DB load time per miss, and "Est. Without Cache" — the estimated total time if every lookup had gone to the database.

In practice, caches with high hit rates (90%+) reduce cumulative database wait time from minutes to seconds.

---
[← Troubleshooting](Troubleshooting) | [Security Considerations →](Security-Considerations)
