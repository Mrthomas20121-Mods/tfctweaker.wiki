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
**The Knapping Type need to be registered before you add the recipe! I suggest putting it at the top of the script after the imports.**
## How do you add the textures for the knapping?
Make sure you have the Resource Loader mod.
put the textures in : `assets/tfctweaker/textures/gui/knappingName_button.png` and `assets/tfctweaker/textures/gui/knappingName_button_disabled.png` where knappinName is the knapping name.