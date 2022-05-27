Currently CustomItemAPI only supports one type of Crafting Recipe. In the future we intend to expand upon this to all recipe types.
# Crafting Table Recipes
## Shaped Recipes
Shaped Recipes support both custom items and vanilla items through the use of the ShapedRecipeBuilder. ShapedRecipeBuilder is a builder for the ShapedRecipe object in Bukkit, with a few additions to support custom items. As a result, it is very similar to how you would create a normal Shaped Recipe.

First create a ShapedRecipeBuilder object with the item you are making a recipe for.
```Java
CustomItem customItem = ...;
ShapedRecipeBuilder recipe = new ShapedRecipeBuilder(customItem.toItemStack());
```

Next you can modify the "shape" of the shaped recipe. This is the same as creating a normal Shaped Recipe, where each row is represented by 3 characters. This is the default layout.

![Crafting Table Example of a Shape](https://i.imgur.com/m8J69Zg.png)

If you want to change the default shape, you can do so like this:
```Java
recipe.setShape(" R ", " R ", " S ");
```

Now you can add your materials. This is done through the addMaterial() method, which takes two parameters. The first is the character that represents the material in the shape, and the second is the material. The material could be either the string id of the material (both vanilla and custom), the material enum, or the custom item object. Here's some examples of each:

String id:
```Java
recipe.addMaterial('R', "ruby");
```

Material Enum
```Java
recipe.addMaterial('S', Material.STICK);
```

Custom Item Object:
```Java
CustomItem customItem = ...;
recipe.addMaterial('R', customItem);
```

Finally, call the build() method to finish the recipe and register it with the server.
```Java
recipe.build();
```

Here is a combined example:
```Java
CustomItem customItem = ...;
ShapedRecipeBuilder recipe = new ShapedRecipeBuilder(customItem.toItemStack())
	.setShape(" R ", " R ", " S ")
	.addMaterial('R', "ruby")
	.addMaterial('S', Material.STICK)
	.build();
```