## Creating a recipe
`AssemblyRecipe mods.requious.AssemblyRecipe.create(function(container) { ... })`

## Requirements

Requirements are an ordered list, meaning they will be evaluated in the order they were added to the recipe.
This is important if you are creating a recipe with a duration or a selection.  
If you put the selection before any other requirements, the associated selection list will always show the icon.  
If you put the selection after other requirements, the icon will only show after those requirements are fulfilled.  
Duration should always be the last requirement to check.  
All requirements can only take from one slot, so if you have 10 items in one slot and 10 in another slot, it won't fulfill a 20 item requirement.

### Items
`AssemblyRecipe::requireItem(String group, IIngredient ingredient)`  
`AssemblyRecipe::requireItem(String group, IIngredient ingredient, int min, int max)`
* group - Which group to require the item from.
* ingredient - The item to extract.
* min - How many items to extract at least.
* max - How many items to extract at most.

Per default, min and max are equal to the size of the ingredient. You can mark (see CraftTweaker documentation) the ingredient to have it available on the container.

### Fluids
`AssemblyRecipe::requireFluid(String group, ILiquidStack ingredient)`  
`AssemblyRecipe::requireFluid(String group, ILiquidStack ingredient, int min, int max)`
* group - Which group to require the fluid from.
* ingredient - The fluid to extract.
* min - How many mb of fluid to extract at least.
* max - How many mb of fluid to extract at most.

Per default, min and max are equal to the size of the fluidstack. You can mark (see CraftTweaker documentation) the fluidstack to have it available on the container.

### Energy
`AssemblyRecipe::requireEnergy(String group, int energy, String mark)`  
`AssemblyRecipe::requireEnergy(String group, int min, int max, String mark)`  
* group - Which group to require energy from.
* energy - How much energy to extract.
* min - How much energy to extract at least.
* max - How much energy to extract at most.
* {optional} mark - setting this will make the amount of energy extracted available on the container.

### Laser
`AssemblyRecipe::requireLaser(String group, int energy, String mark, SlotVisual slotVisual)`  
`AssemblyRecipe::requireLaser(String group, String type, int energy, String mark, SlotVisual slotVisual)`  
* group - Which group to require laser power from.
* type - Which type of laser to require
* energy - How much laser energy to require atleast
* {optional} mark - Setting this will make the amount of laser energy available on the container.
* {optional} slotVisual - The visual rendered in JEI for this laser requirement

Marking Laser requirements will give you all power currently flowing into the machine, not just the energy you actually required.

### Selection
`AssemblyRecipe::requireSelection(String group, IItemStack stack, boolean reset)` 
* group - Which group to require the selection from. Note that this refers to regular group, not selectionGroup.
* stack - The icon to render in the selectionGroup.
* reset - Whether finishing the recipe resets the selection.

### Duration
`AssemblyRecipe::requireDuration(String group, int duration)`
* group - Which group to require the duration from. This does require a duration slot, yes.
* duration - Duration this recipe should take, in ticks.

You can have multiple of these per recipe and running the recipe will fill one duration slot at a time.

### Sub Processing
`AssemblyRecipe::setSubProcess(String processGroup)`
* processGroup - Which process group this recipe will run in.

Sometimes you might want to run multiple recipes per tick. A machine can run one recipe per processGroup.

## Container
`mods.requious.RecipeContainer`  

Recipe containers are used to exchange data between the machine and the recipe function. You can use the container to get marked ingredients and to post outputs.

### JEI
`boolean RecipeContainer::jei`
`boolean RecipeContainer::isJEI()`

You can use this property to check whether this recipe function is running in JEI. When a recipe function is run by JEI, you cannot receive any marks. You can use this to do alternate recipe calculation for display in JEI.

### Marks
`IItemStack RecipeContainer::getItem(String mark)`
`ILiquidStack RecipeContainer::getFluid(String mark)`
`int RecipeContainer::getEnergy(String mark)`

You can use these functions to retrieve previously marked ingredients. For example, you can create a recipe that accepts any oreIron with a mark "ironOre", and when queried with `container.getItem("ironOre")` you will receive the specific ore stack that was matched.

### Items
`RecipeContainer::addItemOutput(String group, IItemStack item)`  
`RecipeContainer::addItemOutput(String group, IItemStack item, int minInsert)`  
* group - Which group to output the item to.
* item - The item to output.
* minInsert - How many items must actually be inserted for the recipe to succeed.

### Fluids
`RecipeContainer::addFluidOutput(String group, ILiquidStack fluid)`  
`RecipeContainer::addFluidOutput(String group, ILiquidStack fluid, int minInsert)`  
* group - Which group to output the fluid to.
* fluid - The fluid to output.
* minInsert - How many mb of fluid must actually be inserted for the recipe to succeed.

### Energy
`RecipeContainer::addEnergyOutput(String group, int energy)`  
`RecipeContainer::addEnergyOutput(String group, int energy, int minInsert)`
* group - Which group to output the energy to.
* energy - Energy to output.
* minInsert - How much energy must actually be inserted for the recipe to succeed.

### Laser
`RecipeContainer::addLaserOutput(String group, String type, int energy, LaserVisual visual, SlotVisual slotVisual)`  
* group - Which group to output the laser to.
* type - Type of laser to output.
* energy - Energy to output.
* visual - The visual used for the laser rendered in world.
* {optional} slotVisual - the visual used for the laser in JEI.

## Adding the recipe to a machine
`Assembly::addRecipe(AssemblyRecipe recipe)`  

This will add the recipe to the machine. You can add one recipe to any number of machines.

`Assembly::addJEIRecipe(AssemblyRecipe recipe)`  

This will add the recipe to the machine's JEI handler. You can only add a recipe to one machine's JEI handler!
