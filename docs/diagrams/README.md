# Project Diagrams

## Wiring Diagram

![RP2350 LED controller breadboard wiring](wiring-diagram.png)

[Open the interactive Wokwi simulation](https://wokwi.com/projects/484129111163159553) · [Download the Wokwi diagram source](diagram.json)

## Circuit Schematic

![Circuit schematic of the RP2350 LED controller](schematic.png)

[Vector PDF](schematic.pdf) · [Editable KiCad schematic](schematic.kicad_sch)

The design schematic shows the active-high LED outputs and the normally open, active-low mode switch. The Pico 2's internal pull-up is enabled in firmware. Resistor values are 220 Ω as specified by the Wokwi model.

**Design verification:** The saved Wokwi diagram connects the LED anodes to ground and both button wires to the same switch contact. The schematic shows the intended polarity and separate switch contacts. Verify these connections and resistor values on the physical prototype before treating the drawing as an as-built schematic.

For editing in KiCad, keep `schematic.kicad_sch`, `rp2350-led-controller.kicad_sym`, and `sym-lib-table` in the same directory.

## Software Flowchart
