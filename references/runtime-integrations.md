# Runtime Integrations, Scheduler, Events, Folia, And Messaging

Use this reference for scheduled tasks, async work, Folia compatibility, event listeners, plugin messaging channels, and runtime integrations.

## Threading Baseline

Most world, entity, inventory, scoreboard, command, and plugin-manager operations must not run on arbitrary async threads. Treat the tick thread model as a correctness boundary.

Use async execution for:

- Database calls
- Network calls
- File parsing or compression
- CPU-heavy calculations that do not touch live game objects

Return to the correct scheduler before mutating live game state.

## Standard Paper Scheduler

For normal Paper targets:

```java
Bukkit.getScheduler().runTask(plugin, () -> {
    // Safe synchronous game-state work.
});

Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    // Blocking I/O or CPU work that does not touch live game state.
});
```

Cancel long-running repeating tasks on disable, or store task handles in an owner service that shuts down cleanly.

## Folia Compatibility

Only claim Folia support when the code avoids global-main-thread assumptions.

Use the scheduler that matches ownership:

- Entity scheduler for work tied to a specific entity or player.
- Region scheduler for work tied to a location.
- Async scheduler for non-game-state work.
- Global region scheduler only for APIs documented as global-region-safe.

Do not mix Paper-only global scheduler assumptions into Folia-compatible code.

## Events

Listener pattern:

```java
public final class ExampleListener implements Listener {
    private final ExampleService service;

    public ExampleListener(ExampleService service) {
        this.service = service;
    }

    @EventHandler(ignoreCancelled = true)
    public void onInteract(PlayerInteractEvent event) {
        service.handleInteract(event.getPlayer(), event.getClickedBlock());
    }
}
```

Register in `onEnable`:

```java
getServer().getPluginManager().registerEvents(new ExampleListener(service), this);
```

Event guardrails:

- Use `ignoreCancelled = true` when appropriate.
- Respect cancellation and priority semantics.
- Keep listeners thin; delegate domain logic to services.
- Do not perform blocking I/O in event handlers.
- Validate nullability on event accessors.

## Plugin Messaging

Use plugin messaging for proxy or client channel communication when a connected player can carry the message.

Guardrails:

- Register incoming and outgoing channels during enable.
- Validate channel names and payload lengths.
- Treat incoming plugin messages as untrusted input.
- Remember messages generally require a player connection; they are not a general server-to-proxy socket replacement.

## External Integrations

For optional plugin dependencies:

- Use `softdepend` or Paper dependency metadata.
- Detect plugin presence at runtime.
- Isolate integration code so the plugin still loads when the dependency is absent.

For required dependencies:

- Declare the dependency in the descriptor.
- Fail clearly during enable when the dependency is missing or incompatible.

## Official Sources

- Scheduler: https://docs.papermc.io/paper/dev/scheduler/
- Folia support: https://docs.papermc.io/paper/dev/folia-support/
- Events: https://docs.papermc.io/paper/dev/event-listeners/
- Plugin messaging: https://docs.papermc.io/paper/dev/plugin-messaging/
