# Modular Keyboard

I have made a 74 wireless mechanical keyboard designed from scractch using Onshape, and KiCad. It uses a nRF52840 chip as the main brain for its capability to sleep efficiently when not in use and power efficiency for longer battery life.

![fully assembled keyboard](images/assembled.png)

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

# BOM

|Part|Qty|Unit (USD)|Total (USD)|Vendor|
|---|---|---|---|---|
|[Capacitor 100nF 0603](https://www.lcsc.com/product-detail/C14663.html)|100|0.004|0.40|LCSC|
|[Capacitor 10uF 0603](https://www.lcsc.com/product-detail/C85713.html)|20|0.0101|0.20|LCSC|
|[Capacitor 12pF 0402](https://www.lcsc.com/product-detail/C1547.html)|100|0.0019|0.19|LCSC|
|[Capacitor 4.7uF 0603](https://www.lcsc.com/product-detail/C19666.html)|10|0.0115|0.12|LCSC|
|[Diode 1N4148W](https://www.lcsc.com/product-detail/C81598.html)|100|0.0124|1.24|LCSC|
|[Schottky diode B5819W](https://www.lcsc.com/product-detail/C2943878.html)|50|0.0131|0.66|LCSC|
|[RGB LED SK6812MINI-E](https://www.lcsc.com/product-detail/C5149201.html)|80|0.0654|5.23|LCSC|
|[P-channel MOSFET AO3401A](https://www.lcsc.com/product-detail/C15127.html)|5|0.0795|0.40|LCSC|
|[N-channel MOSFET 2N7002](https://www.lcsc.com/product-detail/C916396.html)|50|0.0112|0.56|LCSC|
|[Resistor 5.1k 0402](https://www.lcsc.com/product-detail/C25905.html)|100|0.0008|0.08|LCSC|
|[Resistor 27 ohm 0402](https://www.lcsc.com/product-detail/C25100.html)|100|0.0013|0.13|LCSC|
|[Resistor 3.3k 0402](https://www.lcsc.com/product-detail/C25890.html)|100|0.0011|0.11|LCSC|
|[Resistor 100k 0402](https://www.lcsc.com/product-detail/C25741.html)|100|0.001|0.10|LCSC|
|[Resistor 1M 0402](https://www.lcsc.com/product-detail/C26083.html)|100|0.001|0.10|LCSC|
|[Resistor 2M 0402](https://www.lcsc.com/product-detail/C11512.html)|100|0.001|0.10|LCSC|
|[Resistor 4.7k 0402](https://www.lcsc.com/product-detail/C25900.html)|100|0.001|0.10|LCSC|
|[Resistor 10k 0402](https://www.lcsc.com/product-detail/C25744.html)|100|0.0008|0.08|LCSC|
|[USB-C connector](https://www.lcsc.com/product-detail/C2765186.html)|20|0.0757|1.51|LCSC|
|[USB ESD protection](https://www.lcsc.com/product-detail/C7519.html)|5|0.1681|0.84|LCSC|
|[Battery charger chip](https://www.lcsc.com/product-detail/C424093.html)|1|0.7342|0.73|LCSC|
|[LED level shifter](https://www.lcsc.com/product-detail/C473338.html)|5|0.1614|0.81|LCSC|
|[Crystal 32.768kHz](https://www.lcsc.com/product-detail/C99010.html)|5|0.2014|1.01|LCSC|
|[Inductor 10uH 0603](https://www.lcsc.com/product-detail/C76798.html)|10|0.0551|0.55|LCSC|
|[Battery connector (JST PH 2 pin)](https://www.lcsc.com/product-detail/C54582899.html)|10|0.0472|0.47|LCSC|
|[Reset button](https://www.lcsc.com/product-detail/C720477.html)|10|0.051|0.51|LCSC|
|[Power switch](https://www.lcsc.com/product-detail/C431540.html)|10|0.0522|0.52|LCSC|
|[Hot swap socket](https://www.lcsc.com/product-detail/C49352235.html)|80|0.0463|3.70|LCSC|
|LCSC shipping|1|5.85|5.85|LCSC|
|LCSC discount|1|-3.43|-3.43|LCSC|
|[nRF52840 Bluetooth module](https://www.aliexpress.com/item/1005008876246660.html)|1|11.27|11.27|AliExpress|
|[LiPo battery 2000mAh](https://www.aliexpress.com/item/1005011878454097.html)|1|9.85|9.85|AliExpress|
|[Magnets 3x3mm round](https://www.aliexpress.com/item/1005012009608730.html)|2|1.6665|3.33|AliExpress|
|[Pogo pin connector pair](https://www.aliexpress.com/item/1005006531774076.html)|1|4.12|4.12|AliExpress|
|[Heat-set inserts M2](https://www.aliexpress.com/item/1005003582355741.html)|1|1.66|1.66|AliExpress|
|[Screws M2 x 6mm](https://www.aliexpress.com/item/1005008709978631.html)|1|1.11|1.11|AliExpress|
|[Flux](https://www.aliexpress.com/item/1005013630931989.html)|1|2.22|2.22|AliExpress|
|[Solder paste](https://www.aliexpress.com/item/1005008077374863.html)|1|2.03|2.03|AliExpress|
|AliExpress shipping|1|1.67|1.67|AliExpress|
|AliExpress discount|1|-0.66|-0.66|AliExpress|
|AliExpress GST|1|3.29|3.29|AliExpress|
|[Custom PCB](https://cart.jlcpcb.com/quote)|1|30.20|30.20|JLCPCB|
|[MX switches](https://mobile.yangkeduo.com/goods.html?goods_id=436804490516)|8|1.1687|9.35|Pinduoduo|
|[Keycap set](https://mobile.yangkeduo.com/goods.html?goods_id=699785284523)|1|3.53|3.53|Pinduoduo|
|[Stabilizer set, screw-in](https://mobile.yangkeduo.com/goods.html?goods_id=432897837379)|1|5.05|5.05|Pinduoduo|
|[Hot air station](https://mobile.yangkeduo.com/goods.html?goods_id=680668478685)|1|11.05|11.05|Pinduoduo|
|[Level shifter module TXS0108E](https://mobile.yangkeduo.com/goods.html?goods_id=1041916151759)|1|0.68|0.68|Pinduoduo|
|Pinduoduo GST|1|2.67|2.67|Pinduoduo|
|**Total**|||**125.29**||
