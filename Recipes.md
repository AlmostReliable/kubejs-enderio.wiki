# Basic Recipes

## Fire Crafting

Fire Crafting allows you to light a specific block on fire. After a bit of time, the fire will go out and the block will spawn items from the specified loot table.
<!-- <br>To avoid loot explosions when using a loot table with a lot of items, you can also limit the item amount. -->

- access in recipes event via: `event.recipes.enderio.fire_crafting`
- parameters:
  - `base_blocks`
    - required
    - array of blocks and/or block tags
    - needs to be passed to the function directly
  - `lootTable` <!-- TODO: edit in next EnderIO version -->
    - required
    - single string in the format of a ResourceLocation
    - needs to be passed to the function directly
  - `dimensions`
    - optional, default value: `"minecraft:overworld"`
    - array of strings in the format of ResourceLocations
    - can be passed to the function directly or chained with `.dimension(string)` or `.dimensions(string[])`
  <!-- - `itemAmount` -->

### Examples

```js
ServerEvents.recipes(event => {

    // remove all fire crafting recipes
    event.remove({ type: "enderio:fire_crafting" });

    // spawn items from the simple_dungeon loot table when igniting dirt or any kind of glass
    // this example uses a block tag
    // limited to the overworld by default
    event.recipes.enderio.fire_crafting(
        ["minecraft:dirt", "#forge:glass"],
        "minecraft:chests/simple_dungeon"
    );

    // spawn items from the simple_dungeon loot table when igniting obsidian
    // limited to the overworld and the nether
    event.recipes.enderio.fire_crafting(
        ["minecraft:obsidian"],
        "minecraft:chests/simple_dungeon",
        ["minecraft:overworld", "minecraft:the_nether"]
    );

    // spawn items from the simple_dungeon loot table when igniting white wool
    // this example uses KubeJS' block wrapper
    // limited to the overworld and the end
    // this example uses the dimension chaining function
    event.recipes.enderio.fire_crafting(
        [Block.id("minecraft:white_wool")],
        "minecraft:chests/simple_dungeon"
    ).dimensions(["minecraft:overworld", "minecraft:end",]);
});
```

## Grinding Ball

The Grinding Ball recipe type allows you to define custom grinding balls that are used in the Sag Mill to alter the recipe processing.<br>
Although the modifiers are passed as floats, they are internally converted to percentages.<br>

- access in recipes event via: `event.recipes.enderio.grinding_ball`
- parameters:
  - `item`
    - required
    - single string in the format of a ResourceLocation or an instance of an Item or Ingredient wrapper
    - when using wrappers, only the item ID is used, no amount or NBT support
    - needs to be passed to the function directly
  - `grinding`
    - defines the chance to double the output
    - optional, default value: `1`
    - float value
    - can be passed to the function directly or chained with `.doublingChance(float)`
  - `chance`
    - defines the bonus multiplier
    - optional, default value: `1`
    - float value
    - can be passed to the function directly or chained with `.bonusMultiplier(float)`
  - `power`
    - defines the power use multiplier
    - optional, default value: `1`
    - float value
    - can be passed to the function directly or chained with `.powerUse(float)`
  - `durability`
    - defines the durability of the grinding ball
    - optional, default value: `10`
    - integer value
    - can be passed to the function directly or chained with `.durability(int)`

### Modifier value examples:
- 1.0 = 100% = no change
- 0.5 = 50% = half the amount
- 2.0 = 200% = double the amount

### Examples

```js
ServerEvents.recipes(event => {

    // remove all grinding ball recipes
    event.remove({ type: "enderio:grinding_ball" });

    // adds a stick as grinding ball
    // uses default values for all modifiers
    // has a durability of 10
    event.recipes.enderio.grinding_ball("stick");

    // adds a potato as grinding ball
    // default output doubling chance
    // bonus multiplier of 2
    // power use multiplier of 2
    event.recipes.enderio.grinding_ball("potato", 1, 2, 2, 100);

    // adds a stone as grinding ball
    // uses chaining functions for all modifiers
    event.recipes.enderio.grinding_ball("stone")
      .doublingChance(3)
      .bonusMultiplier(2)
      .powerUse(2)
      .durability(100);
});
```

# Machine Recipes

TODO: see the all examples page
