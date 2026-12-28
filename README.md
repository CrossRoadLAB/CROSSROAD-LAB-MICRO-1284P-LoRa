# CrossRoad LAB MICRO 1284P + LoRa

![Revision](https://img.shields.io/badge/revision-1.0-blue.svg) ![ATmega1284P-AU](https://img.shields.io/badge/ATmega1284P--AU-lightgrey.svg) ![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

**An open-source ATmega1284P development board with a LoRa radio and USB on board.**

It combines the ATmega1284P with an Ai-Thinker Ra-01 module (Semtech SX1278) for long-range, low-power wireless links. Once the bootloader is installed, sketches are uploaded over USB through the built-in CH340G.

![3D render of the MICRO 1284P + LoRa board](docs/images/render.jpg)

## Contents

- [Features](#features)
- [Microcontroller](#microcontroller)
- [Power supply](#power-supply)
- [Pinout](#pinout)
- [Getting started](#getting-started)
- [LoRa radio](#lora-radio)
- [Hardware](#hardware)
- [Gallery](#gallery)
- [Related projects](#related-projects)
- [License](#license)

## Features

- **ATmega1284P-AU** in a TQFP-44 package.
- **Ra-01 LoRa module** based on the SX1278, 410 to 525 MHz.
- **3.3 V / 5 V level shifting** on all the radio signals.
- **Radio power switch** to turn the module off when it is not needed.
- **Micro-USB port** with a CH340G converter and automatic reset.
- **32 I/O pins** on 2.54 mm headers: 24 digital and 8 analog. Six are shared with the radio.
- **On-board 5 V and 3.3 V regulators.**
- ICSP header, reset button, power, TX, RX and D13 LEDs.

## Microcontroller

| Parameter | Value |
| :--- | :--- |
| Microcontroller | ATmega1284P-AU |
| Clock | 16 MHz external crystal |
| Flash | 128 KB |
| SRAM | 16 KB |
| EEPROM | 4 KB |
| Digital I/O | 24, plus the 8 analog pins |
| Analog inputs | 8, 10-bit |
| PWM outputs | 8 |
| Timers | 2 × 8-bit, 2 × 16-bit |
| Serial interfaces | 2 × UART, 1 × SPI, 1 × I²C |
| I/O logic level | Board 5 V rail, about 4.3 V after the protection diodes |

## Power supply

Use **one** source at a time.

| Input | Voltage | Suitable for |
| :--- | :--- | :--- |
| `VIN` | **6.5 to 10 V** | All uses, **including the radio** |
| Micro-USB | 5 V | Programming and sketches that do not use the radio |

> [!CAUTION]
> **Do not exceed 10 V on `VIN`.** Earlier versions of this page gave a range of 7 to 35 V, which is wrong. The AMS1117 has an absolute maximum input of 15 V in the original manufacturer's datasheet, and a higher voltage can destroy the board.

> [!IMPORTANT]
> **Power the board from `VIN` when you use LoRa.** On USB power, the 3.3 V rail comes from the CH340G's internal regulator (pin V3) through a diode. That output is not designed to supply a radio, which draws about 93 mA when transmitting at 433 MHz.

## Pinout

![Pinout](https://user-images.githubusercontent.com/83240004/152228157-8160cfad-92df-4afd-95e5-13d73fd607e8.png)

| Pin | Port | Functions |
| :--- | :--- | :--- |
| D0 to D1 | PB0 to PB1 | Digital I/O |
| D2 | PB2 | INT2, AIN0, **LoRa DIO0** |
| D3 | PB3 | PWM (OC0A), AIN1, **LoRa RESET** |
| D4 | PB4 | PWM (OC0B), SPI SS, **LoRa NSS** |
| D5 | PB5 | SPI MOSI, **LoRa** |
| D6 | PB6 | PWM (OC3A), SPI MISO, **LoRa** |
| D7 | PB7 | PWM (OC3B), SPI SCK, **LoRa** |
| D8, D9 | PD0, PD1 | UART0 RX, TX, USB serial |
| D10, D11 | PD2, PD3 | UART1 RX1, TX1, INT0, INT1 |
| D12 | PD4 | PWM (OC1B) |
| D13 | PD5 | PWM (OC1A), on-board LED |
| D14 | PD6 | PWM (OC2B) |
| D15 | PD7 | PWM (OC2A) |
| **D16** | PC0 | **I²C SCL** |
| **D17** | PC1 | **I²C SDA** |
| D18 to D21 | PC2 to PC5 | Digital I/O, JTAG |
| D22 to D23 | PC6 to PC7 | Digital I/O |
| A0 to A7 | PA0 to PA7 | Analog inputs, digital I/O |

> [!WARNING]
> **Silkscreen error.** The `SCL` label on the top of the PCB is printed next to D18. The I²C clock is on **D16**, as shown in the schematic and in the table above. The `SDA` label next to D17 is correct.

## Getting started

### 1. Install MightyCore

1. In the Arduino IDE, open **File > Preferences** and add this address to **Additional Boards Manager URLs**:

   ```
   https://mcudude.github.io/MightyCore/package_MCUdude_MightyCore_index.json
   ```

2. Open **Tools > Board > Boards Manager**, search for **MightyCore** and install it.
3. Select these options in the **Tools** menu:

   | Option | Value |
   | :--- | :--- |
   | Board | ATmega1284 |
   | Variant | 1284P |
   | Clock | External 16 MHz |
   | Pinout | Standard pinout |

See the [MightyCore documentation](https://github.com/MCUdude/MightyCore) for the remaining options.

### 2. Burn the bootloader

A new ATmega1284P has no bootloader. This step is needed once.

1. Connect an ISP programmer to the **ICSP** header. An Arduino board running the *ArduinoISP* sketch also works: see the [Arduino guide](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/).
2. Select the programmer in **Tools > Programmer**.
3. Click **Tools > Burn Bootloader**.

| ICSP | Left column | Right column |
| :--- | :---: | :---: |
| Row 1 | MISO (pin 1) | 5V |
| Row 2 | SCK | MOSI |
| Row 3 | RES | GND |

### 3. Install the USB driver

The board uses a **CH340G**. Linux includes the driver. For Windows and macOS, download it from the manufacturer: [Windows](https://www.wch-ic.com/downloads/CH341SER_ZIP.html) · [macOS](https://www.wch-ic.com/downloads/CH34XSER_MAC_ZIP.html).

### 4. Upload a sketch

Connect the micro-USB cable, select the port in **Tools > Port** and click **Upload**. To test the board, blink the LED on pin `13`. Use the number in the sketch: `LED_BUILTIN` may refer to another pin in MightyCore.

## LoRa radio

LoRa (Long Range) is a spread-spectrum modulation that trades data rate for range and low power consumption. The range depends on the antenna, the radio settings and the surroundings.

> [!WARNING]
> **Always connect an antenna to `ANT` before transmitting.** Without one, the radio's output stage can be damaged. Use a 433 MHz antenna.

### Connections

The connections are already made on the board. Do not use these pins for other purposes while the radio is on.

| SX1278 signal | Board pin |
| :--- | :--- |
| NSS | D4 (SS) |
| MOSI | D5 |
| MISO | D6 |
| SCK | D7 |
| RESET | D3 |
| DIO0 | D2 (INT2) |

### Frequency

The Ra-01 covers **410 to 525 MHz**. It **cannot** operate on the 868 MHz or 915 MHz bands. Check which frequencies, power levels and duty cycles are allowed in your country.

### Library

1. Download [`Library/MICRO1284P+LoRa_Library.zip`](Library/MICRO1284P+LoRa_Library.zip).
2. In the Arduino IDE, choose **Sketch > Include Library > Add .ZIP Library**.
3. Move the **LoRa** switch to **ON** and connect the antenna.

The library is an adaptation of [arduino-LoRa](https://github.com/sandeepmistry/arduino-LoRa) by Sandeep Mistry. Its default pins already match this board, so `LoRa.setPins()` is not needed.

> [!IMPORTANT]
> The included examples come from the original library. Before using them, **change `915E6` to `433E6`** and remove any `LoRa.setPins()` call.

Minimal transmitter:

```cpp
#include <SPI.h>
#include <LoRa.h>

int counter = 0;

void setup() {
  Serial.begin(9600);

  if (!LoRa.begin(433E6)) {
    Serial.println("LoRa init failed. Check the LoRa switch.");
    while (true);
  }
}

void loop() {
  LoRa.beginPacket();
  LoRa.print("Packet ");
  LoRa.print(counter++);
  LoRa.endPacket();
  delay(5000);
}
```

## Hardware

The board has two layers and measures 104.1 × 55.9 mm.

| Top | Bottom |
| :---: | :---: |
| ![Top view](docs/images/render-top.jpg) | ![Bottom view](docs/images/render-bottom.jpg) |

### Schematic

![Schematic](docs/Schematic_CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.png)

### Files

| File | Contents |
| :--- | :--- |
| [`PCB/Gerber_CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.zip`](PCB/Gerber_CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.zip) | Gerber and drill files, ready for production |
| [`PCB/BOM_CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.csv`](PCB/BOM_CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.csv) | Bill of materials with LCSC part numbers |
| [`docs/3d/CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.glb`](docs/3d/CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.glb) | Detailed 3D model with textures |
| [`docs/3d/CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.step`](docs/3d/CrossRoad_LAB_MICRO_1284P_LoRa_Rev1.step) | CAD model for enclosure design |
| [`Library/MICRO1284P+LoRa_Library.zip`](Library/MICRO1284P+LoRa_Library.zip) | Arduino library for the radio |

The 3D models were generated from the Gerber files. In the STEP file the board outline and holes are exact, while components are simplified volumes. Check the dimensions of your parts before manufacturing an enclosure.

### Bill of materials

| Ref. | Component | Package | Qty | LCSC |
| :--- | :--- | :--- | :---: | :--- |
| ANT | Male pin header 1×1 | 2.54 mm | 1 | [C81276](https://www.lcsc.com/search?q=C81276) |
| C1, C2, C13, C14 | 22 pF capacitor | 0805 | 4 | [C105623](https://www.lcsc.com/search?q=C105623) |
| C3, C4, C8, C10, C11, C12, C15 | 100 nF capacitor | 0805 | 7 | [C1760](https://www.lcsc.com/search?q=C1760) |
| C5 | 100 µF capacitor | 1210 | 1 | [C394395](https://www.lcsc.com/search?q=C394395) |
| C6, C7 | 22 µF capacitor | 1206 | 2 | [C513771](https://www.lcsc.com/search?q=C513771) |
| C9 | 10 µF capacitor | 0603 | 1 | [C441753](https://www.lcsc.com/search?q=C441753) |
| D1, D2, D3, D4, D5, D6 | 1N4007F | SMAF | 6 | [C110856](https://www.lcsc.com/search?q=C110856) |
| H2 | Male pin header 2×3 | 2.54 mm | 1 | [C65114](https://www.lcsc.com/search?q=C65114) |
| H3 | Male pin header 1×22 | 2.54 mm | 1 | [C50981](https://www.lcsc.com/search?q=C50981) |
| H4 | Male pin header 1×24 | 2.54 mm | 1 | – |
| LED, ON, RX, TX | LED TJ-S2012SW8TGLC2R-A5 | 0805 | 4 | [C192318](https://www.lcsc.com/search?q=C192318) |
| Q1, Q2, Q3, Q4, Q5, Q8 | BSS138 | SOT-23 | 6 | [C78284](https://www.lcsc.com/search?q=C78284) |
| Q6, Q7 | DMG2305UXQ-7 | SOT-23 | 2 | [C508197](https://www.lcsc.com/search?q=C508197) |
| R1, R19, R20 | 10 kΩ resistor | 0805 | 3 | [C328381](https://www.lcsc.com/search?q=C328381) |
| R2, R3, R5, R6 | 220 Ω resistor | 0805 | 4 | [C352243](https://www.lcsc.com/search?q=C352243) |
| R4 | 1 kΩ resistor | 0603 | 1 | [C269704](https://www.lcsc.com/search?q=C269704) |
| R7, R8, R9, R10, R11, R12, R13, R14, R15, R16, R17, R18 | 10 kΩ resistor | 0603 | 12 | – |
| RESET | Tactile push button | 4.5 × 4.5 mm SMD | 1 | [C71849](https://www.lcsc.com/search?q=C71849) |
| U1 | ATMEGA1284P-AU | TQFP-44 | 1 | [C33575](https://www.lcsc.com/search?q=C33575) |
| U2 | AMS1117-5.0 | SOT-223 | 1 | [C351787](https://www.lcsc.com/search?q=C351787) |
| U3 | AMS1117-3.3 | SOT-223 | 1 | [C426566](https://www.lcsc.com/search?q=C426566) |
| U4 | CH340G | SOP-16 | 1 | [C14267](https://www.lcsc.com/search?q=C14267) |
| U5 | Ai-Thinker Ra-01 LoRa module | SMD, 16 pads | 1 | [C90040](https://www.lcsc.com/search?q=C90040) |
| U6 | 3-pin slide switch | THT | 1 | – |
| USB1 | Micro-USB connector | SMD | 1 | [C10418](https://www.lcsc.com/search?q=C10418) |
| X1 | 16 MHz crystal | HC-49S SMD | 1 | [C718667](https://www.lcsc.com/search?q=C718667) |
| X2 | 12 MHz crystal | HC-49S SMD | 1 | [C295091](https://www.lcsc.com/search?q=C295091) |

> [!NOTE]
> The render differs from the BOM in two points. It shows female headers on H3 and H4, where the BOM lists male ones: either type fits. It also shows a 433 MHz spring antenna on `ANT`, which is not included in the BOM.

## Gallery

| Detail | Back |
| :---: | :---: |
| ![Detail view](docs/images/render-detail.jpg) | ![Rear view](docs/images/render-back.jpg) |

## Related projects

| Project | Description |
| :--- | :--- |
| [MEGA 1284P](https://github.com/CrossRoadLAB/CrossRoad-LAB-MEGA-1284P) | Through-hole ATmega1284P board, easy to solder by hand |
| [MICRO 1284P](https://github.com/CrossRoadLAB/CROSSROAD-LAB-MICRO-1284P) | Compact SMD ATmega1284P board |
| [USB to Serial TTL](https://github.com/CrossRoadLAB/FTDI-USB-to-SERIAL-TTL) | USB to serial converter for programming the boards |
| [MightyCore Programmer](https://github.com/CrossRoadLAB/MightyCore-Programmer) | Arduino Uno shield for burning the bootloader on DIP-40 chips |

## License

Released under the [GNU General Public License v3.0](LICENSE).

The LoRa library is distributed under the MIT License, included in its ZIP file.

Designed by **CrossRoad LAB**
