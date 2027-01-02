# Gripper – Bill of Materials (BOM)

This BOM lists all components required to build the SSG48 gripper. Quantities are for **one gripper**. Many of the links are affiliate links to AliExpress and Amazon: if you buy through them, we earn a small commission at no extra cost to you. As an Amazon Associate we earn from qualifying purchases.

> [!NOTE]
> If any product links are broken, unavailable, or no longer point to the correct item, please [open an issue](https://github.com/PCrnjak/SSG-48-adaptive-electric-gripper/issues/new), send us a message on Discord, or contact us via email. You can also use the reference images to find the same or an equivalent part from another supplier.


---

## Screws and Nuts

| Diameter / Type | Length | Quantity | Description | Link |
|-----------------|--------|----------|-------------|------|
| M2.5 | 8 mm | 4 | Countersunk screw |  |
| M2 | 4 mm | 8 |  |  |
| M3 | 5 mm | 5 | Cheese head screw |  |
| M2 | 10 mm | 1 |  |  |
| M3 | 8 mm | 7 | Cheese head screw |  |
| M4 | 10 mm | 4 |  |  |
| M3 | 12 mm | 5 | 1 more for a PAROL6: the homing screw in the coupler connector |  |
| M3 | 10 mm | 4 |  |  |

### Screws for the fingers

Not counted above: they depend on the [fingers](../Print%20files/Jaws) you print. The screws at the jaw must go 5 to 7 mm into it: the hole is 8 mm deep, and a longer screw pushes the brass insert out.

| Fingers | Diameter / Type | Length | Quantity | Description | Link |
|---------|-----------------|--------|----------|-------------|------|
| Finger_1 | M3 | 12 mm | 8 | Hold the two fingers on the jaws |  |
| fin_ray_1 or fin_ray_3 | M3, low head | 8 mm | 8 | Hold the two jaw plates (Jaw_plate_fin_ray) on the jaws. The pocket for the head is 2.25 mm deep: a normal head stands out of it |  |
| fin_ray_1 or fin_ray_3 | M3 | 10 mm | 12 | Hold the two fingers in the jaw plates, three from each side |  |


---

## Brass Inserts

| Thread | Length | Outer Diameter | Quantity | Description | Link |
|--------|--------|----------------|----------|-------------|------|
| M3 | 3 mm | 4.5 mm | 1 | [Reference image](../Photos/brass_insert.png) | [Link](https://s.click.aliexpress.com/e/_DnCPrW9)<br>[amazon.de](https://www.amazon.de/dp/B0CTKHNNDS?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0F4JH1K2Z?tag=sourcerobotic-20) |
| M3 | 5 mm | 4.5 mm | 15 | [Reference image](../Photos/brass_insert.png) | [Link](https://s.click.aliexpress.com/e/_DnCPrW9)<br>[amazon.de](https://www.amazon.de/dp/B0CTKH773W?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0FDKYTMZ8?tag=sourcerobotic-20) |

---

## Motors

> [!NOTE]
>     **If you are having a hard time sourcing motors consider building our [MSG gripper](https://github.com/Source-Robotics/MSG-compliant-AI-stepper-gripper)!**

| Type | Quantity | Description | Link |
|------|----------|-------------|------|
| GBM5208-75 | 1 | [Reference image](../Photos/GBM5208.jpg) | [Link](https://s.click.aliexpress.com/e/_DmkWskt) //  [Alibaba link](https://www.alibaba.com/product-detail/Flashhobby-GBM5208-75-0-3KG-5208_1601005642241.html)<br>[amazon.com](https://www.amazon.com/dp/B0BYFFX57Q?tag=sourcerobotic-20) |

---

## Mechanical Components

| Type | Quantity | Description | Link |
|------|----------|-------------|------|
| Shaft coupler | 1 | 8 mm hole shaft, M4 screw holes<br>[Reference image](../Photos/shaft_coupler.png) | [Link](https://s.click.aliexpress.com/e/_c3lkC5EV)<br>[amazon.de](https://www.amazon.de/dp/B0FNWRLWR4?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B08335MYGW?tag=sourcerobotic-20) |
| MGN7C slider | 2 | [Reference image](../Photos/MGN7C_carriage.jpg) | [Link](https://s.click.aliexpress.com/e/_oEZfs3x)<br>[amazon.de](https://www.amazon.de/s?k=MGN7C+slider&tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B08ZS6DFCN?tag=sourcerobotic-20) |
| Linear guide | 1 | 100 mm<br>[Reference image](../Photos/MGN7_rail.jpg) | [Link](https://s.click.aliexpress.com/e/_oBSDfjN)<br>[amazon.de](https://www.amazon.de/s?k=MGN7+linear+rail&tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/s?k=mgn7c+linear+rail&tag=sourcerobotic-20) |
| Magnet | 1 | 6 mm diameter, 2.5 mm thickness, diametrically magnetised<br>[Reference image](../Photos/magnet_diametrically.png) | [Link](https://source-robotics.com/products/6x2-5mm-diametrical-neodymium-magnet) |
| Magnet | 1 | 8 mm diameter, 3 mm thickness (the Amazon ones are 2.5 mm thick). Only for the PAR6: the J6 homing magnet in the coupler connector | [Link](https://s.click.aliexpress.com/e/_c4tF3Rzf)<br>[amazon.de](https://www.amazon.de/dp/B00DCF7MYC?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0DHQ7QVBB?tag=sourcerobotic-20) |

---

## Electronics

| Type | Quantity | Description | Link |
|------|----------|-------------|------|
| Spectral micro BLDC driver | 1 | [source-robotics.com](http://source-robotics.com/)<br>[Reference image](../Photos/Spectral_micro.png) | [Link](https://source-robotics.com/products/spectral-micro-bldc-controller) |
| XH 2.54 mm, 300 mm, 2P, double-ended | 1 | Cable for 24 V<br>[Reference image](../Photos/XH_cable.jpg) | [Link](https://s.click.aliexpress.com/e/_c4XKzTj9)<br>[amazon.de](https://www.amazon.de/dp/B0CBWZLB5C?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0D6KSMK1Q?tag=sourcerobotic-20) |
| ZH 1.5 mm, 300 mm, 2P, double-ended | 1 | Cable for CAN bus<br>[Reference image](../Photos/ZH_cable.jpg) | [Link](https://s.click.aliexpress.com/e/_c4XKzTj9)<br>[amazon.de](https://www.amazon.de/dp/B0FMCW2R5B?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0DSPCFH9D?tag=sourcerobotic-20) |
| Thin wire | 0.5 m | Inside the gripper: four pieces of 100 mm at the M8 connector, best in four colours, and three of 20 mm at the motor |  |
| Male 4-pin connector | 1 | [Reference image](../Photos/M8connectormale4pin.png) | [Link](https://s.click.aliexpress.com/e/_DCG5Rff)<br>[amazon.de](https://www.amazon.de/dp/B0CTTQTVPK?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0FKVL6772?tag=sourcerobotic-20) |
| 100K NTC thermistor | 1 | NTC 100K 3950, glued into the motor windings: the driver stops the gripper at 75 °C<br>[Reference image](../Photos/Thermistor.png) | [Link](https://source-robotics.com/products/100k-ntc-thermistor) |
| Thermal cement | 1 | Holds the thermistor in the windings and conducts the heat to it<br>[Reference image](../Photos/Thermal_cement.jpg) | [Link](https://s.click.aliexpress.com/e/_c3dBOwTD)<br>[amazon.de](https://www.amazon.de/dp/B0BR2CK4J8?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0C5D8JQ7R?tag=sourcerobotic-20) |

---

## Cables

Parts for the DIY cable version below:

| Type | Length / Spec | Quantity | Description | Link |
|------|---------------|----------|-------------|------|
| 26 AWG cable | 0.15 mm², 4-wire twisted pair | 0.4 m | Usually 35 cm cable is enough<br>[Reference image](../Photos/Twisted_pair_cable.png) | [Link](https://s.click.aliexpress.com/e/_DeGUD4Z)<br>[amazon.de](https://www.amazon.de/dp/B0D2QVTCPF?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0FHNWRQSB?tag=sourcerobotic-20) |
| M8 4-pin male wire connector | — | 1 | [See reference image](../Photos/M8_male.png) | [Link](https://s.click.aliexpress.com/e/_DCG5Rff)<br>[amazon.de](https://www.amazon.de/dp/B0DS7JSG14?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0FG3JTF1H?tag=sourcerobotic-20) |
| M8 4-pin female wire connector | — | 1 | [See reference image](../Photos/M8_female.png) | [Link](https://s.click.aliexpress.com/e/_DCG5Rff)<br>[amazon.de](https://www.amazon.de/dp/B0DS7JSG14?tag=sourcerobotic-20)<br>[amazon.com](https://www.amazon.com/dp/B0FG3JTF1H?tag=sourcerobotic-20) |

Check out the cable building guide [here](../Assembly%20manual/Building_cables.md)

---

> **Note:** Equivalent parts from other suppliers may be used as long as specifications match.
