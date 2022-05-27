# What are Addons?
Addons are the primary way to organize items in CustomItemAPI. Each addon is its own category in the Item Browser. 

![Item Browser Example](https://i.imgur.com/SOJ4TKU.png)

The intention is for each plugin using CustomItemAPI to have one addon registered, but you can register multiple or none at all if preferred.

# Creating an Addon

Addons are made up of three different components:
  - A Plugin object
  - An Addon id
  - An Addon Icon

A plugin object is just the class you start your plugin in.

An Addon id is, as the name suggests, the id that links to your addon. This can be anything, but try to make it easy to remember as it is one way other plugins will interact with your addon.

An Addon icon is the item that displays in the Item Browser, as seen in the earlier image.


You create and register the addon like so:
```Java
@Override
public void onEnable() {
	Addon addon = new Addon(this, "betterfish", Material.COD);
	CustomItemAPI.getAddonManager.registerAddon(addon);
}
```

Instead of a Material, you can also use an ItemStack. This would allow you to use items with ItemMeta, such as player skulls or CustomModelData.

```Java
@Override
public void onEnable() {
	Addon addon = new Addon(this, "betterfish", new ItemStack(Material.COD));
	CustomItemAPI.getAddonManager.registerAddon(addon);
}
```

# Interacting with Addons
There are a few different methods you can use to interact with Addons, both through the object itself and the AddonManager.

Getting an Addon's attributes:
```Java
ItemStack icon = addon.getIcon();
String id = addon.getId();
```

Getting all CustomItems registered with an Addon:
```Java
List<CustomItem> customItems = addon.getItems();
```

Registering a CustomItem to an Addon:
```Java
CustomItem customItem = ...;
addon.registerItem(customItem);
```

Getting an Addon from its id:
```Java
Addon addon = CustomItemAPI.getAddonManager().getAddon("betterfish");
```

Getting a Map of all Addons:
```Java
Map<String, Addon> addons = CustomItemAPI.getAddonManager().getAddons();
```