## How do you create a custom Knapping?
first, you register a new Knapping type 
```zs
import mods.tfctweaker.knapping;
// name is the knapping name, amountToConsume is how much item will it consume, consumeAfterComplete, IIteStack... is the items that perform the knapping.
// knapping.registerType(String name, int amountToConsume, boolean consumeAfterComplete, IItemStack... items);
knapping.registerType("rotten_flesh", 1, false, <minecraft:rotten_flesh>, <minecraft:bone>);
```
then you add Recipes using the following method
```zs
// knapping.addRecipe(String registryName, String knappingName, IItemStack output, boolean outputSlotRequired, String... pattern);
knapping.addRecipe("test", "rotten_flesh", <minecraft:leather>, true, " XXX ", "XXXXX", "XXXXX", "XXXXX", " XXX ");
```