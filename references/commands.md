# Commands

Use this reference when implementing, migrating, or reviewing commands, argument parsing, permissions, suggestions, or command registration.

## Preferred Model

Use Paper's Brigadier command API for commands that need structured arguments, suggestions, permissions, or client-side parsing. Use `BasicCommand` only for simple command surfaces where string-array parsing is adequate.

Register commands through `LifecycleEvents.COMMANDS` so Paper can rebuild command state during lifecycle refreshes:

```java
public final class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        getLifecycleManager().registerEventHandler(LifecycleEvents.COMMANDS, event -> {
            event.registrar().register(createRootCommand());
        });
    }

    private LiteralCommandNode<CommandSourceStack> createRootCommand() {
        return Commands.literal("example")
            .requires(source -> source.getSender().hasPermission("example.command"))
            .then(Commands.literal("reload")
                .executes(this::reloadCommand))
            .build();
    }

    private int reloadCommand(CommandContext<CommandSourceStack> ctx) {
        reloadConfig();
        ctx.getSource().getSender().sendMessage(Component.text("Configuration reloaded"));
        return Command.SINGLE_SUCCESS;
    }
}
```

## Source Semantics

- `ctx.getSource().getSender()` is the command sender.
- `ctx.getSource().getExecutor()` is the executing entity when command execution is redirected through Minecraft command mechanics.
- Use sender for feedback and permissions. Use executor only when the command's effect should apply to the executed-as entity.

## Arguments

Use native Brigadier types for primitive values:

- `BoolArgumentType.bool()`
- `IntegerArgumentType.integer(min, max)`
- `DoubleArgumentType.doubleArg(min, max)`
- `StringArgumentType.word()`
- `StringArgumentType.string()`
- `StringArgumentType.greedyString()` as the final argument only

Use Paper `ArgumentTypes` for Minecraft-aware values such as players, worlds, blocks, item stacks, entities, and resources. Confirm availability against the target API version.

## Suggestions

Use `suggests` for dynamic completions:

```java
.then(Commands.argument("name", StringArgumentType.word())
    .suggests((ctx, builder) -> {
        String remaining = builder.getRemainingLowerCase();
        for (Player player : Bukkit.getOnlinePlayers()) {
            String name = player.getName();
            if (name.toLowerCase(Locale.ROOT).startsWith(remaining)) {
                builder.suggest(name);
            }
        }
        return builder.buildFuture();
    }))
```

Build suggestions synchronously unless the data source is external. If suggestions need a database or network call, avoid touching Bukkit/Paper game objects from the async continuation.

## Permissions And Visibility

Put permission checks in `.requires(...)` so unavailable command branches are hidden where the client can understand them:

```java
.requires(source -> source.getSender().hasPermission("example.admin"))
```

When visibility changes at runtime for a player, call `player.updateCommands()` sparingly. It has bandwidth and client update cost.

## Custom Arguments

Use `CustomArgumentType` or `CustomArgumentType.Converted` to wrap an existing native type when parsing domain values. Keep parsing deterministic and throw Brigadier `CommandSyntaxException` for invalid input.

Do not parse `String[] args` manually for command trees with nested subcommands, typed values, or complex suggestions.

## Command Review Checks

- Verify every execution path returns `Command.SINGLE_SUCCESS` or another meaningful Brigadier result.
- Send user-facing text as Adventure `Component` or MiniMessage, not legacy color strings.
- Make console behavior explicit for commands that require a player.
- Keep mutation logic outside the command-tree construction method where possible.
- Do not register the same command in both descriptor command executor and lifecycle command API unless compatibility is intentional.

## Official Sources

- Command API introduction: https://docs.papermc.io/paper/dev/command-api/basics/introduction/
- Registration: https://docs.papermc.io/paper/dev/command-api/basics/registration/
- Arguments: https://docs.papermc.io/paper/dev/command-api/basics/arguments-and-literals/
- Requirements: https://docs.papermc.io/paper/dev/command-api/basics/requirements/
- Custom arguments: https://docs.papermc.io/paper/dev/command-api/basics/custom-arguments/
