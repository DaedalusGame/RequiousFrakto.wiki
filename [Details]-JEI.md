## Adding a recipe to JEI
`Assembly::addJEIRecipe(AssemblyRecipe recipe)`
* recipe - The recipe to add.

All recipes added to JEI will have their recipe function evaluated. The container will not be filled with any marked inputs! The container will however be tagged as being evaluated by JEI, which you can check for and adjust the output of a recipe. Alternatively you can simply add a custom jei version of a complex recipe if you think it won't work.

## Adding a catalyst
`Assembly::addJEICatalyst(IItemStack catalyst)`
* catalyst - The itemstack to add as a catalyst.

Catalysts are the itemstacks that are displayed as the JEI category icon and to the left of the currently selected recipe category. They represent all machines that can perform this recipe.

## Item Slots
`Assembly::setJEIItemSlot(int x, int y, String group, {optional} SlotVisual visual)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.
* visual - An optional visual to render on this slot.

See [Item Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Item-Slots)

## Fluid Slots
`Assembly::setJEIFluidSlot(int x, int y, String group)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.

See [Fluid Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Fluid-Slots)

## Energy Slots
`Assembly::setJEIEnergySlot(int x, int y, String group, {optional} String unit)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.
* unit - The unit to use for this slot's tooltip. By default, this is "none".

See [Energy Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Energy-Slots)

## Laser Slots
`Assembly::setJEILaserSlot(int x, int y, String group)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.

See [Laser Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Laser-Slots)

## Selection Slots
`Assembly::setJEISelectionSlot(int x, int y, String group, {optional} SlotVisual visual)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.
* visual - An optional visual to render on this slot.

See [Selection Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Selection-Slots)

## Duration Slots
`Assembly::setJEIDurationSlot(int x, int y, String group, SlotVisual visual)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.
* visual - A visual to render on this slot.

See [Duration Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Duration-Slots)

## Decorations
`Assembly::setJEIDecoration(int x, int y, String group, SlotVisual visual)`
* x,y - Position of the slot in JEI.
* group - The group of the requirement/result that this slot should be populated with.
* visual - A visual to render on this slot.