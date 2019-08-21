## Adding a DurationSlot
`DurationSlot Assembly::setDurationSlot(int x, int y)`
* x,y - Position of the slot.

## Texture
`SelectionSlot::setTexture(int x, int y, GaugeDirection direction)`  
`SelectionSlot::setTexture(String texture, int x, int y, GaugeDirection direction)`
* texture - The resource location of the texture to use for this gauge
* x,y - The position of the gauge to use on the supplied texture. This automatically multiplies by 18, so an x,y of 0,1 is equivalent to pixel position 0,18 on the sheet.
* direction - The direction in which the gauge will fill.

This method sets the texture of the gauge displayed by this slot. The default texture is "requious:textures/gui/assembly_gauges.png".