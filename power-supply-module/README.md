# Power Supply Module

A through-hole linear power supply board built around an **LM7805** regulator. Its parts are two screw terminals, four 1N4007 diodes, two polarized capacitors, the 7805, and an LED with a series resistor as a power indicator. That is the usual parts list for a rectifier, filter and regulator stage.

<!-- TODO(Isaac): confirm the circuit topology (bridge rectifier? which terminal is input and which is output?) and add a short block diagram or the schematic PDF. I have not traced the nets. -->

> Heads-up: the board outline is missing and the regulator footprint is wrong. See [Known issues](#known-issues).

![Power supply module 3D render](power%20supply%20module.png)

## Specifications

| Item | Detail |
|------|--------|
| Regulator | LM7805 (fixed 5 V linear regulator) |
| Rectifier | 4 x 1N4007 (D1 to D4), DO-41 |
| Capacitors | 2 x polarized radial electrolytic (C1, C2) |
| Indicator | 5 mm LED (D5) with series resistor (R1) |
| Connectors | 2 x 2-way screw terminal, 5.08 mm pitch (J1, J2) |
| Mounting | 4 x M2.5 mounting holes |
| Layers | 2 (F.Cu and B.Cu) |
| Routing | 39 track segments, no vias |

## Known issues

I found these while reviewing the files. Fix them before ordering a board.

1. **Board outline.** KiCad's 3D viewer warns that the board outline is missing or malformed. The Edge.Cuts layer needs a single closed outline for the board to be manufacturable.
2. **LM7805 footprint.** The part uses a 2-pad TO-218 footprint (`TO-218-2_Vertical`), but the LM7805 has three pins. A `TO-220-3_Vertical` footprint is the usual match for the TO-220 package.
3. **Component values.** The resistor and capacitors show generic values (`R`, `C_Polarized`) in the layout. Set real values in the schematic, for example from the 7805 datasheet's recommended input and output capacitors.
4. **Input voltage.** A 7805 needs its input a few volts above 5 V, and the bridge costs about 1.4 V. Document the intended AC or DC input range once decided.
5. **Heat.** A linear regulator dissipates (Vin - 5 V) x current as heat. The 7805 will need a heatsink at higher loads.

## Status

- [x] Schematic captured
- [x] PCB layout routed (2 layers)
- [x] 3D review in KiCad
- [ ] Board outline fixed
- [ ] LM7805 footprint corrected
- [ ] DRC and ERC run clean and documented
- [ ] Gerbers, BOM and schematic PDF generated
- [ ] Fabricated
- [ ] Tested

## Lessons and next revision

<!-- TODO(Isaac): fill in what you learned and what you'd change -->

## Files

| File | Purpose |
|------|---------|
| `Power supply module.kicad_pro` | KiCad project |
| `Power supply module.kicad_sch` | Schematic |
| `Power supply module.kicad_pcb` | Board layout |
| `power supply module.png` | 3D render |
