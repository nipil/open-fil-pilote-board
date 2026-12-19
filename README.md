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

**REAL CONNECTIVITY OF SERIAL TO PARALLEL 74HC595N PINS**

- 595 pin 01 = QB = IO2_FP1N = to R5 = FP1 negative half
- 595 pin 02 = QC = IO3_FP2P = to R6 = FP2 positive half
- 595 pin 03 = QD = IO4_FP2N = to R7 = FP2 negative half
- 595 pin 04 = QE = IO5_FP3P = to R8 = FP3 positive half
- 595 pin 05 = QF = IO6_FP3N = to R9 = FP3 negative half
- 595 pin 06 = QG = IO7_FP4P = to R10 = FP4 positive half
- 595 pin 07 = QH = IO8_FP4N = to R11 = FP4 negative half
- 595 pin 08 = GND = 595 GND header
- 595 pin 09 = QH' = 595 OUT header = to lower board IN
- 595 pin 10 = /SRCLR = RST header = ESP32 GPIO 21 OUTPUT
- 595 pin 11 = SRCLK = 595 SC header = ESP32 GPIO 17 OUTPUT
- 595 pin 12 = RCLK = 595 LC header = ESP32 GPIO 18 OUTPUT
- 595 pin 13 = /OE = 595 OE header = ESP32 GPIO 23 OUTPUT
- 595 pin 14 = SER = 595 IN header =  to upper board OUT ... up to ESP32 GPIO 16 OUTPUT
- 595 pin 15 = QA = IO1_FP1P = to R4 = FP1 positive half
- 595 pin 16 = VCC = 595 VCC header

**IMPORTANT**:

- this schematic is an older revision without the multiplexer and connectors
- i lost the finalized one, sadly, and do not have the patience to re-make it
- this one is still interesting as it shows how the outputs "fil pilote" are indeed driven

Schematic

![](board-extension-THT_revision_0_pcb_schamtic_lost.svg)
