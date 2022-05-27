This class is a collection of various chat-related utilities to make handling text easier.

## chat(CommandSender sender, String message)
This method sends a chat message to a command sender (can be either a player or console). It will automatically translate color codes, both legacy and hex (in the format &#XXXXXX).
```Java
Player player = ...;
ChatUtils.chat(player, "&cThis &6is &#FFFFFFa &acolorful &9message!")
```

## centeredChat(CommandSender sender, String message)
This method is the same as the previous, except the message will be centered on the player's screen. Note that this only applies to default font and default chat settings, as those are limitations by Minecraft. This method also translates color codes.
```Java
Player player = ...;
ChatUtils.centeredChat(player, "This  is a centered chat message!");
```

## translate(String message)
This method translates a string into it's colorful version, both from legacy color codes (&x) and hex color codes (&#XXXXXX).
```Java
String translatedMessage = ChatUtils.translate("&cThis &6also &euses &amany &9colors");
```