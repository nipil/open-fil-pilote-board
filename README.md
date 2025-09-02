# open-fil-pilote-board

Archive of the Gerber and BOM files of the PCB for the "open-fil pilote software"

https://github.com/nipil/open-fil-pilote-esp-idf

## Main board

Does power, safety, MCU, and connector to lower 595 output boards)

![](main-top.svg)

![](main-bottom.svg)

Files

- [Gerber main](Gerber_PCB-MAINBOARD-THT-DEVKIT_Y10_2022-05-07.zip)
- [BOM main](BOM_Open-Fil-Pilote_MAINBOARD-THT-DEVKIT_2022-05-07.csv)

Schematics

![](board-main-power.svg)

![](board-main-MCU.svg)


## Expansion board

Does output de-serialization, and half wave driving of "fil pilote" output

**IMPORTANT**:

- this PCB is the final one
- it drives 595 multiplexers of stacked expansion boards
- boards communicate serially and transmit power via aligned pin headers

![](ext-top.svg)

![](ext-bottom.svg)

Files

- [Gerber main](Gerber_PCB-EXT-THT_Y7_2022-05-07.zip)
- [BOM main](BOM_Open-Fil-Pilote-EXT-THT_2022-05-07.csv)

**IMPORTANT**:

- this schematic is an older revision without the multiplexer and connectors
- i lost the finalized one, sadly, and do not have the patience to re-make it
- this one is still interesting as it shows how the outputs "fil pilote" are indeed driven

Schematic

![](board-extension-THT_revision_0_pcb_schamtic_lost.svg)
