# Items, Data Components, Registries, And Recipes

Use this reference for custom items, item metadata, data components, registries, keys, tags, and crafting recipes.

## Item Data Strategy

For broad compatibility:

- Use `ItemStack` and `ItemMeta` for simple display name, lore, enchantments, custom model data, and persistent metadata.
- Store plugin identity in item PDC.
- Keep item construction in factories so future API changes are localized.

For newer Paper versions:

- Consider Data Component API when the target version supports it and the change requires component-level item data.
- Treat Data Component API as experimental and version-sensitive.
- Avoid mixing multiple item mutation styles in the same code path unless required by compatibility.

## Item Factory Pattern

```java
public final class ExampleItems {
    private final JavaPlugin plugin;
    private final NamespacedKey typeKey;

    public ExampleItems(JavaPlugin plugin) {
        this.plugin = plugin;
        this.typeKey = new NamespacedKey(plugin, "item_type");
    }

    public ItemStack createTool() {
        ItemStack item = ItemStack.of(Material.BLAZE_ROD);
        ItemMeta meta = item.getItemMeta();
        meta.displayName(Component.text("Example Tool", NamedTextColor.GOLD));
        meta.getPersistentDataContainer().set(typeKey, PersistentDataType.STRING, "tool");
        item.setItemMeta(meta);
        return item;
    }
}
```

Keep item type strings stable after release.

## Data Components

Use data components when:

- The feature is Paper-only for the target version.
- Item behavior requires component-level data.
- You have confirmed the exact API shape in current Javadocs.

Guardrails:

- Localize component writes in one module.
- Add compile checks for target API.
- Keep fallback or migration behavior explicit if supporting older versions.

## Registries

Use registry APIs to read Minecraft/Paper registries by key. Use registry mutation only in the lifecycle phase required by the docs and target API.

When creating keys:

```java
Key key = Key.key(plugin.getName().toLowerCase(Locale.ROOT), "example");
```

Prefer a normalized constant namespace instead of deriving from user-provided text at runtime.

For bootstrap registry work:

- Use `paper-plugin.yml` if Paper-only lifecycle behavior is required.
- Keep registry registration deterministic.
- Do not perform file I/O, database calls, or player lookups during registry bootstrap.

## Recipes

Register recipes during plugin enable unless the recipe API or target version requires a different lifecycle:

```java
NamespacedKey key = new NamespacedKey(plugin, "example_tool");
ShapedRecipe recipe = new ShapedRecipe(key, exampleItems.createTool());
recipe.shape(" B ", " S ", " S ");
recipe.setIngredient('B', Material.BLAZE_POWDER);
recipe.setIngredient('S', Material.STICK);
Bukkit.addRecipe(recipe);
```

Recipe guardrails:

- Use stable `NamespacedKey` values.
- Remove or replace existing recipes with the same key during reload-like flows if needed.
- Keep recipe definitions data-driven when plugins expose many recipes.
- Validate ingredients and result items during startup.

## Tags And Materials

Prefer tags where the game concept is a category rather than a single material. Check target API availability before using new materials, entities, or registry keys.

## Official Sources

- Data Components: https://docs.papermc.io/paper/dev/data-component-api/
- Registries: https://docs.papermc.io/paper/dev/registries/
- Recipes: https://docs.papermc.io/paper/dev/recipes/
- Javadocs: https://jd.papermc.io/paper/
