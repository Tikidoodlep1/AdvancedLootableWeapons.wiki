# Modifying Advanced Lootable Weapons
While much of the mod can be managed through the config file, there are certain aspects that can only be changed with external tools like ContentTweaker or CraftTweaker.
Luckily for you, ALW natively supports CraftTweaker compatibility! If you're on team ContentTweaker, don't fret. ALT has you covered!

# CraftTweaker Compatibility

## Imports
- `mods.advancedlootableweapons.AlwTweaker`
 > This import gives you access to the `tiki.advancedlootableweapons.compat.crafttweaker.ZenDynamicAlwResources` class. This import can _only_ be used for CraftTweaker.

## Recipes
 - Many recipes have overlapping parameters like `String name`, `String group`, or `IItemStack output`. Here are some of the commonly used parameters and descriptions.
> - name: This is just the name of the recipe for the registry. This can be anything, but generally should make sense. Name needs to be unique to the recipe.
> - group: This is the recipe group. That means for things like Carpet, where the different colors appear in the Minecraft recipe book and cycle, the group will cycle through all recipes in each group.
> - button: This needs to be a button in an Anvil's GUI. These are only used for forging recipes, and can be ContentTweaker-made buttons too. The default buttons are `"dagger"`, `"kabutowari"`, `"talwar"`, `"rapier"`, `"mace"`, `"cleaver"`, `"staff"`, `"longsword"`, `"kodachi"`, `"nodachi"`, `"battleaxe"`, `"zweihander"`, `"sabre"`, `"makhaira"`, `"spear"`, `"chain"`, `"armor plate"`, `"handle"`, and `"forge weapon"`.
> - IItemStack output: This is the IItemStack that the recipe makes.
> - IIngredient input: These are the IIngredients that are the inputs. Each recipe will say how many inputs there should be. Any more and there will be an error.
> - exp: This is the amount of exp POINTS that the player gets from the recipe, not levels.
> - block: This is optional, and can be left as `""`. This adds the ability to check a specific block when getting the recipe. If the blocks don't match, then it won't be made. Note that the block should be formatted like a ResourceLocation but in a string instead. Ex. "minecraft:anvil" for the vanilla anvil.

- `addArmorBindingRecipe(String name, String group, String button, IItemStack output, IIngredient[] inputs, String block)`
> Parameters:
> - Has room for 2 inputs.
>
> - Recipe usage: Use this recipe if you want to bind an `ItemUnboundArmor` with an `ItemArmorBinding`. This recipe transfers the binding used and the extra durability from the binding. For this to work properly, the result must be an `ArmorBonusesBase` and one of the inputs must be an `ItemArmorBinding`.

- `addToolHeadRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - Has room for 2 inputs.
>
> - Recipe usage: Use this recipe if you want to make an `ItemHotToolHead`. This recipe automatically checks that the NBT values of "Material" matches on both items or that "Material" matches to an item in the other slot. This recipe also uses durability (representing heat) to add extra durability and damage to the output.

- `addToolRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - Has room for 2 inputs.
>
> - Recipe usage: Use this recipe if you want to make a tool from AdvancedLootableWeapons. Much like the `addToolHeadRecipe`, the recipe checks materials and adds durability and extra damage based on any input `ItemHotToolHead`s durability. Note that this recipe type will error if the output is not a tool or weapon from AdvancedLootableWeapons.

