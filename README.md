# TS-UNB Demokit
**Open-source Raspberry Pi Pico + HopeRF RFM69 breakout board for TS-UNB (ETSI TS 103 357), works with mioty® networks.**

It helps you get started evaluating TS-UNB and mioty® networks with very inexpensive and broadly available hardware.

> Formerly `mioty-demokit`. Renamed because mioty® is a registered trademark and this project is not affiliated with its owners. Board revision v0.2 has no mioty logo or name on the silkscreen; otherwise it is identical to v0.1 (same copper, mask and drill files). Old links redirect.
This project is provided as-is, without any support or warranty.

![Rendering](img/render.png)

# Overview
This is a simple breakout board with the following features:
- PIN-Headers fitting the Raspberry-Pi Pico 
- Footprint for the HopeRF69(H)CW module
- Resistor that can be used to keep the system alive when using a powerbank
- Two buttons
- Two GROVE connectors to support many external sensors for prototyping

# Schematics
![Rendering](img/schematics.png)

## Raspberry Pi Pinout

| Component | RPi Pin | GPIO | Function |
|-----------|---------|------|----------|
| RFM69HW SCK | 24 | GP18 | SPI Clock |
| RFM69HW MOSI | 25 | GP19 | Data to Radio |
| RFM69HW MISO | 21 | GP16 | Data from Radio |
| RFM69HW NSS | 22 | GP17 | Chip Select |
| RFM69HW RESET | 29 | GP22 | Reset Radio |
| RFM69HW GND | 23 | GND | Ground |
| RFM69HW 3.3V | 36 | 3V3 | Power |
| SW1 Button | 4 | GP2 | Button 1 |
| SW2 Button | 5 | GP3 | Button 2 |
| Grove I2C 3.3V | 6, 7 | GP4, GP5 | I2C (3.3V) |
| Grove I2C 5V / Analog 5V | 31, 32 | GP26, GP27 | I2C (5V) or Analog |
| 100Ω Resistor to GND | 20 | GP15 | Power Bank Keep-Alive |

![RPi Pinout](img/rpi-pinout.jpg)

# Software
Software for this project can be found here:
- [TS-UNB library for RPi Pico + HopeRF](https://github.com/mioty-iot/TS-UNB-Lib-Pico)
- [TS-UNB Pico End-Point example with the TS-UNB library](https://github.com/phaseshifted-iot/tsunb-pico-endpoint)
- [TsUnbUplink Arduino library](https://github.com/phaseshifted-iot/tsunb-uplink-arduino) (RP2040 support for this board is planned)

# How to get this Demo-Kit
Just order some pieces of this demo-kit from your favorite PCB manufacturer. It shouldn't cost you more than a couple of dollars.

The folder /kicad contains the files needed to open and modify this project on KiCAD.

If you don't want to deal with KiCAD, you can just use the files in the /export folder to order your PCB. Here is an example of how to order from PCBway:

1. Compress the content of the /export folder into a ZIP file
2. Upload the ZIP-File to PCBway.com (Upload Gerber files)
3. A 2-layers board should be detected. You can make custom changes (color, etc) or leave everything as default, then go ahead and order your PCB.
![PCBway](img/pcbway.png)

# How to Solder

## Components Needed

- **Antenna:** Either a coil antenna or an SMA antenna can be used (Connector_Coaxial:SMA_Molex_73251-2120_EdgeMount_Horizontal)
- **PIN Headers:** 2x20 PIN-headers 2.54mm for the Raspberry Pi Pico
- **Radio Module:** HopeRF RFM69(H)CW
- **R1:** Resistor 0805 100Ω
- **C1:** Decoupling capacitor 0805 0.1 µF
- **C2:** Decoupling capacitor 0805 1 µF
- **Buttons:** 5.2mm x 5.2mm (Button_Switch_SMD:SW_SPST_TL3342)
- **Grove:** Connector_JST:JST_PH_B4B-PH-K_1x04_P2.00mm_Vertical

# Finished Board
Done! Now you can start writing code and test your demokit!
![soldered example](img/soldered.jpg)

*Photo: v0.1 prototype; the old logo and tagline are covered in the photo, v0.2 no longer has them.*

# Trademarks
mioty® is a registered trademark of Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.; the mioty logo is a registered trademark of MIOTY Alliance e.V. This project is not affiliated with, endorsed by or certified by Fraunhofer, the MIOTY Alliance or Sisvel. "mioty" is used only to describe compatibility.
