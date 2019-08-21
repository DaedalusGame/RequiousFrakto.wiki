## Foreword
SelectionSlots allow you to create a list of icons that can have icons selected from it.  
![](https://i.imgur.com/ignAn63.png)  
This list is then populated using recipe requirements.

## Adding a SelectionSlot
`SelectionSlot Assembly::setSelectionSlot(int x, int y, String selectionGroup, int index)`
* x,y - Position of the slot.
* face - Which side of the machine accesses this slot.
* selectionGroup - The selection group this slot belongs to.
* index - The index within the selection group this slot represents.

Note that selectionGroup is completely seperate from ordinary slot groups.

## Setting Max Selections
`SelectionSlot::setMaxSelection(int max)`
* max - how many icons can be selected at once in the selectionGroup this slot belongs to.

You don't need to call this on all slots that are part of a selectionGroup. Calling this method on any of them will work fine.