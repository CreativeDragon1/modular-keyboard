# Modular Keyboard

I have made a 74 wireless mechanical keyboard designed from scractch using Onshape, and KiCad. It uses a nRF52840 chip as the main brain for its capability to sleep efficiently when not in use and power efficiency for longer battery life.

# Features 

1. 74 keys in a 6 row x 14 column matrix (1 diode per key)
2. nRF52840 module withe Bluetooth and USB C
3. USB-C charging with ESD protection
4. 74 individual addressable RGB LEDs
5. I2C pogo pins on the left and righ edges for addon modules like a numpad, macropad.

Main parts 

**Front**

![pcb front image](images/front_pcb.png)

**Back** 

![pcb back image](images/back_pcb.png)

# Circuit Diagram

![alt text](images/Circuit.png)

Power goes USB-C/Battery -> VSYS -> mModule. The LEDs get VSYS through a P-FET that the module turns on.

# Parts

Everything that gets soldered on is in [BOM.csv](BOM.csv)

# 3D Design

The model was designed in Onshape.

- **Source CAD (Onshape):** https://cad.onshape.com/documents/7646f600f0d88dc4d63ae5ea/w/57e4ca50e79b50c210d4ec70/e/30d5f6095dafff389055a144
- **Full assembly STEP** (case, plate, power button and the PCB with every component): [CAD/keyboard_full_assembly.step](CAD/keyboard_full_assembly.step)
- **PCB only STEP** (exported from KiCad, with components): [CAD/pcb_assembly.step](CAD/pcb_assembly.step)

- Case : 10 screw posts and has a gap of 7.5mm under the PCB, with a 1mm deep inset in the floor for the battery. The slots on the left and right are for the pogo connectors.
- Plate: 1.5mm thick where the switches clip and thicker boders for you to insert magnets.
- Power buttons: Small slider that attaches onto the tiny switch on the PCB

|Power button|PCB|Plate|
|---|---|---|
|![alt text](images/base.png)|![alt text](images/PCB.png)|![alt text](images/plate.png)|

# Printing

Since the magnets are sealed inside the model, print both parts standing up with the USB side facing up, and pause at these heights to drop them in:

|Part|Pause at|
|---|---|
|Case|4.4mm|
|Case|41.4mm|
|Case|73.6mm|
|Case|139.2mm|
|Plate|4.4mm|
|Plate|139.2mm|

# AI Declaration

I used AI to help me double check my routing, help me in the creation of my BOM, and add mounting holes to my pcb, and helping make the config files for the firmware, cuz honestly its beyond my understandings.
