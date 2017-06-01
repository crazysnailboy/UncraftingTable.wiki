**Adding and Blocking Recipes**

[Adding Recipes](#adding-recipes)

[Blocking Recipes](#blocking-recipes)

**Blocking and Removing Items and Ingredients**

[Blocking Items](#blocking-items)

[Blocking Ingredients](#blocking-ingredients)

[Removing Ingredients](#removing-ingredients)



### Adding and Blocking Recipes

#### Adding Recipes

You can add recipes for use with the Uncrafting Table which allow for the uncrafting of items which cannot be craftable.

Adding a recipe using CraftTweaker is very similar to adding a normal crafting recipe. There are functions for shaped and shapeless recipes, which use the same parameters as CraftTweaker uses for crafting recipes.

```
mods.UncraftingTable.recipes.addShaped(recipe output, recipe contents);
mods.UncraftingTable.recipes.addShapeless(recipe output, recipe contents);
```
Here is an example recipe which uncrafts Iron Horse Armor into iron ingots and wool, using the recipe that was added in 13w16a and subsequently removed:

![Screenshot of Recipe](http://i.imgur.com/ZEbDsLz.png)

```
mods.UncraftingTable.recipes.addShaped(
	<minecraft:iron_horse_amor>,
	[
		[null,null,<minecraft:iron_ingot>],
		[<minecraft:iron_ingot>,<minecraft:wool>,<minecraft:iron_ingot>],
		[<minecraft:iron_ingot>,<minecraft:iron_ingot>,<minecraft:iron_ingot>]
	]
);
```
See the MineTweaker wiki for more information regarding [Shaped](http://minetweaker3.powerofbytes.com/wiki/Tutorial:Basic_Recipes) and [Shapeless](http://minetweaker3.powerofbytes.com/wiki/Tutorial:Basic_Recipes#Other_kinds_of_recipes) recipes.


#### Blocking Recipes

Blocking a recipe with prevent the Uncrafting Table from allowing a crafting recipe to be uncrafted. The methods take the same parameters as the addShaped and addShapeless methods:

```
mods.UncraftingTable.recipes.blockShaped(recipe output, recipe contents);
mods.UncraftingTable.recipes.blockShapeless(recipe output, recipe contents);
```


### Blocking and Removing Items and Ingredients

### Blocking Items

Blocking an item will prevent the Uncrafting Table from processing any recipes which result in the specified output item.

```
mods.UncraftingTable.items.blockUncrafting(recipe output);
```

Here is an example which prevents the uncrafting of Spawn Eggs:
```
mods.UncraftingTable.items.blockUncrafting(<minecraft:spawn_egg>);
```

#### Blocking Ingredients

Blocking an ingredient will prevent the Uncrafting Table from processing any recipes where the specified ingredient forms part of the recipe.

```
mods.UncraftingTable.items.blockIngredient(recipe ingredient);
```

Here is an example which prevents the uncrafting of any recipes containing cocoa beans:
```
mods.UncraftingTable.items.blockIngredient(<minecraft:dye:3>);
```

#### Removing Ingredients

Removing an ingredient will allow the Uncrafting Table to process the recipe, but will result in the specified ingredient being removed from the output result.

```
mods.UncraftingTable.items.removeIngredient(recipe ingredient);
```

Here is an example which removes the Nether Star from the Beacon recipe, returning only Glass and Obsidian:
```
mods.UncraftingTable.items.removeIngredient(<minecraft:nether_star>);
```