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

A cache named `zip2` is configured with:

```sql
SELECT zip, state FROM zip_code_database WHERE zip = ?::integer
```

In a channel transformer:

```javascript
var zip = msg['PID']['PID.11']['PID.11.5'].toString();
var state = $g('zip2').lookup(zip);

if (state != null) {
    // Use the state value...
}
```

## Complex Values

Cache values are not limited to simple strings. A query can return JSON objects, delimited lists, or any other text format — the plugin stores and returns the value as-is.

For example, a zip code cache could return a full JSON record per key:

<img src="images/complex.png" width="600" alt="Cache Inspector showing JSON blob values">

In channel code, parse the returned string as needed:

```javascript
var raw = $g('zip').lookup(zip);
if (raw != null) {
    var info = JSON.parse(raw);
    var state = info.state;
    var county = info.county;
    var timezone = info.timezone;
}
```

## Error Handling

If the database is unreachable or the query fails, the `lookup` call throws an exception. Handle this in your channel code:

```javascript
try {
    var value = $g('zip2').lookup(key);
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
