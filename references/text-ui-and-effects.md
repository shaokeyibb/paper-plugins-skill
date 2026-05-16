# Text, UI, Dialogs, Display Entities, And Effects

Use this reference for chat output, hover/click text, MiniMessage, dialogs, display entities, particles, boss bars, action bars, and other player-facing presentation.

## Adventure Components

Use Adventure `Component` for all modern Paper text:

```java
player.sendMessage(Component.text("Saved", NamedTextColor.GREEN));
```

Use MiniMessage for formatted templates:

```java
private static final MiniMessage MINI_MESSAGE = MiniMessage.miniMessage();

Component message = MINI_MESSAGE.deserialize(
    "<green>Saved <white><name></white></green>",
    Placeholder.unparsed("name", player.getName())
);
player.sendMessage(message);
```

Use `Placeholder.unparsed` for user-provided text unless rich formatting is explicitly allowed.

## Legacy Text Boundaries

Avoid legacy section-sign color strings in new code. Convert legacy text only at compatibility boundaries such as old config formats or third-party plugin APIs.

When reading MiniMessage from config, document whether administrators may use tags, and sanitize user-controlled values.

## Dialog API

Use Dialog API for native client dialogs when the target Paper version supports it. Treat it as experimental and version-sensitive.

General pattern:

```java
DialogBase base = DialogBase.builder(Component.text("Example"))
    .body(List.of(DialogBody.plainMessage(Component.text("Choose an action"))))
    .canCloseWithEscape(true)
    .build();

Dialog dialog = Dialog.create(builder -> builder.empty()
    .base(base)
    .type(DialogType.notice()));

player.showDialog(dialog);
```

For button actions:

- Use `Key.key(pluginNamespace, "path/to/action")` for custom click identifiers.
- Keep namespaces generic and derived from the plugin name.
- Validate the player/session before mutating game state.
- Handle missing or invalid input defensively.
- Prefer callbacks for simple local actions and event handlers for centralized routing.

Do not assume dialog APIs exist on older Paper versions.

## Dialog Input Handling

Use stable input IDs and isolate parsing:

```java
private OptionalInt readLevel(DialogResponseView view) {
    if (view == null) {
        return OptionalInt.empty();
    }
    Float value = view.getFloat("level");
    if (value == null || value < 0 || value > 100) {
        return OptionalInt.empty();
    }
    return OptionalInt.of(value.intValue());
}
```

Keep validation server-side. Client UI constraints are a convenience, not an authorization boundary.

## Display Entities

Display entities are useful for holograms, previews, signs, in-world labels, and visual props. Keep them managed:

- Store plugin ownership using PDC.
- Remove or refresh displays when chunks unload, source blocks are removed, or the plugin disables.
- Avoid spawning unmanaged display entities on repeating tasks.
- Batch updates and avoid per-tick text reconstruction unless necessary.

## Particles And Effects

Particles are presentation, not state. Keep effect code separate from game logic:

```java
world.spawnParticle(Particle.HAPPY_VILLAGER, location, 8, 0.2, 0.4, 0.2, 0.0);
```

Use viewer-targeted particle calls when effects are private or expensive. Keep intervals conservative on busy servers.

## UI Review Checks

- Use components for all text.
- Keep MiniMessage templates centralized.
- Never deserialize raw user input as MiniMessage unless explicitly intended.
- Keep dialog actions namespaced and permission-checked.
- Clean up display entities and scheduled visual tasks on disable.

## Official Sources

- Component API: https://docs.papermc.io/paper/dev/component-api/introduction/
- MiniMessage: https://docs.papermc.io/paper/dev/component-api/minimessage/
- Dialogs: https://docs.papermc.io/paper/dev/dialogs/
- Display entities: https://docs.papermc.io/paper/dev/display-entities/
- Particles: https://docs.papermc.io/paper/dev/particles/
