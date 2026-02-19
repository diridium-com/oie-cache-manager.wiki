# Security Considerations

## Permissions

All REST API operations are protected by OIE's built-in permission model via `@MirthOperation`:

| Operation | Required Permission |
|-----------|-------------------|
| List / view cache definitions, statistics, snapshots | `SERVER_SETTINGS_VIEW` |
| Create / update / delete definitions, refresh, test connection | `SERVER_SETTINGS_EDIT` |

These are enforced server-side by the `MirthServlet` framework. Users without the required permission will receive a 403 response.

## Password Storage

Cache definitions include JDBC credentials (username and password) for connecting to external databases. These credentials are stored in the OIE application database in the `cache_definition` table.

**Passwords are encrypted at rest** using the OIE engine's built-in encryptor (`ConfigurationController.getEncryptor()`). Encrypted values are stored with a `{enc}` prefix in the database. If the encryptor is unavailable (e.g., during migration from an older version), the plugin falls back to storing the password in plaintext and logs a warning.

Legacy plaintext passwords from earlier versions are transparently decrypted on read and will be re-encrypted on the next save (create or update).

If the encryptor is unavailable when reading a cache definition (e.g., during a key rotation), the password field will appear **empty** in the admin UI. The administrator must re-enter the password and save the definition. The server log will contain a warning with details.

Administrators should be aware that:

- The REST API returns decrypted passwords in cache definitions to any user with `SERVER_SETTINGS_VIEW` permission
- Ensure the OIE REST API is accessed over TLS to protect credentials in transit
- Passwords are decrypted in memory at runtime for JDBC connections — this is inherent to any system that connects to databases

### Recommendations

- Restrict direct access to the OIE application database to essential personnel
- Use dedicated service accounts with minimal privileges for cache database connections — avoid reusing credentials that grant broader access
- Ensure the OIE REST API is accessed over TLS to protect credentials in transit
- Grant `SERVER_SETTINGS_VIEW` only to users who need it

---
[← Troubleshooting](Troubleshooting) | [Home](Home)
