## Step 1: JSON
Machines are defined in /config/requious/assembly.json
The json contains a single list of json objects, with some already prepopulated with default values.
The syntax for a machine looks like this:
```json
  {
    "resourceName": "item_gate",
    "model": "requious:assembly_block",
    "placeType": "Horizontal",
    "hasGUI": true,
    "colorA": {
      "r": 255,
      "g": 255,
      "b": 255,
      "a": 255
    },
    "colorB": {
      "r": 255,
      "g": 255,
      "b": 255,
      "a": 255
    }
  }
```
The "model" augment above doesn't really mean a model, it's actually point to ``requious/blockstates/assembly_block.json``, then definite the real model in the blockstates.

<!-- Properties -->
All further steps(slots, recipes) expect you to have created a CraftTweaker script where you will be defining machine related stuff, so at this point you should create a .zs file in your scripts folder. Examine the CraftTweaker documentation for further information.

All the available ``placeType`` options:
```
Any
Up
Down
Horizontal
Vertical
HorizontalUp
HorizontalDown
```


## Step 2: Adding slots
Machines have a capacity of 9x5 bread board including 45 individual slots. Slots you define for your machine will directly show up on the machine's GUI. In the following example, I will add 2 item slots to the aforementioned item_gate machine:
```zenscript
import mods.requious.ComponentFace;

var machine = <assembly:item_gate>;

machine.setItemSlot(1, 1, ComponentFace.back(), 40)
       .setAccess(true, false)
       .setGroup("input");
machine.setItemSlot(3, 1, ComponentFace.front(), 40)
       .setAccess(false, true)
       .setGroup("output");
```

Running this in your script will give the ```item_gate``` machine 2 slots:
- one slot at 1,1 accessible from the back of the machine with a capacity of 40 items, allowing only input and being set to a group called "input"
- one slot at 3,1 accessible from the front of the machine with a capacity of 40 items, allowing only output and being set to a group called "output"

Every slot can have multiple groups defined for itself. Groups are used to interface with recipes. You can just call ```setGroup``` multiple times on the same slot to give it more than one group.
Most slot types must have a ```ComponentFace``` defined, which defines where that slot can be interfaced with from the outside.  

tl;dr groups are for internal access, faces are for external access.

See also: [Slots](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Slots).

All the available ```ComponentFace``` options:
```
ComponentFace.all()
ComponentFace.front()
ComponentFace.back()
ComponentFace.side()
ComponentFace.frontBack()
ComponentFace.frontSide()
ComponentFace.backSide()
ComponentFace.none()
ComponentFace.up()
ComponentFace.down()
ComponentFace.north()
ComponentFace.south()
ComponentFace.east()
ComponentFace.west()
ComponentFace.horizontal()
ComponentFace.vertical()
```


## Step 3: Recipes
Once you are happy with the slots you've added to your machine, you can add recipes to transform components placed in those slots.
```zenscript
import mods.requious.AssemblyRecipe;

var tenOfAny = <*>.marked("inputItem")*10;

var transferItem = AssemblyRecipe.create(function(container) {
    container.addItemOutput("output", container.getItem("inputItem"));
}).requireItem("input", tenOfAny);

machine.addRecipe(transferItem);
```
Recipes consist of a recipe function and any number of requirements. You can perform any calculation you want in a recipe function, but the simplest way is to just add outputs to the container. Recipes must then be added to a machine using the ```addRecipe```method.

This recipe will require ten of any item from any slot with group "input" and output to any slot with group "output" the stack that we inputted, effectively transferring 10 items at a time. As you can see from this example, recipes support marks. The transferItem recipe can also be reused for other machines if need be.

See also: [Recipes](https://github.com/DaedalusGame/RequiousFrakto/wiki/%5BDetails%5D-Recipes)

## Step 4: JEI
As can be seen by our example recipe above, recipes can get quite complex. Even that simple recipe would poorly translate to a JEI recipe. The solution is that JEI recipes and machine recipes are actually fully seperate. The representation of a machine in JEI is also seperate from its representation in the machine GUI.

So to create a JEI handler for our machine, we need to create a JEI representation first. This is done similar to defining slots as seen in Step 2:

```zenscript
import mods.requious.SlotVisual;

var arrowRight = SlotVisual.create(1, 1).addPart("requious:textures/gui/assembly_gauges.png", 0, 8);

machine.setJEIItemSlot(0,0,"input");
machine.setJEIItemSlot(2,0,"output");
machine.setJEIDurationSlot(1,0,"duration", arrowRight);
```
This creates 2 slots to match our item slots from Step 2, and an additional ```DurationSlot```, which will render a decorative arrow in our JEI handler (and if a duration requirement is set on a recipe, it will also show how long the recipe takes as a tooltip).

All JEI slots must have a group defined. JEI slots can only have 1 group, not multiple.

Now that we have created a representation of the GUI, we can also create a representation of our recipe and add it to the JEI handler:
```zenscript
var transferItemJEI = AssemblyRecipe.create(function(container) {
    container.addItemOutput("output", <minecraft:cobblestone>);
}).requireItem("input", <minecraft:cobblestone>);

machine.addJEIRecipe(transferItemJEI);
```