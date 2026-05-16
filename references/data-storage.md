# Data, Configuration, Persistence, And Storage

Use this reference for Persistent Data Container, config files, custom YAML/JSON data, serialization, caches, SQLite/MySQL/PostgreSQL, and save/load boundaries.

## Choose The Storage Layer

Use PDC for:

- Small plugin-owned metadata attached to items, entities, blocks, chunks, or worlds
- Stable identifiers
- Ownership marks
- Lightweight state that follows the holder

Use configuration files for:

- Administrator settings
- Default messages
- Feature toggles
- Static definitions loaded at startup or reload

Use separate data files or databases for:

- Large or queryable player data
- Relational data
- History/audit logs
- Cross-server synchronization
- Data that must survive holder deletion

## Persistent Data Container

Use a plugin-owned key:

```java
NamespacedKey key = new NamespacedKey(plugin, "owner_id");
container.set(key, PersistentDataType.STRING, ownerId.toString());
```

Read defensively:

```java
String raw = container.get(key, PersistentDataType.STRING);
if (raw == null) {
    return Optional.empty();
}
```

PDC guardrails:

- Keep keys stable once released.
- Do not store large JSON blobs in PDC when a file or database would be clearer.
- Do not treat PDC as hidden from malicious clients when data is attached to items.
- Be careful when copying items or blocks; metadata movement may not match domain expectations.

## Configuration Files

For small plugin settings, use Bukkit/Paper configuration APIs:

```java
saveDefaultConfig();
int radius = getConfig().getInt("feature.radius", 16);
```

For complex configuration, create typed config objects and validate at load time:

- Fail fast for invalid required values.
- Warn and use defaults for optional values.
- Keep comments in default resource files.
- Avoid writing back to the main config unless the user requested migration or normalization.

## Serialization

Prefer structured serializers over string splitting:

- Bukkit `ConfigurationSerializable` for simple Bukkit-oriented objects
- Gson/Jackson for JSON files when the project already uses them
- SQL schemas for relational data
- Adventure serializers for text components

Version persisted schemas:

```yaml
schema-version: 1
```

Add migrations when changing stored data shape.

## Database Boundaries

Keep JDBC and blocking I/O away from the tick thread:

```java
CompletableFuture
    .supplyAsync(() -> repository.loadProfile(playerId), databaseExecutor)
    .thenAccept(profile -> Bukkit.getScheduler().runTask(plugin, () -> {
        if (Bukkit.getPlayer(playerId) != null) {
            profileCache.put(playerId, profile);
        }
    }));
```

For Folia targets, return to the appropriate entity or region scheduler instead of a global Bukkit task.

Database guardrails:

- Use a bounded executor for database work.
- Close pools on plugin disable.
- Use prepared statements.
- Keep schema migrations deterministic and idempotent.
- Do not mutate Bukkit objects from async callbacks.

## Cache Strategy

- Cache read-heavy data with clear invalidation.
- Mark dirty records and flush periodically or at lifecycle boundaries.
- Save critical data immediately when loss would be unacceptable.
- Flush and close on plugin disable.

## Official Sources

- Persistent Data Container: https://docs.papermc.io/paper/dev/pdc/
- Plugin configuration: https://docs.papermc.io/paper/dev/plugin-configurations/
- Serialization: https://docs.papermc.io/paper/dev/serialization/
- Databases: https://docs.papermc.io/paper/dev/using-databases/
