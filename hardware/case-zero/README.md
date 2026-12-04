# ConsolePi case – Pi Zero 2 W + PiSugar 3

![ports side with the lettering](consolepi-zero-case.png)
![top side with the vent slots](consolepi-zero-case-top.png)

A one-piece box with all cutouts (mini HDMI, micro USB, PiSugar USB-C, SD card, 2 push buttons,
lanyard eye) and a flat lid. ConsolePi adds the `consoleπ` lettering on the outside
of the box bottom (the wall with the ports) and 5 vent slots shaped like signal bars in the top
side, above the components of the Pi (the PiSugar and its battery are under the Pi). It also adds
4 small windows for the PiSugar's battery level LEDs, next to the left button below the HDMI
cutout, placed from PiSugar's 3D model of the PiSugar 3 (GrabCAD, not included here). The original's
4 small holes in the wall at the lanyard eye are closed; one 1.4 mm window there shows the PiSugar's
single blue LED (its centre 10.3 mm from the PiSugar's edge). So that the left button's inner tab
no longer lies over the battery LEDs, its pocket on the inside of the bottom is turned by 90° (the tab
now points away from the LEDs), and both buttons' tabs are 1 mm shorter (6.4 mm) so the turned tab
fits next to the HDMI cutout.

| File | What |
|---|---|
| `consolepi-zero-box.3mf` | box + `consoleπ` lettering as two parts, ready for two colours |
| `consolepi-zero-box.stl` / `-lettering.stl` | the same as single STL files |
| `consolepi-zero-lid.stl` | lid – unchanged original |
| `consolepi-zero-buttons.stl` | the 2 push buttons – tabs shortened to 6.4 mm; turn the left one so its tab points along the short side of the box |
| `consolepi-zero-case.step` | all parts as on the print bed |
| `consolepi-zero-case.sc` | SolidCraft project (the original mesh converted to a solid) |

All parts are laid out for printing: box opening up, lid flat.

**Two colours:** the lettering is a separate part that fills its pockets exactly and ends flush
with the box bottom (0.8 mm deep, the bottom is 1.6 mm thick). Open the `.3mf` in PrusaSlicer,
OrcaSlicer or Bambu Studio, answer "load as one object with multiple parts", and give the lettering
part the second filament. The lettering is printed in the first layers, directly on the bed.
Printing `consolepi-zero-box.stl` alone gives engraved lettering.

## Source

Box, lid and buttons: "Raspberry Pi Zero 2 W + PiSugar 3 case" on Printables,
<https://www.printables.com/model/1799195-raspberry-pi-zero-2-w-pisugar-3-case>
(file `raspberry-pi-zero-2-w-pisugar-2.stl`, in `src/pisugar3-case-printables/`).

Lettering font: `fonts/JetBrainsMono-Bold.ttf` (JetBrains Mono, SIL Open Font License 1.1, see
`fonts/OFL.txt`).

## License

The Printables model is dedicated to the public domain under **CC0 1.0**
(<https://creativecommons.org/publicdomain/zero/1.0/>). The modified box and lid and the SolidCraft
project in this folder are licensed under the **GPL-3.0** (see `LICENSE`), like the rest of
ConsolePi's hardware.
