# Step-by-Step PCB Assembly Guide

This guide explains how to install the inserts, mount and wire the power-folding mirror controller PCB, and fit it into its enclosure.

## Materials and Tools

- Assembled PCB and components.
- Enclosure and cover.
- Threaded inserts, screws, and cable glands.
- Drill and drill bits suitable for the cable glands.
- Wires for power, the button, and the motors.
- Soldering iron and solder, if any components still need to be soldered.

> **Caution:** Keep the power supply disconnected while assembling and wiring the controller. Before connecting it to the vehicle, check the polarity and all connections, and make sure there are no short circuits. Do not rely on wire colors alone; confirm each connection against the labels printed on the PCB.

## Step 1: Install the Inserts

Install the threaded inserts at the locations shown in the enclosure base. Make sure they are straight and secure so they can hold the PCB and allow the enclosure to close.

![Insert locations in the enclosure](../Images/step1.jpg)

## Step 2: Solder the Components to the PCB

Install and solder the components in their corresponding positions. Before soldering, check each component's orientation and value against the PCB markings and bill of materials. Inspect the solder joints for bridges or loose leads.

![PCB components and terminal blocks](../Images/step2.jpg)

![Additional view of the assembled PCB](../Images/step2.1.jpg)

## Step 3: Drill the Cover

Mark where the cables will pass through the cover and drill the holes needed for the cable glands. Before drilling, place the cover on the enclosure to check the hole locations and ensure they will not interfere with the PCB or screws.

![Holes for the cable glands in the cover](../Images/step3.jpg)

## Step 4: Install the Cable Glands

Insert the cable glands into the holes in the cover. Tighten their nuts and make sure the glands are secure. Do not force the parts; the holes should be sized to let the glands seat properly.

![Cable glands and nuts before assembly](../Images/step4.jpg)

![Cable glands installed in the cover](../Images/step4.1.jpg)

## Step 5: Mount the PCB in the Enclosure

Place the PCB inside the enclosure and align its mounting holes with the inserts. Secure it with screws, taking care not to overtighten them. Check that the components and terminal blocks do not touch the enclosure walls.

![PCB mounted in the enclosure](../Images/step5.jpg)

## Step 6: Connect the Wires to the Terminal Blocks

Connect each wire according to the labels printed on the PCB:

- **Motor outputs:** Use the left terminal block for the wires going to the mirror motors.
- **Right terminal block:** Connect power, ground, and the button signals to the positions marked `VCC`, `GND`, `PB-`, and `PB+`.
- **Shared VCC and GND terminals:** Each of these terminals needs two wires. Connect the power positive wire and the button's `VCC` wire to `VCC`. Connect the power ground wire and the button's `GND` wire to `GND`.
- Connect the button signal wires to `PB-` and `PB+`, respectively. See Step 8 for the wire colors.

Tighten the terminal screws and gently pull each wire to confirm it is secure. Follow the PCB labels; do not reverse the power connections or connect the supply to the motor outputs.

![Wires connected to the PCB terminal blocks](../Images/step6.jpg)

## Step 7: Route the Wires Through the Cable Glands

Pass each group of wires through its corresponding cable gland. Leave enough wire inside the enclosure to reach the terminal blocks without tension, then tighten the glands to secure the cables.

![Wires routed through the cable glands](../Images/step7.jpg)

## Step 8: Connect the Button

Connect the button wires to the PCB as follows:

| Wire color | PCB connection |
| --- | --- |
| Red | `VCC` |
| Black | `GND` |
| White | `PB-` |
| Yellow | `PB+` |
| Green | Do not connect; insulate the end to prevent short circuits |

The `PB-` and `PB+` signals control the polarity change that moves the mirrors. Check the labels before tightening the terminal screws.

![Button wires and connections](../Images/step8.jpg)

## Step 9: Identify the Motor Outputs

Identify pins **1 and 5** in the motor harnesses for both mirrors. Connect these wires to the corresponding motor outputs on the left terminal block, matching the vehicle's left and right sides and the PCB markings.

The physical pin positions can vary depending on the connector orientation. Confirm the pin numbers on the harness or its wiring diagram before connecting; do not rely on wire colors alone.

![Motor harness pin identification](../Images/step9.jpg)

## Step 10: Install the Female Faston Terminals

Install female Faston terminals at pins **1 and 5** in both harness connectors, as shown in the photos. Make sure each terminal is fully seated and secure. Confirm the pin positions using the connector numbering before fitting the terminals.

![Female Faston terminals installed in the harness connectors](../Images/step10.jpg)

![Pin positions in both harness connectors](../Images/step10.1.jpg)

## Step 11: Test the Controller

Before closing the enclosure, check the wiring again and make sure there are no exposed conductors that could touch. Apply power only after confirming the polarity, then test the button to verify that the mirrors fold and unfold correctly.

The following video demonstrates the controller in operation:

<video controls src="../Images/step11.mp4">
  Your browser does not support HTML video. [Open the operation video](../Images/step11.mp4).
</video>
