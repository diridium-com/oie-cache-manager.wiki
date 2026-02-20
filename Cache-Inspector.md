# Cache Inspector

The Cache Inspector provides a read-only, point-in-time view of a cache's statistics and entries.

## Opening the Inspector

Select a cache definition row in the settings panel and click **Show Cache** in the left task pane.

<img src="images/8.png" width="600" alt="Cache Inspector showing statistics and entries">

## Statistics

The top section displays eight statistics:

| Statistic | Description |
|-----------|-------------|
| Entries | Number of key-value pairs currently in the cache |
| Hit Rate | Percentage of lookups served from cache without a database call |
| Avg Load | Average time per database round-trip on a cache miss |
| Hits | Total lookups served from cache (no database call) |
| Misses | Total lookups that required a database call to load the value |
| Evictions | Entries removed due to max size or expiration |
| Total DB Time | Cumulative time spent waiting on database loads (cache misses only) |
| Est. Without Cache | Approximate total time that would have been spent on database calls if every lookup had been a cache miss. Calculated as *Avg Load × total lookups*. This is a rough estimate — actual database performance may vary under different load conditions |

Click the **?** button in the top-right corner to display these descriptions in a help dialog.

<img src="images/15.png" width="350" alt="Cache Statistics Help dialog">

## Entries Table

Below the statistics, a sortable table shows every entry currently in the cache:

| Column | Description |
|--------|-------------|
| Key | The cache key |
| Value | The cached value, truncated to 100 characters. Hover over the cell to see the full value in a tooltip |
| Loaded At | Timestamp when the entry was loaded from the database (`yyyy-MM-dd HH:mm:ss`) |
| Accesses | Number of times this specific entry has been looked up (hits and misses that returned this key) |

Click any column header to sort.

## Refreshing the Snapshot

Click **Refresh** at the bottom of the dialog to reload the statistics and entries from the server. The snapshot is point-in-time — it does not auto-update.

## Usage Hint

The bottom of the dialog shows the lookup call for this cache:

```
$g('cache-name').lookup(key)
```

This is a non-editable reference showing the exact syntax to use in channel code.

---
[← Managing Caches](Managing-Caches) | [Next: Using Caches in Channels →](Using-Caches-in-Channels)
