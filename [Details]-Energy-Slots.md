## Adding an EnergySlot
`EnergySlot Assembly::setEnergySlot(int x, int y, ComponentFace face, int capacity)`
* x,y - Position of the slot.
* face - Which side of the machine accesses this slot.
* capacity - How many FE fit into the slot.

### Setting Access
`EnergySlot::setAccess(boolean input, boolean output)`
* input - Whether this slot can be inserted into.
* output - Whether this slot can be extracted from.

This method affects how the slot reacts to piping (cabling?) energy in or out. Recipe movements should be unaffected.

### Allowing Batteries
`EnergySlot::allowBattery(boolean input, boolean output, boolean drops)`
* input - Whether a player can put energy containers into this slot.
* output - Whether a player can take energy containers from this slot.
* drops - Whether the energy container drops when the machine is broken.

This method only affects interactions by the player in a gui. Currently doesn't do much more than let you put batteries in, but in the future, this will work as a charging/discharging slot.

### Unit
`EnergySlot::setUnit(String unit)`
* unit - The unit that will be displayed in this slot's tooltip.

The lang key for units is always "requious.unit.[unit]". See the lang file for how to format your unit text. The default unit is "fe".

### Power Loss
`EnergySlot::setPowerLoss(float loss)`
* loss - How much energy is lost every tick. 

Setting this lower than 1 will apply 1 FE loss every x ticks, ex: 0.4 will apply roughly every third tick.

### Overfill
`EnergySlot::allowOverfill()`

This method sets a slot to be overfillable. This determines that if the slot is empty, the capacity of the slot will be completely ignored on the first insertion. For example, a slot with 1000 FE capacity can have 8000 FE inserted *only on the first insertion*. This is useful for output slots from recipes.

### Texture
`EnergySlot::setTexture(int x, int y, GaugeDirection direction)`
`EnergySlot::setTexture(String texture, int x, int y, GaugeDirection direction)`
* texture - The resource location of the texture to use for this gauge
* x,y - The position of the gauge to use on the supplied texture. This automatically multiplies by 18, so an x,y of 0,1 is equivalent to pixel position 0,18 on the sheet.
* direction - The direction in which the gauge will fill.

This method sets the texture of the gauge displayed by this slot. The default texture is "requious:textures/gui/assembly_gauges.png".

### Auto-Output
`EnergySlot::pushEnergy(int size)`
* size - How much energy is pushed per tick

This method sets a slot to automatically output to batteries connected on its face.
