The ItemBuilder class is a tool to easily create ItemStacks with a lot of item meta.

# Creating the ItemBuilder
To first create the ItemBuilder we need a starting object, similar to how you would start a normal ItemStack. This can either be a Material or an existing ItemStack. If using a Material, you can also set the amount in the constructor.

Just a Material:
```Java
ItemBuilder builder = new ItemBuilder(Material.STICK);
```

Material and amount:
```Java
ItemBuilder builder = new ItemBuilder(Material.STICK, 2);
```

Existing ItemStack:
```Java
ItemStack stick = new ItemStack(Material.STICK);
ItemBuilder builder = new ItemBuilder(stick);
```

# Adding ItemMeta
The ItemBuilder class has many methods for adding various types of ItemMeta to the ItemStack. Here are a few of the options.

## Custom Model Data
Custom Model Data was added in Minecraft 1.14, and allows items of the same type to have different textures through the use of a resource pack.
You can set the Custom Model Data of the ItemStack with this method:
```Java
builder.setCustomModelData(3); // Sets the Custom Model Data to "3"
```

## Display Name
The display name is the item's label. You can change this, and even add colors, through this method:
```Java
builder.setDisplayName("&cRed Item Name");
```

## Lore
Lore is the text beneath the item's name. This class contains multiple utilities for dealing with lore, all automatically translate color codes.

This method allows you to add a single line of lore to the item:
```Java
builder.addLore("One line of lore")
```

You can also add multiple lines add once by adding a List instead:
```Java
List<String> lore = Arrays.asList("Multiple lines", "of lore");
builder.addLore(lore);
```

You can also completely replace the lore with this method:
```Java
List<String> lore = Arrays.asList("Replacement", "Lore");
builder.setLore(lore);
```

## Persistent Data
Persistent Data allows you to permanently store information about an item inside the ItemStack. In CustomItemAPI this is used to store the id of a custom item so that it can be interacted with. PersistentData has two attributes, a key, and a value. The key is always a string, while the value could be several things. ItemBuilder currently supports two types of PersistentData, Strings and Integers.

An example using strings:
```Java
builder.setPersistentData("owner", "Notch");
```

An example using integers:
```Java
builder.setPersistentData("anvil-uses", 3);
```

## Unbreakable
Setting an item as unbreakable disables durability and hides the durability bar. You can enable or disable it like this:
```Java
builder.setUnbreakable(true); // Makes an item unbreakable.
builder.setUnbreakable(false); // Makes the item breakable again.
```

# Creating the ItemStack
Once you have finished adding/modifying all the item meta, you can create the ItemStack. This is done by calling the build() method:
```Java
ItemStack item = builder.build();
```