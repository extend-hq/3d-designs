# Extend logo coaster — black body, white logo

![Black coaster with raised white Extend logo](images/model-preview.png)

A hand-sized, two-color coaster for the Bambu Lab X2D. It has a black body and
raised rim with a white Extend logo in the center. The logo uses the complete
supplied outline; the flat-bottom trim from the standalone desk logo is not
applied to this coaster.

## Finished print

![Finished black coaster with raised white Extend logo](images/finished-print.jpg)

This photo shows the completed two-color print on a desk.

## Quick start

Open [`extend-logo-coaster-black-white-x2d.3mf`](print-files/extend-logo-coaster-black-white-x2d.3mf)
in Bambu Studio.

1. Confirm `Bambu Lab X2D 0.4 nozzle` and the build plate installed on the printer.
2. In **Project Filaments**, keep two PLA colors: slot 1 black for the coaster body and slot 2 white for the logo.
3. In the object/parts list, confirm `Black coaster base and rim` uses nozzle/filament 1 and `White Extend logo` uses nozzle/filament 2.
4. Click **Slice plate** and review **Preview**. The circular coaster should be present, and the rectangular prime tower is expected for the two-color job.
5. Scrub the layers around Z = 3.9–4.7 mm. Confirm that the logo is white and that the preview shows both filament/nozzle assignments.
6. Map black and white to the physical filament sources in the **Print plate** dialog, then send the job.

If the X2D has no AMS, load black into the main filament path and white into
the auxiliary path. The X2D manual identifies the lower inlet at the rear
filament buffer as the auxiliary path.

## Geometry

| Property | Value |
| --- | --- |
| Coaster diameter | 90.0 mm |
| Floor height | 4.0 mm |
| Raised rim | 1.5 mm (5.5 mm total) |
| Logo width | 56.0 mm |
| Logo raise | 0.8 mm above the floor |
| Logo overlap | 0.1 mm into the floor for a connected print |
| Logo outline | Complete supplied outline; no flat-bottom trim |

## Print profile

- Printer: Bambu Lab X2D, 0.4 mm nozzles
- Filament: PLA (black body, white logo)
- Layer height: 0.20 mm (`0.20mm Standard @BBL X2D`)
- Wall loops: 4
- Sparse infill: 7% `Cross Hatch`
- Top and bottom shell layers: 6 each
- Supports: off
- Brim: Auto Brim
- Prime/wipe tower: on for the color change

Use Bambu Studio's final **Preview** as the source of truth for the two-color
assignment. A headless slice can report only the first filament even when the
parts are mapped correctly in the project.

## Files

- [`print-files/extend-logo-coaster-black-white-x2d.3mf`](print-files/extend-logo-coaster-black-white-x2d.3mf) — ready-to-slice X2D project.
- [`print-files/extend-logo-coaster-base-black.stl`](print-files/extend-logo-coaster-base-black.stl) — black coaster body and raised rim.
- [`print-files/extend-logo-coaster-logo-white.stl`](print-files/extend-logo-coaster-logo-white.stl) — raised white logo part.
- [`source/extend-logo-reference.png`](source/extend-logo-reference.png) — supplied logo reference used for the complete outline.
- [`source/model.json`](source/model.json) — dimensions, construction, and profile metadata.
- [`images/model-preview.png`](images/model-preview.png) — color preview.
- [`images/finished-print.jpg`](images/finished-print.jpg) — finished-print photo.

The Extend name and logo are trademarks of Extend; see [`TRADEMARKS.md`](../../TRADEMARKS.md).
