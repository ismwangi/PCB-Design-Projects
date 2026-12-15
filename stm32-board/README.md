# STM32 Board

A small development board around the **STM32F103C8T6** microcontroller, with micro-USB power, a 3.3 V regulator, and header breakouts for programming and peripherals. I designed it to learn KiCad on a board with a real microcontroller, a crystal, decoupling, a regulator and mixed component sizes.

![STM32 board 3D render](STM32.png)

## Specifications

| Item | Detail |
|------|--------|
| MCU | STM32F103C8T6, LQFP-48 |
| Clock | 16 MHz crystal (3.2 x 2.5 mm, 4-pin SMD) with two 10 pF load capacitors |
| Power input | Micro-USB connector (5 V) |
| Regulator | AMS1117-3.3 (SOT-223) with 20 uF capacitors on its input and output |
| Analog supply | Ferrite bead (120 ohm) feeding a separate +3.3VA rail |
| Headers | UART, SWD and I2C, each a 1x4 2.54 mm pin header |
| Boot control | SPDT slide switch labelled BOOT |
| Indicator | Red 0603 power LED labelled ON |
| Passives | 0402 and 0603 SMD resistors and capacitors |
| Layers | 2 (F.Cu and B.Cu) |
| Mounting | 4 x M2 mounting holes, rounded board corners |
| Routing | About 178 track segments and 27 vias |

## Design notes

- **Decoupling:** the design uses four 100 nF capacitors, two 1 uF capacitors and a 10 uF capacitor around the MCU and regulator.
- **Analog supply:** a separate +3.3VA rail is fed through a 120 ohm ferrite bead (FB1), the standard way to keep digital noise off the MCU's analog supply.
- **Programming:** the SWD header is the intended way to flash and debug. The BOOT switch selects the boot mode.
- **Footprints:** I used 0402 and 0603 parts so the board is hand-solderable, and one hand-solder-pad variant for a 0402 capacitor.

## Status

- [x] Schematic captured
- [x] PCB layout routed (2 layers)
- [x] 3D review in KiCad
- [ ] DRC and ERC run clean and documented
- [ ] Gerbers, BOM and schematic PDF generated
- [ ] Fabricated
- [ ] Tested

## Lessons and next revision

<!-- TODO(Isaac): fill in what you learned and what you'd change -->

## Files

| File | Purpose |
|------|---------|
| `STM32.kicad_pro` | KiCad project |
| `STM32.kicad_sch` | Schematic |
| `STM32.kicad_pcb` | Board layout |
| `STM32.xml` | Exported netlist or BOM data |
| `STM32.png` | 3D render |
