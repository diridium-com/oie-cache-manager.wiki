# Using Caches in Channels

## The Lookup API

Each enabled cache definition registers a `CacheLookup` object in the global map under its name. Call it from any JavaScript context in a channel:

```javascript
var value = $g('cache-name').lookup(key);
```

**Parameters:**
- `cache-name` — The name of the cache definition (as configured in the admin UI), used as the global map key
- `key` — The lookup key (String). This value is bound to the `?` placeholder in the cache's SQL query

**Returns:** The cached `String` value, or `null` if the key was not found in the database.

## How It Works

1. **Cache miss** (first lookup for a key): The plugin opens a JDBC connection to the cache's configured database, executes the parameterized SQL query with the key, stores the result in memory, closes the connection, and returns the value.

2. **Cache hit** (subsequent lookups): The value is returned directly from memory. No database call is made.

3. **Key not found**: If the SQL query returns no rows for the given key, `null` is returned. The `null` result is not cached — the next lookup for the same key will query the database again.

## Example

<img src="images/17.png" width="600" alt="Channel JavaScript editor with cache lookup call">

A cache named `facility-config` is configured with:

```sql
SELECT site_code, config_json FROM facilities WHERE site_code = ?
```

In a channel transformer:

```javascript
var siteCode = msg['MSH']['MSH.4']['MSH.4.1'].toString();
var configJson = $g('facility-config').lookup(siteCode);

if (configJson != null) {
    var config = JSON.parse(configJson);
    // Use config values...
}
```

## Error Handling

If the database is unreachable or the query fails, the `lookup` call throws an exception. Handle this in your channel code:

```javascript
try {
    var value = $g('facility-config').lookup(key);
} catch (e) {
    logger.error('Cache lookup failed: ' + e.message);
    // Handle the error — use a default, route to error channel, etc.
}
```

## Important Notes

- **Values are opaque strings.** The plugin does not interpret cache values. If the value is JSON, XML, or any other format, your channel code is responsible for parsing it.

- **Read-only.** There is no write API from channel code. The external database is the source of truth. To update cached data, update the external database and then [refresh the cache](Managing-Caches#refreshing-a-cache).

- **Disabled caches.** If a cache definition is disabled, lookups will not load new data. See [Managing Caches](Managing-Caches#enable--disable).

---
[← Cache Inspector](Cache-Inspector) | [Next: REST API →](REST-API)
