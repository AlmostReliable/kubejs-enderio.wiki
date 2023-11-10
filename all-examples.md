Wiki is still a work in progress and will be done when I have more time.

Here is a basic overview of example recipes:
```js
ServerEvents.recipes(e => {
    const {
        fire_crafting,
        grinding_ball,
        alloy_smelting,
        enchanting,
        painting,
        sag_milling,
        slicing,
        soul_binding,
        tank,
    } = e.recipes.enderio;

    // fire_crafting(block or block tags, loot table, dimensions)
    e.remove({ type: "enderio:fire_crafting" });
    fire_crafting(["minecraft:dirt", "#forge:glass"], "minecraft:chests/simple_dungeon");
    fire_crafting(["minecraft:obsidian"], "minecraft:chests/simple_dungeon", [
        "minecraft:overworld",
        "minecraft:the_nether",
    ]);
    fire_crafting([Block.id("minecraft:white_wool")], "minecraft:chests/simple_dungeon").dimensions([
        "minecraft:overworld",
        "minecraft:end",
    ]);

    // grinding_ball(item, [o] float doubleChance, [o] float bonusMultiplier, [o] float powerUse, [o] int durability)
    e.remove({ type: "enderio:grinding_ball" });
    grinding_ball("stick");
    grinding_ball("potato", 1, 2, 2, 100);
    grinding_ball("stone").doublingChance(1).bonusMultiplier(2).powerUse(2).durability(100);

    // alloy_smelting(itemstack output, counted ingredient input, [o] energy, [o] experience)
    e.remove({ type: "enderio:alloy_smelting" });
    alloy_smelting("stick", ["3x apple", Ingredient.of("stone", 2), "5x #forge:ingots/iron"]);
    alloy_smelting(Item.of("stone", 15), [Ingredient.of("#forge:glass", 5), "5x #forge:ingots/iron"], 10000, 3);
    alloy_smelting("oak_planks", ["3x dirt"]).energy(500).experience(0.5).id("kubejs:alloy_smelter/something");

    // enchanting(enchantment, ingredient input, [o] amount for ingredient, [o] level cost multiplier)
    e.remove({ type: "enderio:enchanting" });
    enchanting("minecraft:sharpness", "granite");
    enchanting("minecraft:thorns", "5x diorite", 3, 3);
    enchanting("minecraft:protection", "#forge:glass").amount(2).costMultiplier(2);

    // painting(output item, ingredient input)
    e.remove({ type: "enderio:painting" });
    painting("stick", "apple");
    painting("potato", Ingredient.of("#forge:glass"));

    // sag_milling(outputitem output, ingredient input, [o] energy, [o] bonus type)
    e.remove({ type: "enderio:sag_milling" });
    sag_milling(["potato", "carrot"], "apple");
    sag_milling(
        [Ingredient.of("#forge:glass", 3), Item.of("stone", 15).withChance(0.5), "3x iron_ingot"],
        "#forge:ingots",
        10000,
        EIOBonusType.NONE
    );
    sagmilling(["stick"], "white_wool").energy(500).bonus(EIOBonusType.CHANCE_ONLY);

    // slicing(itemstack output, ingredient input, [o] energy)
    e.remove({ type: "enderio:slicing" });
    slicing("stick", ["apple", "bone", "apple", "rotten_flesh", "egg", "rotten_flesh"]);
    slicing(Item.of("stone", 15), [
        "3x #forge:glass",
        "stick",
        Ingredient.of("#forge:ingots"),
        Item.of("stone", 15).withChance(0.5),
        "3x #forge:ingots/iron",
        "apple",
    ]).energy(1337);

    // soulbinding(itemstack output, ingredient input, [o] energy, [o] exp, [o] entity type, [o] mob category, [o] soul data)
    e.remove({ type: "enderio:soul_binding" });
    soul_binding("stick", "apple");
    soul_binding("potato", "carrot", 5555, 3);
    soul_binding("stone", "stick").energy(1337).mobCategory(MobCategory.AXOLOTLS);
    soul_binding("bread", "white_wool").entityType("minecraft:zombie");

    // tank(item output, ingredient input, fluid, [o] boolean emptying)
    e.remove({ type: "enderio:tank" });
    tank("stick", "apple", "water");
    tank("potato", "carrot", Fluid.of("lava", 5000), true);
    tank("stone", "stick", "water").emptying();
});
```
