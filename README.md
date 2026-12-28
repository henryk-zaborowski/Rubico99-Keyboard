# Rubicō99 Keyboard

Geon F1-8X v2 inspired NKL (nav-key-less) keyboard.

Typing angle: 9°

[Rubicō99 PCB](https://github.com/henryk-zaborowski/Rubico99-PCB)

![Rubico99](images/Rubico99-FWKL.PNG)
![Rubico99](images/Rubico99-FWK.PNG)
![Rubico99](images/Rubico99-FBO.PNG)
![Rubico99](images/Rubico99-DB.PNG)
![Rubico99](images/Rubico99-DF.PNG)
![Rubico99](images/Rubico99-DFWR.PNG)

# Hardware

## Screws

| Qty | Screw | Standard | Where | Driven into |
|---|---|---|---|---|
| 7 | M2.5 × 6 socket head (button head also fits) | ISO 4762 / ISO 7380 | Plate tabs → top case rim | Top case |
| 3 | M2.5 × 6 socket head | ISO 4762 | Top ↔ bottom, front row (from below, under the front feet) | Top case |
| 3 | M2.5 × 20 socket head | ISO 4762 | Top ↔ bottom, back row (from below, under the back feet) | Top case |
| 6 | M3 × 14 countersunk hex socket | ISO 10642 | Back weights B1–B3 (10 mm thick), 2 each | Bottom case |
| 6 | M3 × 8 countersunk hex socket | ISO 10642 | Front weights F1–F3 (5 mm thick), 2 each | Bottom case |

Total: 13 × M2.5 and 12 × M3.

## Threads in the case

The script has one switch, `PRINT_PROTOTYPE`, at the top:

| | 3D-printed | Aluminium |
|---|---|---|
| M2.5 holes in the top case (7 tab + 6 top ↔ bottom) | 13 heat-set inserts, hole Ø3.6 | Tapped M2.5, drill Ø2.05 |
| M3 holes in the bottom case (weights) | 12 heat-set inserts, hole Ø4.0 | Tapped M3, drill Ø2.5 |

Heat-set insert lengths are limited by the hole depths:

| Insert | Hole depth | Max insert length |
|---|---|---|
| M2.5, plate tab holes | 6.0 mm | about 5.5 mm |
| M2.5, top ↔ bottom holes | 7.1 mm | about 6.5 mm |
| M3, back weights | 5.8 mm | about 5 mm |
| M3, front weights | 4.8 mm | about 4 mm |

Short (about 4 mm) inserts work everywhere.

## PCB

Rubicō99 Keyboard uses [Rubicō99 PCB](https://github.com/henryk-zaborowski/Rubico99-PCB)

## Other

Keyboard uses AKB Feet 15 × 5 × 1.7 mm (adhesive). (Sold by [CannonKeys](https://cannonkeys.com/products/akb-feet))

You will need 6 for the keyboard case and another 6 for the wristrest.

# CNC Fabrication

I have included production PDFs for manufacturing in JLCCNC.

PDFs are for threads placement/specification and for showing where are the cosmetic surfaces.

If You decide to use JLCCNC I highly recommend selecting 'strict' appearance option.

# License

© 2026 Henryk Zaborowski. The design files in this repository are licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
You may share and adapt them for non-commercial purposes, with attribution.
