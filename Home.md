# OIE Cache Manager

A plugin for [Open Integration Engine](https://github.com/kaur0001/OIE) that provides fast in-memory lookups against external databases using Google Guava `LoadingCache`.

The plugin does not own the data — external databases are the source of truth. The cache makes lookups fast.

> Running OIE 4.5.2? Use [v1.0.2](https://github.com/diridium-com/oie-cache-manager/releases/tag/v1.0.2). This release (v1.1.0+) targets OIE 4.6.0.

<img src="images/big.png" width="600" alt="OIE Administrator with Cache Inspector">

## How It Works

1. An administrator defines a cache: name, JDBC connection, parameterized SQL query, key/value columns
2. Channel code calls `$g('cache-name').lookup(key)`
3. On the first call for a given key, the plugin runs the SQL query against the external database and stores the result in memory
4. Subsequent calls for the same key return instantly from the cache — no database round-trip
5. Entries are evicted automatically based on max size and inactivity timeout
6. Administrators can explicitly refresh the cache to pick up data changes without restarting the server

## Features

- **Lazy per-key loading** — only fetches what's actually looked up
- **HikariCP connection pooling** — configurable pool size per cache to prevent connection storms
- **Admin UI** — create, edit, duplicate, delete, enable/disable cache definitions from the Settings tab
- **Cache Inspector** — view live statistics and browse cached entries
- **REST API** — full programmatic access for automation
- **Password encryption** — JDBC credentials encrypted at rest in the OIE database
- **Event logging** — mutating operations logged to the OIE Event Log for audit

## Getting Started

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [Managing Caches](Managing-Caches)
- [Cache Inspector](Cache-Inspector)
- [Using Caches in Channels](Using-Caches-in-Channels)
- [REST API](REST-API)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Security Considerations](Security-Considerations)
