# PCB Design Projects

KiCad PCB designs by **Isaac Mwangi** (Mechatronic Engineering, Dedan Kimathi University of Technology). I built these boards to learn KiCad end to end: schematic capture, footprint selection, 2-layer routing and 3D review.

Each board has its own folder with the KiCad project files, a 3D render, and a README covering what the board does, the parts I chose, its current status and what I'd change.

## Boards

| Board | What it is | Layers | Status |
|-------|-----------|--------|--------|
| [stm32-board](stm32-board/) | STM32F103C8T6 development board with USB, SWD, UART and I2C headers | 2 | Designed, not yet fabricated or tested |
| [power-supply-module](power-supply-module/) | Rectified, filtered 5 V linear supply built around an LM7805 | 2 | Designed, outline and footprint issues noted |
| [traffic-light-board](traffic-light-board/) | Three-LED indicator board with a 4-pin header | 2 | Designed, not yet fabricated or tested |

<p>
  <a href="stm32-board/"><img src="stm32-board/STM32.png" alt="STM32 board 3D render" width="32%"></a>
  <a href="power-supply-module/"><img src="power-supply-module/power%20supply%20module.png" alt="Power supply module 3D render" width="32%"></a>
  <a href="traffic-light-board/"><img src="traffic-light-board/Traffic%20Light.jpg" alt="Traffic light board 3D render" width="32%"></a>
</p>

## Opening the projects

The files were saved with **KiCad 7**. Open the `.kicad_pro` file in each board's folder. Newer KiCad versions will offer to upgrade the files on open, so work on a copy if you want to keep the originals.

## Repository layout

```
<board>/
  <name>.kicad_pro   project settings
  <name>.kicad_sch   schematic
  <name>.kicad_pcb   board layout
  <image>            3D render of the board
  README.md          documentation for that board
```

## What's not here yet

Manufacturing outputs (Gerbers, drill files, BOM and schematic PDFs) have not been generated for these boards, and none has been fabricated or tested. Each board's README says so in its status section.

## License

See [LICENSE](LICENSE).
