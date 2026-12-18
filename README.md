# Advent-Day-3

NFC business card PCB for Blueprint Advent, day 3.

## Schematic

![Schematic](images/schematic.png)

## PCB

Front:

![PCB front](images/pcb-front.png)

Back:

![PCB back](images/pcb-back.png)

## What I made my own

The back of the card has a Christmas SVG scene with pine trees, stars, and deer, plus my handle @avyuktjs. On the front I added a QR code that opens my GitHub profile, inside the antenna, plus the text "Hey yo lesgo" at the top and "Hello, star my repo on GitHub" at the bottom.

The circuit is the NFC tag from the guide: NT3H2111, 25 x 48 mm antenna, 220 nF capacitor, and an LED with a 47 ohm resistor on the harvested rail.

## Files

- KiCad project: `NFC-business-card-PCB.kicad_pro`
- Schematic: `NFC-business-card-PCB.kicad_sch`
- PCB: `NFC-business-card-PCB.kicad_pcb`
- BOM: `bom.csv`
- Gerbers: `gerbers.zip`

The antenna (AE1) is etched into the PCB copper, so it is not in the BOM.
