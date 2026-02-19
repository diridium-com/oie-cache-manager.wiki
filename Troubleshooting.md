# Troubleshooting

## Cache Returns Null

**Symptom:** `$g('cache').lookup('cache-name', key)` returns `null` when you expect a value.

| Cause | Solution |
|-------|----------|
| Key does not exist in the database | Run the SQL query directly against the external database with the same key to verify the data exists |
| Cache name mismatch | Verify the name passed to `lookup()` matches the definition name exactly (case-sensitive) |
| Wrong key column or value column | Check the cache definition — the Key Column and Value Column must match the column names in the SQL result set |
| Cache is disabled | Open the cache definition and verify **Enabled** is checked |
| Query returns no rows | Use **Test Query** in the cache definition dialog with the same key to see what the query returns |

## Connection Failures

**Symptom:** Lookups throw exceptions, or **Test Connection** fails in the definition dialog.

| Cause | Solution |
|-------|----------|
| Database is down or unreachable | Verify the external database is running and accessible from the OIE server |
| Incorrect JDBC URL | Double-check the URL format. Use **Insert URL Template** for the correct pattern for your driver |
| Wrong credentials | Verify username and password in the cache definition |
| JDBC driver not available | Ensure the driver JAR is in the OIE custom-lib directory and the server has been restarted |
| Firewall or network issue | Confirm the OIE server can reach the database host and port |

## High Miss Rate

**Symptom:** The Cache Inspector shows a low hit rate or high miss count.

| Cause | Solution |
|-------|----------|
| Eviction too aggressive | Increase the **Eviction (min)** value so entries stay in cache longer |
| Max size too small | Increase **Max Size** if the working set of keys exceeds the current limit |
| Many unique keys, each looked up once | This is expected behavior — the cache is most effective when the same keys are looked up repeatedly |
| Server recently restarted | Cache starts empty after restart. The miss rate will improve as the cache warms up |

## High Memory Usage

**Symptom:** The Memory column in the settings panel shows unexpectedly large values.

| Cause | Solution |
|-------|----------|
| Large cached values | If values are large (e.g., JSON blobs), consider caching only the fields you need, or reduce **Max Size** |
| Too many entries | Lower the **Max Size** setting to cap memory usage |
| Multiple large caches | Distribute capacity across caches based on priority and access patterns |

The Memory column shows an estimate based on Guava's internal accounting. Actual JVM heap usage may differ slightly.

## Eviction vs. Refresh

Eviction and refresh serve different purposes:

- **Eviction** is automatic memory management. Guava removes entries that exceed `maximumSize` or have not been accessed within the `expireAfterAccess` duration. Eviction does not guarantee data freshness.

- **Refresh** is an explicit action (via the admin UI or REST API) that re-fetches from the database only the entries currently in cache. Use refresh when the underlying data has changed and you want the cache to reflect updates.

If you need the cache to reflect database changes, use refresh. Do not rely on eviction for correctness.

### Partial Refresh Failures

If some keys fail to reload during a refresh (e.g., the external database is intermittently unavailable), the OIE Event Log will show **"Refresh Completed (N failures)"** instead of "Refresh Completed". Failed keys are evicted from the cache and will be reloaded from the database on the next lookup. Check the server log for per-key error details.

## Connection Ballooning During Cold Cache

**Symptom:** The external database shows a spike in connection count when the cache is cold (e.g., after a server restart or cache refresh), especially on channels with many processing threads.

Each cache definition has its own HikariCP connection pool to the external database. When a cache is cold and multiple threads simultaneously request different uncached keys, the pool opens connections up to the configured maximum. Once the cache is warm, connections sit idle in the pool and lookups return from memory without touching the database.

Guava serializes concurrent loads for the **same** key, so 10 threads requesting the same key only open 1 connection.

**Max Connections setting:**

Each cache definition has a **Max Connections** setting (default 5) that sets the HikariCP pool size — the maximum number of concurrent database connections for that cache. If more threads attempt cache loads than the limit allows, excess threads will wait for a connection to be returned to the pool. Tune this based on what your external database can handle:

| Scenario | Recommended Max Connections |
|----------|-----------------------------|
| Lightweight external DB or shared instance | 2–3 |
| Dedicated external DB, moderate load | 5 (default) |
| High-throughput channels with many unique keys | 10–20 |

> **Note:** This limit is per cache definition. If you have 3 cache definitions each set to 5, the total concurrent connections across all caches could be up to 15.

## Plugin Not Appearing

**Symptom:** The Cache Manager tab does not appear in Settings after installation.

| Cause | Solution |
|-------|----------|
| Server not restarted | Restart the OIE server after installing the plugin |
| Plugin not installed | Verify the ZIP was installed via Settings > Extensions > Install Extension |
| Plugin not enabled | Check Settings > Extensions and ensure OIE Cache Manager is enabled |
| Installation error | Check server logs for plugin loading errors during startup |

---
[← REST API](REST-API) | [Security Considerations →](Security-Considerations)
