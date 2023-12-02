# Modifying Advanced Lootable Weapons
While much of the mod can be managed through the config file, there are certain aspects that can only be changed with external tools like ContentTweaker or CraftTweaker.
Luckily for you, ALW natively supports CraftTweaker compatibility! If you're on team ContentTweaker, don't fret. ALT has you covered!

Here is everything available to you for ContentTweaker:

***

## Imports
* `mods.advancedlootableweapons.AlwTweaker`
 > This import gives you access to the tiki.advancedlootableweapons.compat.crafttweaker.ZenDynamicAlwResources class. This import can _only_ be used for CraftTweaker.
- `mods.advancedlootabletweaker.AlwContentTweaker`
 > This import gives you access to the tiki.advancedlootabletweaker.compat.contenttweaker.DynamicAltResources class. This import can _only_ be used for ContentTweaker.

## Recipes
 - Many recipes have overlapping parameters like `String name`, `String group`, or `IItemStack output`. Here are some of the commonly used parameters and descriptions.
> - String name: This is just the name of the recipe for the registry. This can be anything, but generally should make sense. Name needs to be unique to the recipe.
> - String group: This is the recipe group. That means for things like Carpet, where the different colors appear in the Minecraft recipe book and cycle, the group will cycle through all recipes in each group.
> - String button: This needs to be a button in an Anvil's GUI. These are only used for forging recipes, and can be ContentTweaker-made buttons too. The default buttons are `"dagger"`, `"kabutowari"`, `"talwar"`, `"rapier"`, `"mace"`, `"cleaver"`, `"staff"`, `"longsword"`, `"kodachi"`, `"nodachi"`, `"battleaxe"`, `"zweihander"`, `"sabre"`, `"makhaira"`, `"spear"`, `"chain"`, `"armor plate"`, `"handle"`, and `"forge weapon"`.
> - IItemStack output: This is the IItemStack that the recipe makes.
> - IIngredient input: These are the IIngredients that are the inputs. Each recipe will say how many inputs there should be. Any more and there will be an error.

- `addArmorBindingRecipe(String name, String group, String button, IItemStack output, IIngredient[] inputs, String block)`
> Parameters:
> - Has room for 2 inputs.
> - String block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.
>
> - Recipe usage: Use this recipe if you want to bind an `ItemUnboundArmor` with an `ItemArmorBinding`. This recipe transfers the binding used and the extra durability from the binding. For this to work properly, the result must be an `ArmorBonusesBase` and one of the inputs must be an `ItemArmorBinding`.

- `addToolHeadRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - int exp: This is the amount of exp POINTS that the player gets from the recipe, not levels.
> - Has room for 2 inputs.
> - String block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.
>
> - Recipe usage: Use this recipe if you want to make an `ItemHotToolHead`. This recipe automatically checks that the NBT values of "Material" matches on both items or that "Material" matches to an item in the other slot. This recipe also uses durability (representing heat) to add extra durability and damage to the output.

- `addToolRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - int exp: This is the amount of exp POINTS that the player gets from the recipe, not levels.
> - Has room for 2 inputs.
> - String block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.
>
> - Recipe usage: Use this recipe if you want to make a tool from AdvancedLootableWeapons. Much like the `addToolHeadRecipe`, the recipe checks materials and adds durability and extra damage based on any input `ItemHotToolHead`s durability. Note that this recipe type will error if the output is not a tool or weapon from AdvancedLootableWeapons.

- `addArmorPlateRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - int exp: This is the amount of exp POINTS that the player gets from the recipe, not levels.
> - Has room for 2 inputs.
> - String block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.
>
> - Recipe usage: Use this recipe if you want to make an `ItemArmorPlate`. The recipe matches materials, and transfers durability NBT from hot tool heads in the inputs.