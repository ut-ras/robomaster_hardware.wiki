# Hierarchical Schematics and the Electrical Diagram
The electrical diagram is our master schematic detailing every electrically connected part in the robots, which includes RoboMaster's standardized parts and our custom-made parts. By using KiCAD's schematic features, we can guarantee that the wiring we need is planned into every PCB.

Each PCB in the master schematic will be represented by a sub-sheet, which is just the schematic file **for** that PCB. Since this is just a diagram, it won't have a PCB layout. The end goal is for every PCB's schematic to look and act like a symbol for a component, so that we can just wire it up in the master schematic.

## Labels
A label just states a connection without drawing out a wire.

> Use the `~` key to highlight all connections to a wire/symbol after you've selected it.

There are three types of labels:
- Local: These labels only exist "locally", meaning within the sheet they're in. If local labels with the same name exist in different sheets, they'll be treated as entirely separate labels on their respective sheets.

> Notice that `LocalLabel` is independent of each sheet. If you're familiar with coding, it's like a local variable.

- Global: These labels exist through every level of sheet, from the highest to lowest level. **We will avoid using these** as they prevent our master schematic from being helpful, which we'll detail later.

> Notice that `GlobalLabel` is connected to every level of sheet, like a global variable in code.

- Hierarchical: This is a special type of label that connects a sheet to its parent sheet (the sheet it's contained in). You define it as an input or output, and in the parent schematic you can make connections to it just like a symbol for a component. The difference is that the "component" is actually an entire schematic, with its own circuits and connections.

> Notice that I selected the wire for the input to the sub-sheet, and when highlighting its connections it went all the way to the output. That connection was only made *inside* the sub-sheet, but it connected all the way through. Using this will be how our sub-sheets work in the master schematic.

## Why no Global Labels?
Putting it simply, they defeat the purpose of our master schematic.

Say we had a global label `+24V_Shooter` and simply tacked it onto the associated PMM (Power Management Module) output. Then we attached that label to the associated motors in the turret as well. The schematic would tell us they're connected, but not **how** they're connected.

In reality, we have to wire from the PMM to an input port on the Chassis PCB, which will connect it to the wires going to the slipring and to an input on the Turret PCB, which will then connect it to all the output ports on the Turret PCB that go their respective motor controllers.

Each of these connections of an input port to output port **has to be defined on the PCB schematics themselves** for them to actually be able to pass through the power. A global label would hide that.