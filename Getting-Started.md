# Getting Started

This page walks through creating your first cache definition and using it from a channel.

## Create a Cache Definition

1. Open the OIE Administrator and navigate to **Settings > Cache Manager**.

2. Click **New** in the left task pane.

<img src="images/3.png" width="500" alt="New Cache Definition dialog">

3. Fill in the cache definition fields:
   - **Name**: A descriptive name (e.g., `zip2`)
   - **Driver**: Select your database driver from the dropdown (e.g., **PostgreSQL**), or choose **Custom** and enter the driver class manually
   - **URL**: The JDBC connection URL for your external database (e.g., `jdbc:postgresql://pg1:5432/work`)
   - **Username** / **Password**: Database credentials
   - **SQL**: A parameterized query with `?` as the key placeholder, e.g.:
     ```sql
     SELECT zip, state FROM zip_code_database WHERE zip = ?::integer
     ```
   - **Key Column**: The result column to use as the cache key (e.g., `zip`)
   - **Value Column**: The result column to use as the cache value (e.g., `state`)

4. Leave **Max Size** and **Eviction** at their defaults (10,000 entries and 60 minutes) or adjust as needed.

<img src="images/6.png" width="500" alt="Completed cache definition example">

## Test Before Saving

- Click **Test Connection** to verify the database is reachable with the provided credentials.

<img src="images/4.png" width="350" alt="Connection test successful">

- Click **Test Query** to run the SQL with a sample key and confirm it returns the expected result.

<img src="images/5.png" width="350" alt="Query test result showing key and value">

Both tests use the values currently entered in the dialog — you do not need to save first.

## Save

Click **Save**. The cache definition appears in the settings table and is immediately available.

## Use in a Channel

In any channel's JavaScript context (filter, transformer, preprocessor, etc.):

```javascript
var state = $g('zip2').lookup(zip);
```

- Returns the cached `String` value, or `null` if the key is not found.
- The first call for a given key loads from the database. Subsequent calls return from memory.

## Next Steps

- [Managing Caches](Managing-Caches) — Full reference for all definition fields and settings panel features
- [Cache Inspector](Cache-Inspector) — View statistics and browse cached entries
- [Using Caches in Channels](Using-Caches-in-Channels) — Detailed channel API documentation

---
[← Installation](Installation) | [Next: Managing Caches →](Managing-Caches)
