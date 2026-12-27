# BLACKOUT

![BLACKOUT Banner](images/blackout-banner.svg)

**BLACKOUT** is a Bruce Firmware-flashed ESP32-WROOM-32U-based project that I made to give people learning penetration testing a suitable environment for wireless security research and hardware experimentation, similar in spirit to the Flipper Zero but at a fraction of the price.

BLACKOUT is based on an ESP32-WROOM-32U board from **Espressif Systems**.

> **Important:** BLACKOUT is a learning and experimentation project. Only test networks and devices that you own or have explicit permission to assess. Wireless disruption can affect other people's devices and communications, so use security-testing features only in controlled, authorized environments.

## Getting Started

The first step in making BLACKOUT is to flash it with Bruce Firmware using the [Bruce Web Flasher](https://bruce.computer/flasher).

Select the firmware build suitable for your board. For this project, I flashed it using the **CYD flasher build** because I paired the ESP32 with a TFT display.

## TFT Display Wiring

The TFT display is connected to the ESP32 as follows:

| TFT pin | ESP32 pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| CS | GPIO15 |
| RESET | EN |
| DC | GPIO2 |
| SDI (MOSI) | GPIO13 |
| SCK | GPIO14 |
| LED | GPIO21 |
| SDO (MISO) | GPIO12 |
| T_CLK | GPIO25 |
| T_CS | GPIO33 |
| T_DIN | GPIO32 |
| T_DO | GPIO34 |
| T_IRQ | GPIO35 |

Next, connect the board to USB and power it on. If the firmware build and display configuration are compatible, the screen should turn on and display the Bruce Firmware interface, including its shark logo.

## Adding the NRF24 Module

At this stage, the system can be used for Wi-Fi and Bluetooth security-research functions supported by the selected Bruce Firmware build and hardware configuration.

To experiment with compatible NRF24-based wireless communication, the project also includes an NRF24 module.

The wiring for that module is:

| NRF24 pin | ESP32 pin |
|---|---|
| GND | GND |
| VCC | 3V3 |
| CE | GPIO23 |
| CSN | GPIO27 |
| SCK | GPIO18 |
| MOSI | GPIO22 |
| MISO | GPIO19 |
| IRQ | Not connected |

This connects the NRF24 module to the ESP32 over SPI and provides hardware for experiments with compatible 2.4 GHz NRF24 devices. The NRF24 is a separate radio system from Wi-Fi and Bluetooth; its presence does not automatically add Wi-Fi or Bluetooth capabilities. Actual functionality depends on firmware support and testing.

## Portable Power System

To make the system portable and avoid needing a USB cable for power, I added a 1200 mAh LiPo battery, a TP4056 charging module, and an MT3608 voltage converter. The MT3608 is intended to provide a regulated 5 V supply to the ESP32 board.

The power connections are:

| Component | Pin | Connected to |
|---|---|---|
| LiPo battery | Positive | TP4056 B+ |
| LiPo battery | Negative | TP4056 B- |
| TP4056 | OUT+ | MT3608 VIN+ |
| TP4056 | OUT- | MT3608 VIN- |
| MT3608 | VOUT+ | ESP32 5V |
| MT3608 | VOUT- | Common GND |

**Power-safety note:** Check polarity and converter output with suitable test equipment before connecting the ESP32. Never apply 5 V to an ESP32 GPIO pin; GPIO pins are not 5 V tolerant. Confirm that the exact charging-board, battery, converter, and ESP32-board revisions are suitable for this arrangement before powering the project.

### Power Flow

![BLACKOUT power flow](images/blackout-power-flow.svg)

## Schematic

The project schematic is shown below.

![BLACKOUT schematic](images/blackout-schematic.png)

## Challenges I Faced

One of the problems I faced while making and simulating this project was component support. The ESP32-WROOM-32U development-board model I used is not always available in design tools, so finding or configuring the correct board representation can take some work.

These instructions describe my setup, but the exact pinout and wiring are not universal for every ESP32 board. Always check the pin labels and documentation for the specific board you are using.

Another challenge was getting the TFT touchscreen working. It took me a couple of tries to get the touch input working. The touch pins can have different configurations depending on the display, so check your display's pinout and controller before copying a wiring diagram. The configuration listed above is the one I used for this project.

### ESP32 Board Pin Configuration

![ESP32 board pinout](images/esp32-pinout.svg)

## Features

The features and experiments possible with BLACKOUT depend on the installed Bruce Firmware build, the connected hardware, and the configuration.

### 1. Wi-Fi Security Assessment

- Wi-Fi network discovery.
- Access-point identification.
- SSID and BSSID observation.
- Channel and signal-strength analysis.
- Wireless network reconnaissance.
- Assessment of wireless network configurations.
- Authorized security testing in a controlled lab environment, where supported.

### 2. Bluetooth Security Research

- Bluetooth device discovery, where supported.
- BLE device scanning.
- Observation of advertising information.
- Identification of nearby Bluetooth devices.
- BLE communication research, where supported.

### 3. NRF24 Wireless Research

- 2.4 GHz NRF24 communication experiments.
- Communication between compatible NRF24 modules.
- Wireless protocol experimentation.
- Packet-format and communication analysis in controlled environments.

**Note:** These are intended research areas, not a guarantee that every feature is currently working on this exact build. Features requiring additional hardware or firmware support should be treated as future work until tested. Do not use wireless testing to disrupt networks or devices that you do not own or have permission to test.

## Finished Project

Here are some images of the completed project:

![BLACKOUT finished project 1](images/finished_1.jpeg)

![BLACKOUT finished project 2](images/finished_2.jpeg)

![BLACKOUT finished project 3](images/finished_3.jpeg)

![BLACKOUT finished project 4](images/finished_4.jpeg)

This is pretty much it for the current version of BLACKOUT. My next goal is to design and build a 3D-printed case for the project.

---

*BLACKOUT is a personal electronics and learning project. Hardware and firmware support may vary, so verify compatibility before building or using the project.*
