## Getting a base defined SlotVisual

A simple empty slot, like an item slot:  
`SlotVisual mods.requious.SlotVisual.itemSlot()`  
A slot with red ticks, like a tank slot:  
`SlotVisual mods.requious.SlotVisual.fluidSlot()`  
A red energy gauge that fills vertically, like an RF gauge:  
`SlotVisual mods.requious.SlotVisual.energySlot()`  
A blue circle with a white 'i' like in JEI's information recipe handler:  
`SlotVisual mods.requious.SlotVisual.infoSlot()`  
An empty slot with a red selection mark appearing if this slot is selected, like in Buildcraft's Assembly Table:  
`SlotVisual mods.requious.SlotVisual.selectionSlot()`  
The next 4 are gauges that look like arrows and fill in the direction of the arrow:  
`SlotVisual mods.requious.SlotVisual.arrowRight()`  
`SlotVisual mods.requious.SlotVisual.arrowDown()`  
`SlotVisual mods.requious.SlotVisual.arrowLeft()`  
`SlotVisual mods.requious.SlotVisual.arrowUp()`  

## Creating a simple SlotVisual

`SlotVisual mods.requious.SlotVisual.createSimple(String texture, int x, int y)`  
* texture - The resource location of the texture to use for this gauge
* x,y - The position of the cell to use on the supplied texture. This automatically multiplies by 18, so an x,y of 0,1 is equivalent to pixel position 0,18 on the sheet.

## Creating a simple gauge SlotVisual

`SlotVisual mods.requious.SlotVisual.createGauge(String texture, int x1, int y1, int x2, int y2, GaugeDirectionCT direction, boolean inverse, @Optional int width, @Optional int height, @Optional int[] rgb)`  
* texture - The resource location of the texture to use for this gauge
* x1,y1 - The background portion of the gauge, must be the top-left if using width/height
* x2,y2 - The filling portion of the gauge, must be the top-left if using width/height, will be overlaid the background portion
* direction - The direction in which to fill the gauge
* inverse - Whether to invert the fill, meaning that by setting this true, the gauge will *visually empty* as the fill increases
* width, height - (Defaults to 1) The size of this gauge, in cells
* rgb - An rgba or rgb color to tint this gauge with. (for example [255,64,16] or [255,255,255,128])

## Creating a complex SlotVisual

`SlotVisual mods.requious.SlotVisual.create(int width, int height)`  
* width, height - The size of this SlotVisual, in cells

`SlotVisual::addPart(String texture, int x, int y, @Optional int[] rgb)`  
Adds a static part to the slot visual.
* texture - The resource location of the texture to use for this part
* x,y - The position of the cell to use on the supplied texture.
* rgb - An rgba or rgb color to tint this part with.

`SlotVisual::addDirectional(String texture, int x, int y, GaugeDirectionCT direction, boolean inverse, @Optional int[] rgb)`  
Adds a directional part to the slot visual. This part will fill in the direction specified, just like a simple gauge, but multiple parts that fill in different directions can easily be supplied.  
* texture - The resource location of the texture to use for this part
* x,y - The position of the cell to use on the supplied texture.
* direction - The direction in which to fill the part.
* inverse - Whether to invert the fill, meaning that by setting this true, the gauge will *visually empty* as the fill increases.
* rgb - An rgba or rgb color to tint this part with.
