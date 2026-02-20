# Managing Caches

## Settings Panel Overview

The Cache Manager settings panel displays all cache definitions in a table with the following columns:

| Column | Description |
|--------|-------------|
| Name | Cache definition name |
| Enabled | Whether the cache is active |
| Max Size | Maximum number of entries (Guava `maximumSize`) |
| Eviction (min) | Minutes of inactivity before an entry expires (Guava `expireAfterAccess`) |
| Size | Current number of entries in the cache |
| Hit Rate | Percentage of lookups served from cache (e.g., "95.0%") |
| Evictions | Number of entries removed due to max size or expiration |
| Memory | Estimated memory usage (B / KB / MB / GB) |
| Lookups | Total lookup count (hits + misses) since server start |

<img src="images/7.png" width="600" alt="Cache Manager settings panel with definitions table">

## Reloading

Click the refresh icon button (↻) at the right end of the button bar to reload cache definitions and statistics from the server. This updates the table with the latest Size, Hit Rate, and Eviction counts without navigating away.

## Filtering

Type in the filter field above the table to filter definitions by name. The filter uses case-insensitive matching and updates in real time.

## Creating a Cache Definition

Click **New** in the left task pane to open the cache definition dialog.

<img src="images/3.png" width="500" alt="New Cache Definition dialog">

### Field Reference

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| Name | Yes | — | Unique name used to reference this cache from channel code |
| Enabled | No | Checked | Uncheck to disable the cache without deleting it |
| Driver | Yes | — | Select a JDBC driver from the dropdown. Choose **Custom** to enter a driver class manually |
| Driver Class | Yes | — | Fully qualified JDBC driver class name (auto-filled when selecting a built-in driver) |
| URL | Yes | — | JDBC connection URL. Click **Insert URL Template** for a driver-specific template |
| Username | No | — | Database username |
| Password | No | — | Database password |
| SQL | Yes | — | Parameterized SQL query. Use `?` as the placeholder for the lookup key |
| Key Column | No | — | Column name in the result set to use as the cache key |
| Value Column | No | — | Column name in the result set to use as the cache value |
| Max Size | No | 10,000 | Maximum number of entries before Guava evicts the least-recently-used |
| Eviction (min) | No | 60 | Minutes since last access before an entry is eligible for eviction |
| Max Connections | No | 5 | Maximum concurrent JDBC connections to the external database for this cache. Limits connection storms during cold-cache scenarios. See [Troubleshooting > Connection Ballooning](Troubleshooting#connection-ballooning-during-cold-cache) |

### Test Connection

Click **Test Connection** to verify the database is reachable with the current dialog values. This does not require saving first.

<img src="images/4.png" width="350" alt="Connection test successful">

### Test Query

Click **Test Query** to run the SQL query with a sample key you provide. The result opens a dialog showing the key and value that would be cached, with the value in a scrollable, word-wrapping text area. This does not require saving first.

<img src="images/5.png" width="500" alt="Query test result showing key and value">

## Editing a Cache Definition

Select a row in the table and click **Edit**, or double-click the row. The same dialog opens with the current values pre-filled.

Changes take effect immediately after saving. If the cache already has entries in memory, they remain until evicted or until you refresh the cache.

## Duplicating a Cache Definition

Select a row and click **Duplicate**. A new definition is created with the name "Copy of [original name]" and all other fields copied. The new definition opens in the edit dialog so you can adjust it before saving.

## Deleting a Cache Definition

Select a row and click **Delete**. A confirmation dialog appears. Deleting a definition removes it from the database and invalidates the associated in-memory cache immediately.

## Enable / Disable

Each cache definition has an **Enabled** checkbox. Disabling a cache:

- Prevents new lookups from loading data
- Preserves the definition for later re-enabling
- Does not delete any stored configuration

This is useful for temporarily disabling a cache during database maintenance without losing the definition.

## Refreshing a Cache

Select a row and click **Refresh Cache**. After confirmation, the plugin queues a background operation that walks through every entry currently in the in-memory cache, invalidates each key individually, and re-fetches it from the external database before moving to the next. It does not load new keys that have never been looked up.

The refresh runs on a background thread — the request returns immediately and the cache continues serving lookups normally while the refresh is in progress. A confirmation dialog tells you the refresh has been queued. Check the OIE Events page for a **"Refresh Completed"** (or **"Refresh Completed (N failures)"**) event to confirm it finished.

Use refresh when the underlying data has changed and you want the cache to reflect the updates without restarting the server.

---
[← Getting Started](Getting-Started) | [Next: Cache Inspector →](Cache-Inspector)
