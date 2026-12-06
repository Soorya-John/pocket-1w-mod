# Pocket 1W mod

A 20 × 20 mm active-high switch for a 2S battery-powered load.

| Pad | Connection |
| --- | --- |
| J1 | 5 V enable signal, referenced to J2 |
| J2 | Battery negative and control ground |
| J3 | 2S battery positive |
| J4 | Switched battery positive to load |
| J5 | Load ground, connected to J2 |

With J1 low or unplugged, R2 (100 kΩ) pulls the 2N7002 gate to ground. Q1 turns off and R3 (10 kΩ) pulls the AO4409 gate up to battery positive, switching Q2 off. Applying 5 V to J1 through R1 (1 kΩ) turns Q1 on. Q1 pulls the Q2 gate low and Q2 connects J3 to J4. The load receives approximately battery voltage. Ground stays connected in both states.

The schematic specifies 10 V maximum input and a 3 A continuous design target. Physical fit, operation with the radio, and temperature rise at 3 A await bench testing. The single MOSFET permits reverse current from an externally powered output through its body diode. Use upstream fuse protection and clamp inductive loads at the load.

Open the KiCad project in the 2S High Side Switch folder. Pocket-1W-Mod-Gerbers.zip contains the manufacturing layers and drill files. The audit folder contains the KiCad electrical, layout and drill reports.
