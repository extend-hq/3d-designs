# Printing the Extend logo

## Before you start

- Bambu Lab X2D with a 0.4 mm nozzle
- Clean build plate, preferably the Textured PEI Plate
- PLA loaded on the main nozzle or external spool
- Bambu Studio installed and signed in to the same account as the printer

The project does not require an AMS. The logo is a single color and uses the main nozzle.

## Bambu Studio

1. Open `print-files/extend-logo-fast-15mm-x2d.3mf`.
2. Confirm the printer is `Bambu Lab X2D 0.4 nozzle`.
3. Confirm the build plate matches the plate installed on the printer.
4. Leave the logo in the supplied orientation. The large face must be flat on the plate.
5. Confirm the process settings:
   - `0.24 mm Standard @BBL X2D`
   - 2 wall loops
   - 10% Grid infill
   - Supports off
   - Auto brim
6. Select **Slice plate**.
7. In Preview, move the layer slider and confirm the full outline and its two small connecting joins are present.
8. Select **Print plate**.
9. Select the X2D, map PLA to the main nozzle/external spool, and leave Auto Bed Leveling on.
10. If the dialog offers Flow Dynamics Calibration, leave it on for the first print.
11. Send the job and watch the first layer for lifting or dragging.

## If you use the STL

Import `print-files/extend-logo-fast-15mm.stl` into your slicer. Verify the dimensions are approximately 90 × 64.7 × 15 mm and orient the large logo face on the build plate. The supplied Bambu profile is a good starting point: 0.24 mm layers, 2 wall loops, 10% Grid infill, supports off, and an auto brim.

## After printing

1. Wait until the plate and model are cool.
2. Flex the plate gently to release the print.
3. Stand the logo on its short, flat bottom edge.

Do not touch the nozzle or build plate while hot.
