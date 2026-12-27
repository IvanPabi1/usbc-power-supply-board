# usbc-power-supply-board 
KiCad SMD PCB: USB C to 3.3V regulated power supply board

This is a simple board that utilizes the AMS1117-3.3 as a step down regulator to produce a standard 3.3 V output for delicate projects that need a low power supply

AMS1117-3.3 was selected instead of other regulaotrs because its input voltage rating (15 V absolute maximum) comfortably covers the 5 V USB C input.

I used the ams1117.lib as a simplified model to simulate schematic in Kicad and check wiring.

Not yet manufactured or tested in real life

## Board
![3D view](Images/PCB%203D%20Viewer%201.png)

![3D view, second angle](Images/PCB%203D%20Viewer%202.png)

## Schematic
![Schematic](Images/Board%20Schematic.png)
