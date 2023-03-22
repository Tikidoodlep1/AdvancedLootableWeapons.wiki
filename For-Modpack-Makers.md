# This is not released yet and still in the works for the next update!!  
  
# Modifying Advanced Lootable Weapons
While much of the mod can be managed through the config file, there are certain aspects that can only be changed with the addition of crafting recipes for existing containers or the modification of crafting recipes for containers. This section will be about the JSON format of ALW recipes, as well as how to change or add recipes to any existing crafting container(This excludes the forge, as it's not used for crafting). 

**_IMPORTANT NOTE:_** Alw refactored code to use JSON recipes for ALL containers in version 1.1.0-1.12.2 and any version prior will not work with the following information.

The current JSON format for making any hot tool head recipes is as follows:  

	{
		"type": "advancedlootableweapons:forge_tool_head",
	
		"button": "dagger",
		"ingredients":
		[
			{
				"item": "advancedlootableweapons:hot_tool_head",
				"data": 32767
			},
			{
				"slot": "metal"
			}
		],
		"exp": 2,
  
  		"result": {
    		"item": "advancedlootableweapons:dagger_hot_tool_head",
    		"data": 0
  		}
    }  

Let's address all of the above fields:  
- "type": This is as normal with JSON recipes, but the recipe type needs to be set to "advancedlootableweapons:forge_tool_head" so the game knows that we're trying to make a hot tool head!  
- "button": This should be labeled with the button name you're trying to use. For example, in the above recipe we're trying to make a base hot tool head into a dagger hot tool head. We have to set the button field to dagger otherwise the talwar button might output a dagger hot tool head, since they would have a matching recipe otherwise.  
- "ingredients": This follows as standard for any shapeless recipe with one exception. You can sub "slot": "metal" for any ingredient place and it means any accepted metal for the forge. This is used because we might not know what material a part is made out of, so that check will be done internally if this is used. Alternatively, you can use "slot": "empty" to leave an empty ingredient in place of something for a slot.
- "exp": This is a number that represents how many exp **_points_** the player should get for making this recipe. This is not levels.
- "result": This is a standard result field, and should be used as per any shapeless recipe result.