## Foreword
Lasers are a special type of power system in Requious. 

* They can have an energy amount and an energy type defined. 
* Receivers can filter which energy types they accept. 
* Lasers function wirelessly and target a certain area that can be defined. 
* Blocks do not interfere with laser transfer. 
* Multiple lasers focused on the same receiver will be combined together into one power value. 
* Lasers are face sensitive: A receiver on the north face of a machine can only receive from laser slots pointing anywhere but north.

## Adding an LaserSlot
`LaserSlot Assembly::setLaserSlot(int x, int y, ComponentFace face)`
* x,y - Position of the slot.
* face - Which side of the machine accesses this slot.

### Setting Access
`LaserSlot::setAccess(boolean input, boolean output)`
* input - Whether this slot can be inserted into.
* output - Whether this slot can be extracted from.

### Adding Laser Types
`LaserSlot::setType(String type)`
* type - The type to add.

This limits which laser types are accepted by this slot.

### Limiting Laser Power
`LaserSlot::setLimit(int min, int max)`
* min - The minimum cutoff at which a laser is not accepted.
* max - The maximum cutoff at which a laser is not accepted.

This sets power limits for individual incoming lasers. Lasers with a power below the min limit are not accepted at all, while lasers above the max limit are simply capped to the max limit.

### Set Target Area
`LaserSlot::setArea(int x1, int y1, int z1, int x2, int y2, int z2)`
* x1,y1,z1 - The first point of the defined area
* x2,y2,z2 - The second point of the defined area

Areas are relative to the up orientation. When rotated, positive y points towards the front of the machine. 