- `addArmorPlateRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - Has room for 2 inputs.
>
> - Recipe usage: Use this recipe if you want to make an `ItemArmorPlate`. The recipe matches materials, and transfers durability NBT from hot tool heads in the inputs.

- `addChainLinkRecipe(String name, String group, IItemstack output, IIngredient[] inputs, IItemStack material)`
> - Has room for 9 inputs.
> - material: This should be the expected "material" NBT value (ItemStack) for the input items. The input items don't matter, but must contain a "material" NBT that has a serialized ItemStack as the value.
>
> - Recipe usage: Use this recipe to make an item that has material specific versions that should be separated into different recipes. As of ALW 1.4.0-1.12.2, this recipe type is only used to craft chain links from chain rings. Weapon recipes, even generated weapons that are made with the config, use a hard-coded system identical to this that isn't JSON based.

- `addGeneralForgingRecipe(String name, String button, int exp, IItemStack output, IIngredient[] inputs, String block)`
> - Has room for 2 inputs.
>
> - Recipe usage: Use this recipe if you want two regular items to craft into another regular item. There is no material or NBT checking here, and no NBT will be transferred to the output. This recipe behaves much like a shaped crafting recipe for the Anvil Forging container.

- `addTanningRackRecipe(String name, String group, IItemStack output, IIngredient[] inputs)`
> - Has room for 1 input.
>
> - Recipe usage: Use this recipe for processes that revolve around leather, since it uses the tanning rack. Each recipe takes 1200 ticks to process.

- `addMillRecipe(String name, String group, IItemStack output, IIngredient[] inputs)`
> - Has room for 1 input.
>
> - Recipe usage: Use this recipe for things that get crushed into more things, like rocks into pebbles. When the recipe is processed, there is a random chance to get 1 less or 2 more items per recipe.

- `addDrumRecipe(String name, String group, IItemStack output, IIngredient main, ILiquidStack fluid, IIngredient additive, int ticks)`
> - Drum recipes work a tad different than the other ALW recipes. The drum has 2 slots: main and additive, along with a fluid held in the clay drum block.
> - main: This is the main ingredient for the recipe, and each recipe can process a whole stack of the main ingredient at a time.
> - additive: This is the additive ingredient for the recipe, and are usually fluid-soluble resources like salt. Each recipe takes only 1 of these per whole stack of main.
> - fluid: This is the fluid that needs to be in the drum for the recipe to start.
> - ticks: This is the amount of ticks (20 ticks per second) that the recipe needs to complete. As of ALW 1.4.0-1.12.2, the pre-written drum recipes all take 500 ticks.
>
> - Recipe usage: Use this recipe for things that change over a period of time getting soaked. For example, you could add a pickle recipe with brine and cucumbers! I don't condone pickling pickles in a clay drum however. This recipe doesn't transfer any NBT.

- `addDrumQuenchingRecipe(String name, String group, IIngredient main, ILiquidStack fluid, int ticks, boolean needsClay)`
> - Drum recipes work a tad different than the other ALW recipes. The drum has 2 slots: main and additive, along with a fluid held in the clay drum block.
> - `main`: This is the main ingredient for the recipe, and should likely be an item like a weapon or hot tool head.
> - `fluid`: This is the fluid that needs to be in the drum for the recipe to start.
> - `ticks`: This is the amount of ticks (20 ticks per second) that the recipe needs to complete. As of ALW 1.4.0-1.12.2, the pre-written drum recipes all take 50 ticks by default.
> - `needsClay`: This is a true/false value that indicates if the `main` ingredient needs the NBT boolean `"clay"` to be true.
>
> - Recipe usage: Use this recipe for quenching things that needs quenching. This recipe passes the NBT boolean `"quenched"` as true to the output.

### Note on Removing Recipes
- I don't have a method to remove recipes from ALW - This can be achieved with the normal CraftTweaker methods! Check out their documentation on it [here](https://docs.blamejared.com/1.12/en/Vanilla/Recipes/Crafting/Recipes_Crafting_Table#remove-by-name). You can find the registry name of all of my recipes [here](https://github.com/Tikidoodlep1/AdvancedLootableWeapons/tree/1.12.2/src/main/resources/assets/advancedlootableweapons/recipes). The name you need to use is the name of the file you wish to remove.

## Helper Methods
- `setFuelListForBlock(IIngredient[] fuels, String block)`
> - fuels: This is the list of valid fuel items for the given forge. They must be usable for fuel in a furnace/must have a burn time.
> - block: This is the registry name of the block to set the fuels for. It should be the format "<mod_id>:<block_name>" Ex. "advancedlootableweapons:block_forge". _Note that this won't work because "advancedlootableweapons:block_forge" doesn't require fuel._
>
> - Function: This method sets the accepted fuels for a given Forge block, given it requires fuel. If no fuel is required, nothing will change.

- `setMaterialListForBlock(IIngredient[] stacks, String block)`
> - stacks: This is the list of valid material items for the given forge. This follows the same format listed earlier, where the "material" NBT value on a given `ItemHotToolHead` must match one of the items of the IIngredients given.
> - block: This is the registry name of the block to set the fuels for. It should be the format "<mod_id>:<block_name>" Ex. "advancedlootablweapons:block_forge".
>
> - Function: This method sets the accepted materials for a given Forge block.

- `addIgniterItem(IItemStack stack)`
> - stack: This `IItemStack` will be added to an OreDictionary category that allows it to be used to ignite a Forge.
>
> - Function: This adds an item that can ignite a Forge, given it requires ignition.

- `addIgniterUpgradeItem(IItemStack stack)`
> - stack: This `IItemStack` will be added to an OreDictionary category that allows it to be used to make a Forge no longer require ignition.
>
> - Function: This adds an item that can make a Forge no longer require ignition, given it required ignition.

# ContentTweaker Compatibility

## Imports
- `mods.advancedlootabletweaker.AlwContentTweaker` : to be changed to `mods.advancedlootableweapons.AlwContentTweaker` in version 1.4.1-1.12.2!
 > This import gives you access to the `tiki.advancedlootabletweaker.compat.contenttweaker.DynamicAltResources` class. This import can _only_ be used for ContentTweaker.
- `mods.advancedlootableweapons.ForgeRepresentation`
 > This import gives you access to the `tiki.advancedlootabletweaker.compat.contenttweaker.ForgeRepresentation` class. This is a BlockRepresentation identical to ContentTweakers regular BlockRepresentation, but with some helper methods for making forges.
- `mods.advancedlootableweapons.ForgingGuiRepresentation`
 > This import gives you access to the `tiki.advancedlootabletweaker.compat.contenttweaker.ForgingGuiRepresentation` class. This is a GUI representation that holds information like a `CTResourceLocation` for the GUI, the location of the slots in the GUI, and the buttons that should be added to the GUI.

## AlwContentTweaker
Using `mods.advancedlootabletweaker.AlwContentTweaker`, you have access to all of the following methods:
- `createForge(String name, boolean useOneSlot, boolean usesAdvancedForgeModel, boolean needsFuel, boolean needsIgnition)`
> - name: This is the name of the forge. **"contenttweaker":** is appended to the front of the name given.
> - boolean useOneSlot: True/False, should the forge use one slot. If it's false, the forge will use 3 slots.
> - boolean usesAdvancedForgeModel: True/False, should the forge look like the advanced forge. If false, the forge will default to the simple forge model. This can always be changed later once the Block Model and BlockState models are generated by ContentTweaker.
> - boolean needsFuel: True/False, should this forge be able to use fuel to sustain it's temperature.
> - boolean needsIgnition: True/False, does this forge need to be ignited (using the igniter and igniter upgrade ore dictionary entries, see above) to consume fuel.
>
> - Function: This creates and returns a new `ForgeRepresentation`. From there you can set all of the necessary fields and register it for the forge to be created. To set accepted material and fuel lists, see above. Use `"contenttweaker:<name>"` for the block field.

- `setGuiForAnvil(String block, CTResourceLocation GuiTexture, int[] inputs, int[] output)`
> - block: Like above, this is a string representation of a ResourceLocation for a block. Ex. `"minecraft:anvil"`.
> - GuiTexture: This is the CTResourceLocation that points to the location of your custom texture for the given anvil block.
> - inputs: These are the integer coordinates of the two input slots on your gui. There _cannot_ be more than two inputs, and this field should be formatted like [<x>, <y>, <x2>, <y2>] where x and y are the top left coordinates of the slot on your GUI. x2 and y2 should be the top left coordinates of the second input slot on your GUI.
> - output: Like inputs, this should be an integer array giving the coordinates for the single output slot on your GUI. There cannot be more than one output slot.
>
> - Function: This method returns a new `ForgingGuiRepresentation`. If you want extra buttons, keep this in a variable and add buttons to it from there.

- `setGuiForAnvil(String block)`
> - block: Like above, this is a string representation of a ResourceLocation for a block. Ex. `"minecraft:anvil"`.
>
> - Function: Identical to the method above this, but uses the base ALW texture and slot locations. This method returns a new `ForgingGuiRepresentation`. If you want extra buttons, keep this in a variable and add buttons to it from there.

- `getButtonPosByNameInDefaultGui(String button)`
> - button: This is the button name from the default ALW GUI. See the default button names at the top of this page.
>
> - Function: This method returns an integer array that contains 2 values. The x position and the y position of the passed button in the default ALW gui.

## ForgeRepresentation
Using `mods.advancedlootableweapons.ForgeRepresentation`, you have access to all of the following methods:

- `setBaseAlwCreativeTab()`
> - Function: This method sets the BlockRepresentation creative tab to the ALW blocks creative tab.

- `setBaseHeatingSpeed(float speed)`
> - speed: This is a floating point number (decimal number) that is a multiplier for the base heating speed of the forge. 1.0 is normal speed.
>
> - Function: This sets the base heating speed of the ForgeRepresentation, and the Forge once it's registered.

- `hasOneSlot()`
> - Function: Getter for if the forge uses one slot, passed to the ForgeRepresentation.

- `hasThreeSlot()`
> - Function: Getter for if the forge uses three slots, passed to the ForgeRepresentation.

- `useSimpleForgeModel()`
> - Function: Getter for if the forge uses the simple forge model, passed to the ForgeRepresentation.

- `useAdvancedForgeModel()`
> - Function: Getter for if the forge uses the advanced forge model, passed to the ForgeRepresentation.

- `usesFuel()`
> - Function: Getter for if the forge uses fuel, passed to the ForgeRepresentation.

- `needsIgnition()`
> - Function: Getter for if the forge needs ignition, passed to the ForgeRepresentation.

- `getGuiResourceLocation()`
> - Function: Getter for the forge GUI `CTResourceLocation` that was passed to the ForgeRepresenation.

- `register()`
> - Function: Registers the block with Minecraft. Only call once _everything_ is set to the ForgeRepresentation, as it will be unmodifiable after calling this.

## ForgingGuiRepresentation
Using `mods.advancedlootableweapons.ForgingGuiRepresentation`, you have access to all of the following methods:

- `getCTTextureLocation()`
> - Function: Getter for the `CTResourceLocation` passed to the ForgingGuiRepresentation.

- `addButton(String buttonName, @Nullable CTResourceLocation overlay, int defaultX, int defaultY, int overlayX, int overlayY)`
> - buttonName: This is the button name. The equivalent of "dagger" or "forge weapon" from the default ALW buttons. This will be displayed over the button.
> - @Nullable overlay: THIS FIELD CAN BE NULL. This is the CTResourceLocation that should be used for an overlay on the button added. If this is left null, it will use the default ALW overlay file.
> - defaultX: the default X position in the GUI that this should use. Currently, this value shouldn't matter and will only be used if an error of some sort happens.
> - defaultY: the default Y position in the GUI that this should use. Currently, this value shouldn't matter and will only be used if an error of some sort happens.
> - overlayX: the overlay X position to be used. The overlay is size 20x20 and this X position should be the left corner.
> - overlayY: the overlay Y position to be used. The overlay is size 20x20 and this Y position should be the top corner.
>
> - Function: This adds a new button to the GUI, with the given parameters.

- `addButton(String buttonName, int defaultX, int defaultY, int overlayX, int overlayY)`
> - buttonName: This is the button name. The equivalent of "dagger" or "forge weapon" from the default ALW buttons. This will be displayed over the button.
> - defaultX: the default X position in the GUI that this should use. Currently, this value shouldn't matter and will only be used if an error of some sort happens.
> - defaultY: the default Y position in the GUI that this should use. Currently, this value shouldn't matter and will only be used if an error of some sort happens.
> - overlayX: the overlay X position to be used. The overlay is size 20x20 and this X position should be the left corner.
> - overlayY: the overlay Y position to be used. The overlay is size 20x20 and this Y position should be the top corner.
>
> - Function: This adds a new button to the GUI, with the given parameters and the default ALW overlay file, as if `overlay` was left null in the above method.

- `addButton(String buttonName, @Nullable CTResourceLocation overlay, int overlayX, int overlayY)`
> - buttonName: This is the button name. The equivalent of "dagger" or "forge weapon" from the default ALW buttons. This will be displayed over the button.
> - @Nullable overlay: THIS FIELD CAN BE NULL. This is the CTResourceLocation that should be used for an overlay on the button added. If this is left null, it will use the default ALW overlay file.
> - overlayX: the overlay X position to be used. The overlay is size 20x20 and this X position should be the left corner.
> - overlayY: the overlay Y position to be used. The overlay is size 20x20 and this Y position should be the top corner.
>
> - Function: This adds a new button to the GUI, with the given parameters. `defaultX` and `defaultY` are set to 0.

- `addButton(String buttonName, int overlayX, int overlayY)`
> - buttonName: This is the button name. The equivalent of "dagger" or "forge weapon" from the default ALW buttons. This will be displayed over the button.
> - overlayX: the overlay X position to be used. The overlay is size 20x20 and this X position should be the left corner.
> - overlayY: the overlay Y position to be used. The overlay is size 20x20 and this Y position should be the top corner.
>
> - Function: This adds a new button to the GUI, with the given parameters and the default ALW overlay file, as if `overlay` was left null in the first addButton method. `defaultX` and `defaultY` are set to 0.

- `register()`
> - Function: This registers the GUI with ALW for use. After calling this, the `ForgingGuiRepresentation` will be unmodifiable.