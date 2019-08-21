## Slot Types
* [Item Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Item-Slots)
* [Fluid Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Fluid-Slots)
* [Energy Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Energy-Slots)
* [Laser Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Laser-Slots)
* [Selection Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Selection-Slots)
* [Duration Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Duration-Slots)

## Methods available for all slots
### Groups
`Slot::setGroup(String group)`
* group - Group to add to the slot.

Adds a group to the slot. Groups are used for internal access to a slot by recipes. A slot can have multiple groups, you can simply call this method multiple times to add more groups.

### Hiding Slots
`Slot::setHidden()`

Sets a slot to be hidden in the GUI, which also prevents access by the player's hand.