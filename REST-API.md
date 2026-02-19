# REST API

OIE Cache Manager exposes a REST API for programmatic access to cache definitions and operations. The API is available at:

```
https://<server>:<port>/api/extensions/oie-cache-manager
```

## Authentication

All API requests require authentication using OIE credentials. Use HTTP Basic Authentication or session-based authentication consistent with other OIE API calls.

## Permissions

| Operation Type | Required Permission |
|----------------|-------------------|
| Read (list, get, statistics, snapshot) | `SERVER_SETTINGS_VIEW` |
| Write (create, update, delete, refresh, test) | `SERVER_SETTINGS_EDIT` |

## Content Types

All endpoints consume and produce `application/json` and `application/xml`.

## Endpoints

### List Cache Definitions

Retrieves all cache definitions.

```
GET /api/extensions/oie-cache-manager/definitions
```

**Parameters:** None

**Response:** List of `CacheDefinition` objects

**Permission:** `SERVER_SETTINGS_VIEW`

---

### Get Cache Definition

Retrieves a single cache definition by ID.

```
GET /api/extensions/oie-cache-manager/definitions/{id}
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** `CacheDefinition` object

**Permission:** `SERVER_SETTINGS_VIEW`

---

### Create Cache Definition

Creates a new cache definition.

```
POST /api/extensions/oie-cache-manager/definitions
```

**Body:** `CacheDefinition` object (without `id` — the server assigns one)

**Response:** The created `CacheDefinition` object (with assigned `id`)

**Validation:** Returns `400 Bad Request` if any required field is missing or invalid. See [Validation Rules](#validation-rules).

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Update Cache Definition

Updates an existing cache definition.

```
PUT /api/extensions/oie-cache-manager/definitions/{id}
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Body:** `CacheDefinition` object with updated fields

**Response:** The updated `CacheDefinition` object

**Validation:** Returns `400 Bad Request` if any required field is missing or invalid. See [Validation Rules](#validation-rules).

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Delete Cache Definition

Deletes a cache definition and invalidates its in-memory cache.

```
DELETE /api/extensions/oie-cache-manager/definitions/{id}
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** No content

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Refresh Cache

Re-fetches from the database only the entries currently in the in-memory cache. Does not load keys that have never been looked up.

```
POST /api/extensions/oie-cache-manager/definitions/{id}/refresh
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** No content

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Test Connection (Saved Definition)

Tests the JDBC connection for an existing, saved cache definition.

```
POST /api/extensions/oie-cache-manager/definitions/{id}/testConnection
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** Success or error message string

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Test Connection (Inline)

Tests a JDBC connection using unsaved cache definition values. Useful for validating connection settings before saving.

```
POST /api/extensions/oie-cache-manager/testConnectionInline
```

**Body:** `CacheDefinition` object with connection fields populated

**Response:** Success or error message string

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Test Query (Inline)

Runs the SQL query from an unsaved cache definition against the database using a sample key. Useful for validating the query before saving.

```
POST /api/extensions/oie-cache-manager/testQueryInline?sampleKey={sampleKey}
```

**Parameters:**
- `sampleKey` (query, required): A sample key to bind to the `?` placeholder in the SQL

**Body:** `CacheDefinition` object with connection and query fields populated

**Response:** Result string showing the key and value that would be cached

**Permission:** `SERVER_SETTINGS_EDIT`

---

### Get All Cache Statistics

Retrieves runtime statistics for all active caches.

```
GET /api/extensions/oie-cache-manager/statistics
```

**Parameters:** None

**Response:** List of `CacheStatistics` objects

**Permission:** `SERVER_SETTINGS_VIEW`

---

### Get Cache Statistics

Retrieves runtime statistics for a single cache.

```
GET /api/extensions/oie-cache-manager/definitions/{id}/statistics
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** `CacheStatistics` object with fields: `size`, `hitCount`, `missCount`, `hitRate`, `evictionCount`, `averageLoadPenaltyNanos`, `totalLoadTimeNanos`, `estimatedMemoryBytes`

**Permission:** `SERVER_SETTINGS_VIEW`

---

### Get Cache Snapshot

Retrieves a point-in-time snapshot containing both statistics and all cached entries.

```
GET /api/extensions/oie-cache-manager/definitions/{id}/snapshot
```

**Parameters:**
- `id` (path, required): Cache definition ID

**Response:** `CacheSnapshot` object containing:
- `statistics` — `CacheStatistics` object
- `entries` — List of `CacheEntry` objects, each with `key`, `value`, `loadedAtMillis`, `accessCount`

**Permission:** `SERVER_SETTINGS_VIEW`

## Validation Rules

The Create and Update endpoints validate the `CacheDefinition` body before processing. If validation fails, the server returns `400 Bad Request` with a descriptive error message.

| Field | Rule |
|-------|------|
| `name` | Required, must not be blank |
| `driver` | Required, must not be blank |
| `url` | Required, must not be blank |
| `query` | Required, must not be blank |
| `valueColumn` | Required, must not be blank |
| `maxSize` | Must be non-negative (0 means unlimited) |
| `evictionDurationMinutes` | Must be non-negative (0 means no time-based eviction) |
| `maxConnections` | Must be at least 1 |

---
[← Using Caches in Channels](Using-Caches-in-Channels) | [Next: Troubleshooting →](Troubleshooting)
