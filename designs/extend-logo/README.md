# Extend logo

![Finished Extend logo print](images/finished-print.png)

A hand-sized, one-piece 3D print of the Extend logo. The logo prints flat on its large face, then stands vertically on the short, flat bottom edge.

## Quick start

For the simplest path, open [`extend-logo-fast-15mm-x2d.3mf`](print-files/extend-logo-fast-15mm-x2d.3mf) in Bambu Studio. It is configured for the Bambu Lab X2D with a 0.4 mm nozzle and Bambu PLA Basic.

1. Open the 3MF in Bambu Studio.
2. Confirm the X2D and the installed build plate are selected.
3. Leave the logo lying flat; do not rotate it upright before slicing.
4. Select **Slice plate** and review the preview.
5. Select **Print plate**, map PLA to the main nozzle/external spool, and keep Auto Bed Leveling enabled.
6. Watch the first layer. Let the plate and print cool before removal.

No AMS is required for the single-color project. Use the matching 15 mm STL if you are using another slicer or printer.

## Model and print profile

| Property | Value |
| --- | --- |
| Finished size | 90.0 × 64.7 × 15.0 mm |
| Geometry | One connected, watertight part |
| Print orientation | Large logo face flat on the build plate |
| Printer profile | Bambu Lab X2D, 0.4 mm nozzle |
| Filament | Bambu PLA Basic or compatible PLA |
| Layer height | 0.24 mm |
| Wall loops | 2 |
| Sparse infill | 10% Grid |
| Supports | Off |
| Brim | Auto brim |
| Local estimate | Approximately 1 h 30 min and 23 g of PLA |

The model is intentionally thinner than the 25 mm source version to reduce print time while keeping the logo self-supporting when displayed upright. The flat contact edge is approximately 10.7 mm wide and 15 mm deep.

## Files

- [`print-files/extend-logo-fast-15mm-x2d.3mf`](print-files/extend-logo-fast-15mm-x2d.3mf) — the ready-to-print Bambu Studio project used for the printed object.
- [`print-files/extend-logo-fast-15mm.stl`](print-files/extend-logo-fast-15mm.stl) — printer-agnostic mesh matching the supplied 15 mm project.
- [`source/extend-logo-flat-bottom-90mm.svg`](source/extend-logo-flat-bottom-90mm.svg) — editable 2D logo outline.
- [`images/model-preview.png`](images/model-preview.png) — design preview.
- [`images/finished-print.png`](images/finished-print.png) — finished-print photo.
- [`docs/printing.md`](docs/printing.md) — expanded setup and printing guide.

## Brand use

The Extend name and logo are trademarks of Extend. The repository license covers the files as stated in [`LICENSE`](../../LICENSE); it does not grant permission to use the marks as a brand or imply endorsement.
