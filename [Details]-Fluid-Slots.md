## Adding an FluidSlot
`FluidSlot Assembly::setFluidSlot(int x, int y, ComponentFace face, int capacity)`
* x,y - Position of the slot.
* face - Which side of the machine accesses this slot.
* capacity - How many mb of fluid fit into the slot.

### Setting Access
`FluidSlot::setAccess(boolean input, boolean output)`
* input - Whether this slot can be inserted into.
* output - Whether this slot can be extracted from.

This method affects how the slot reacts to piping fluids in or out. Recipe movements should be unaffected.

### Setting Hand Access
`FluidSlot::setHandAccess(boolean input, boolean output, boolean drops)`
* input - Whether a player can put fluid containers into this slot.
* output - Whether a player can take fluid containers from this slot.
* drops - Whether the fluid container drops when the machine is broken.

This method only affects interactions by the player in a gui. Currently doesn't do much more than let you put fluid containers in, but in the future, this will allow filling/emptying the slot like GTCE machines.

### Overfill
`FluidSlot::allowOverfill()`

This method sets a slot to be overfillable. This determines that if the slot is empty, the capacity of the slot will be completely ignored on the first insertion. For example, a slot with 1000 mb capacity can have 8000 mb inserted *only on the first insertion*. This is useful for output slots from recipes.

### Auto-Output
`FluidSlot::pushFluid(int size)`
* size - How much fluid is pushed per tick

This method sets a slot to automatically output to tanks connected on its face.
