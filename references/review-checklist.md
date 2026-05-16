# Review Checklist

Use this reference before finishing a Paper plugin change or when the user asks for a review.

## Build And Static Checks

- Run the repository build command, usually `./gradlew build` or `.\gradlew.bat build`.
- Run tests or `check` when the change touches shared behavior, persistence, command parsing, or serialization.
- Confirm the built JAR includes exactly one intended plugin descriptor.
- Confirm no Paper API dependency is shaded into the plugin JAR.

## Descriptor And Startup

- Descriptor main class matches the Java/Kotlin package.
- `api-version` matches the intended server target.
- Commands and permissions are declared where compatibility requires it.
- Paper-only `paper-plugin.yml` is used only when Paper-only lifecycle features are needed.
- Startup logs clearly report unrecoverable config or dependency failures.

## Runtime Safety

- No blocking database, network, or large file work runs on the tick thread.
- Async callbacks do not mutate live Bukkit/Paper objects directly.
- Tasks are cancelled or naturally bounded on plugin disable.
- Folia support is either implemented intentionally or not claimed.

## API Quality

- User-facing text uses Adventure components.
- MiniMessage user input is escaped or passed as unparsed placeholders.
- Commands use Brigadier or `BasicCommand` intentionally.
- Namespaced keys use the plugin namespace and stable paths.
- Experimental APIs are isolated and checked against the target version.

## Data Integrity

- PDC keys are stable and small.
- Config defaults are included in resources.
- Persistent schemas are versioned when they can evolve.
- Database statements are prepared and resources are closed.
- Caches have clear load, invalidate, flush, and shutdown behavior.

## Gameplay And UX

- Permissions guard both command visibility and execution.
- Console behavior is explicit for player-only actions.
- Events respect cancellation and priority.
- Display entities, boss bars, dialogs, and scheduled visual effects are cleaned up.
- Error messages are useful without leaking internal details.

## Release Notes

Mention:

- Target Paper/Minecraft version.
- Required Java version.
- Whether Paper-only features are used.
- Any config, data, or permission migrations.
