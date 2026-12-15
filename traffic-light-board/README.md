# Traffic Light Board

A small through-hole board with three LEDs, a current-limiting resistor for each, and a 4-pin header to connect it to a microcontroller or other controller. It is a deliberately simple design for learning the KiCad workflow from schematic to 3D view.

![Traffic light board 3D render](Traffic%20Light.jpg)

## Specifications

| Item | Detail |
|------|--------|
| LEDs | 3 x 3 mm through-hole (D1, D2, D3) |
| Resistors | 3 x axial through-hole (R1, R2, R3), 5.08 mm pitch |
| Connector | 1 x 4 pin header, 2.54 mm, horizontal, with a GND pin marked |
| Mounting | 4 x 2.5 mm mounting holes |
| Layers | 2 (F.Cu and B.Cu) |
| Routing | 17 track segments, no vias |

## Design notes

- Each LED has its own series resistor, so every LED can be driven independently from the header.
- The resistor values are not set in the schematic yet (they show as `R`). Choose them for your supply voltage and LED current before building.
- Through-hole parts keep the board easy to solder by hand.

## Status

- [x] Schematic captured
- [x] PCB layout routed (2 layers)
- [x] 3D review in KiCad
- [ ] Resistor values set in the schematic
- [ ] DRC and ERC run clean and documented
- [ ] Gerbers, BOM and schematic PDF generated
- [ ] Fabricated
- [ ] Tested

## Lessons and next revision

<!-- TODO(Isaac): fill in what you learned and what you'd change -->

## Files

| File | Purpose |
|------|---------|
| `Traffic Light.kicad_pro` | KiCad project |
| `Traffic Light.kicad_sch` | Schematic |
| `Traffic Light.kicad_pcb` | Board layout |
| `Traffic Light.jpg` | 3D render |
