# Hardware changelog

Changes between published board revisions, newest first. The log starts with rev G of the Louder Raspberry Hat family; earlier revisions are not covered.

## Louder Raspberry Hat and Hat Plus, rev G (2026-12)

**Status: prototype. These boards have not been built or tested yet.** Rev F stays the released version until the prototypes pass.

| Board | DAC | Files |
|---|---|---|
| Louder Raspberry Hat 1X | TAS5805M | [Rev G - 1X Hat](3-Louder/Rev%20G%20-%201X%20Hat/) |
| Louder Raspberry Hat 2X | 2 × TAS5805M | [Rev G - 2X Hat](3-Louder/Rev%20G%20-%202X%20Hat/) |
| Louder Raspberry Hat Plus 1X | TAS5825M | [Rev G - 1X Hat](5-Louder-Plus/Rev%20G%20-%201X%20Hat/) |
| Louder Raspberry Hat Plus 2X | 2 × TAS5825M | [Rev G - 2X Hat](5-Louder-Plus/Rev%20G%20-%202X%20Hat/) |

Changes are listed against rev F and apply to all four boards unless noted. Resistance, voltage drop and current figures are calculated from the design, not measured.

### Read this first

- **Maximum supply is now 24 V nominal.** Rev F was described as accepting up to 28 V. Rev G has a surge diode that can start conducting at 26.7 V, so do not use a 28 V supply.
- **Nothing runs without a Raspberry Pi.** The Pi's own 3.3 V (header pin 17) now switches on the 3.3 V supply of the board. To test a board on the bench without a Pi, feed 3.3 V into pin 17.
- **The 2X boards have no input fuse.** Add a 10 A inline fuse when using a battery or a large bench supply.
- **The power jack opening is 1.6 mm higher** than on rev F, and the amplifier inductors are up to 5 mm tall instead of 3 mm. Check cases with a fixed cut-out or low clearance.

Header signals used by the DACs have not moved, so no driver change is expected.

### 5 V supply, sized for the Raspberry Pi 5

- Replaced the XL1509-5.0 converter (2 A) with the synchronous SY8368A (8 A), a 2.2 µH inductor and five 47 µF output capacitors. The design target is 5 A for a fully loaded Pi 5.
- Set the converter output to about 5.15 V to make up for losses on the way to the Pi.
- Widened the 5 V copper to the header. The calculated drop at 5 A is 34 mV on the 1X boards and 38 mV on the 2X boards.
- Replaced C5, a 6.3 V tantalum, with a 10 V polymer capacitor (100 µF, 70 mΩ) that responds better to sudden load changes.

### USB-C isolation

- Added an ideal-diode circuit (AONR21357 and MMDT3906DW) between the converter and the Pi's 5 V. It is there to stop USB-C power from flowing back into the board when both supplies are connected.
- Removed solder jumpers SJ10 and SJ11 ("5V-1" and "5V-2"), which linked the converter to the Pi's 5 V on rev F.

### Power input and protection

- Replaced the 3 A DC jack with a 10 A metal-shell jack (HCTL HC-DC-007B-2.5). It takes the same 5.5 × 2.5 mm, centre-positive plug.
- Added reverse-polarity protection with a P-channel MOSFET (AONR21357).
- Replaced the M7 diode across the input with a 24 V surge diode (SMF4L24A).
- **1X and Plus 1X only:** added a 10 A fuse in 1206 size.

### LEDs

| LED | Meaning | Colour |
|---|---|---|
| LED1 | Power at the jack with correct polarity | Green, was red |
| LED2 | 5 V present, from the jack or from USB-C | Green, was red |
| LED3, "REV POL" | The supply is reversed | Red, new |

On the 1X, Plus 1X and Plus 2X boards, LED1 and LED3 sit behind the jack and are visible from above. On the 2X board they are beside the jack.

### 3.3 V supply

- Replaced the AMS1117-3.3 with the AP2112K-3.3, which is smaller and works with ceramic capacitors.
- Its enable pin is tied to the Pi's 3.3 V, so the DACs lose their digital supply when the Pi's 3.3 V is off.

### Amplifier outputs

- Replaced all output inductors with the FCH0650-100M (10 µH, 6.5 A saturation). Use 4 Ω speakers or higher at 24 V when each output has its own inductor.
- Widened the copper from the amplifier pins to the inductors:

| Board | Before | Rev G |
|---|---|---|
| Hat 1X | 4–6 mΩ | 3–4 mΩ |
| Hat 2X | 4–7 mΩ | 3–5 mΩ |
| Hat Plus 1X | 10–16 mΩ | 3–7 mΩ |
| Hat Plus 2X | 13–21 mΩ | 5–8 mΩ |

- **1X and Plus 1X only:** the links behind the mono (PBTL) solder jumpers are 50 mil wide with double vias.
- **Plus 1X only:** the two mono jumpers are now 12.7 mm apart, each in its own "PBTL" frame, so the four pads are no longer bridged together by mistake.

### Power and ground layout

- Replaced the 22 µF 25 V capacitors on the amplifier supply with 22 µF 35 V parts.
- Widened the amplifier supply copper. On the Plus boards, solid copper replaces 12–13 mil tracks at the supply pins.
- Tied the amplifier ground pins directly to ground instead of relying on the copper pour.
- Added 79 ground vias next to decoupling, converter and filter capacitors: 10 on 1X, 28 on 2X, 12 on Plus 1X and 29 on Plus 2X.
- **2X and Plus 2X only:** grounded a copper strip beside the I2S and I2C lines that was unconnected.
- **Plus 1X only:** moved two 100 nF capacitors closer to the amplifier supply pins, from 4.7 mm to 2.7 mm.

### Smaller fixes

- Increased the clearance around the header pads.
- Put the back-side labels that were drawn in the wrong place back on the board.
- **Plus 1X only:** corrected the part number of the WARN LED.
- Refreshed part numbers and library data, so every fitted part has an LCSC code.

### Known limits

- **No ID EEPROM.** A Pi 5 powered through the header limits its USB ports to 600 mA in total unless `usb_max_current_enable=1` is set in `config.txt`. Set it only when the power supply can deliver the extra current.
- **Amplifiers stay enabled while the Pi's 3.3 V is on.** If the Pi crashes or shuts down without removing 3.3 V, they keep their last settings until software turns them off.
- **Plug-in current at 24 V needs measuring.** With a very stiff supply, the estimate is above the 136 A pulse rating of the reverse-polarity MOSFET.
- **Silkscreen:** a few part outlines still overlap slightly: R15 and U1 on 1X, and the amplifier output capacitors on 2X.

### Design checks

- Design rule check: 0 errors on all four schematics and PCBs. A few library attribute warnings remain.
- Schematic and PCB connections match on every pin.
- Not verified yet: everything that needs a real board, including heat, load response, protection, audio and mono wiring.
