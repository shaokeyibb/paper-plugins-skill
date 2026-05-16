# Project Setup, Descriptors, And Lifecycle

Use this reference when creating or changing Gradle setup, plugin descriptors, bootstrap code, plugin loaders, lifecycle handlers, or version selection.

## Version Selection

- Maintain existing target versions unless the user asks to upgrade.
- For new plugins, check the current official docs before choosing versions. The 2026 Paper docs show examples using Java 25 and Paper API `26.1.2`.
- Pin a Paper API version in build files instead of relying on dynamic latest versions in committed project code.
- Keep compile-time API (`compileOnly`) separate from runtime libraries. The Paper API is provided by the server.

## Gradle Baseline

Use a minimal Java plugin project unless the repository already has conventions:

```kotlin
plugins {
    java
}

repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2-R0.1-SNAPSHOT")
}

java {
    toolchain.languageVersion.set(JavaLanguageVersion.of(25))
}
```

Adjust the Java version and API coordinate to the target Paper version. Older plugin branches often use Java 21.

## Descriptor Choice

Use `src/main/resources/plugin.yml` when:

- The plugin should remain broadly Bukkit/Spigot compatible.
- The plugin only needs a main class, commands, permissions, soft dependencies, and normal lifecycle.
- The target server mix is not strictly Paper.

Use `src/main/resources/paper-plugin.yml` when:

- The plugin intentionally requires Paper.
- It needs a bootstrapper, plugin loader, lifecycle callbacks before normal enable, or Paper-only dependency behavior.
- It performs registry bootstrap work that cannot be expressed through `plugin.yml`.

Paper docs describe Paper plugins as experimental. Keep `paper-plugin.yml` usage deliberate and localized.

## plugin.yml Shape

For normal plugins:

```yaml
name: ExamplePlugin
version: "1.0.0"
main: com.example.exampleplugin.ExamplePlugin
api-version: "1.21"
description: Example Paper plugin
authors:
  - ExampleAuthor
commands:
  example:
    description: Runs the example command
    permission: example.command
permissions:
  example.command:
    description: Allows /example
    default: true
```

Register modern Brigadier commands in code even if the descriptor contains compatibility metadata.

## paper-plugin.yml Shape

For Paper-only plugins:

```yaml
name: ExamplePlugin
version: "1.0.0"
main: com.example.exampleplugin.ExamplePlugin
bootstrapper: com.example.exampleplugin.ExampleBootstrap
loader: com.example.exampleplugin.ExampleLoader
api-version: "1.21"
description: Example Paper-only plugin
authors:
  - ExampleAuthor
```

Only include `bootstrapper` or `loader` when code actually implements them.

## Main Class

Use a clear plugin root:

```java
public final class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        saveDefaultConfig();
        getLogger().info("ExamplePlugin enabled");
    }

    @Override
    public void onDisable() {
        // Cancel plugin-owned tasks and close resources.
    }
}
```

Avoid static plugin singletons unless a local project already standardizes on them. Prefer constructor injection or a small service container owned by the plugin instance.

## Bootstrap And Lifecycle

Use lifecycle events for Paper-managed registration phases:

- Commands: `LifecycleEvents.COMMANDS`
- Datapack or registry-sensitive setup: bootstrap phase, where supported
- Custom registries or dialogs: only in the phase required by the relevant API

Do not move normal runtime work into bootstrap. Keep bootstrap fast and deterministic.

## Resource Packaging

- Put descriptors, config defaults, language files, and datapacks under `src/main/resources`.
- Verify the built JAR contains exactly one intended plugin descriptor.
- If shading dependencies, relocate libraries that can conflict with other plugins, and never shade Paper API.

## Official Sources

- Project setup: https://docs.papermc.io/paper/dev/project-setup/
- Paper plugins: https://docs.papermc.io/paper/dev/getting-started/paper-plugins/
- Plugin descriptor: https://docs.papermc.io/paper/dev/plugin-yml/
- Lifecycle: https://docs.papermc.io/paper/dev/lifecycle/
