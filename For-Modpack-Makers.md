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
- `addArmorBindingRecipe(String name, String group, String button, IItemStack output, IIngredient[] inputs, String block)`
 > Parameters:
 > - String name: This is just the name of the recipe for the registry. This can be anything, but generally should make sense. Name needs to be unique to the recipe.
 > - String group: This is the recipe group. That means for things like Carpet, where the different colors appear in the Minecraft recipe book and cycle, the group will cycle through all recipes in each group.
 > - String button: This needs to be a button in an Anvil's GUI. The default buttons are `"dagger"`, `"kabutowari"`, `"talwar"`, `"rapier"`, `"mace"`, `"cleaver"`, `"staff"`, `"longsword"`, `"kodachi"`, `"nodachi"`, `"battleaxe"`, `"zweihander"`, `"sabre"`, `" makhaira"`, `"spear"`, `"chain"`, `"armor plate"`, `"handle"`, and `"forge weapon"`.
 > - IItemStack output: This is the IItemStack that the recipe makes.
 > - IIngredient input: These are the IIngredients that are the inputs. The Anvil GUI only has 2 inputs. Any more and there will be an error.
 > - String block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.
 >
 > - Recipe usage: Use this recipe if you want to bind an ItemUnboundArmor with an ItemArmorBinding. This recipe transfers the binding used and the extra durability from the binding. For this to work properly, the result must be an ArmorBonusesBase and one of the inputs must be an ItemArmorBinding.