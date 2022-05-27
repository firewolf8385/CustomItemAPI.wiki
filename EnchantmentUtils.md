In order to move the enchantments lore from the top to the middle, we needed a few utilities that are now contained in the EnchantmentUtils class.

## hasLevel(Enchantment enchantment)
One of these utilities is the hasLevel() method, which returns a boolean. This checks if an enchantment can have more than 1 level, to avoid adding roman numerals where they do not belong. If the enchantment only has 1 level, it returns false.
```Java
Enchantment silkTouch = ...;
boolean multipleLevels = EnchantmentUtils.hasLevel(silkTouch);
System.out.print(multipleLevels); // Outputs "false".
```

## enchantmentToString(Enchantment enchantment)
This method turns the Enchantment enum to the name the client sees. Due to Bukkit limitations this only displays in English.
```Java
Enchantment silkTouch = ...;
String name = EnchantmentUtils.enchantmentToString(silkTouch);
System.out.print(name); // Outputs "Silk Touch".
```

## IntegerToRomanNumeral(int integer)
This method turns an integer into it's roman numeral form.
```Java
String romanNumeral = EnchantmentUtils.IntegerToRomanNumeral(5);
System.out.print(romanNumeral); // Outputs "V"
```