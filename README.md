# Modvex - controller boards for vending and self-service machines

Modvex builds the boards and the firmware for water vending, snack, coffee and soda machines, self-service car wash bays, and the modules that add cashless payment and fiscalization to machines already in the field. Boards are supplied in batches to integrators and machine builders, with shipping across the EU.

This repository is a public overview of the Modvex product line: what each board does, which payment devices and protocols it supports, and where to find the full specification.

Website: https://modvex.net

## Find the right board

| You are building or retrofitting | Board or kit | Page |
|---|---|---|
| Water vending machine, water ATM, refill station, water kiosk | M-AQUA, AquaSync-25, Water Vending Kit | [Water vending solution](https://modvex.net/solutions/water-vending-machine/) |
| Snack, coffee or combo vending machine | M-VEND | [M-VEND](https://modvex.net/controllers/m-vend/) |
| Soda or carbonated water machine | M-SODA | [M-SODA](https://modvex.net/controllers/m-soda/) |
| Self-service car wash bay | Car Wash Bay Kit | [Car wash solution](https://modvex.net/solutions/self-service-car-wash/) |
| Cashless payment and fiscal receipts on an MDB machine | QRport MDB | [QRport MDB](https://modvex.net/controllers/qrport-mdb/) |
| Fiscalization of an existing vending machine | QRport Lite, FisLight | [QRport Lite](https://modvex.net/controllers/qrport-lite/), [FisLight](https://modvex.net/controllers/fislight/) |
| LED lighting or a LED matrix display in a machine | ESP-RGB-4-WS, ESP-Matrix | [ESP-RGB-4-WS](https://modvex.net/controllers/esp-rgb-4-ws/), [ESP-Matrix](https://modvex.net/controllers/esp-matrix/) |
| Gate or door access control | M-Gate Standard | [M-Gate Standard](https://modvex.net/controllers/m-gate-standard/) |
| Not sure which one fits | Selection guide | [Self-service station controller guide](https://modvex.net/solutions/self-service-station/) |

## Water vending machine controllers

### M-AQUA

Universal water vending controller.

| Parameter | Value |
|---|---|
| Payment methods | QR code, contactless (PayPass), bill acceptor, coin acceptor |
| Payment peripheral protocols | bPOS light, ccTalk, CCNET, pulse |
| Interfaces | RS-232, RS-485, Ethernet, Wi-Fi, Modbus |
| Digital I/O | 16 inputs, 11 outputs |
| Sensor inputs | 2 temperature, 2 analogue (AIN), flow meters, TDS |
| Display | Panel or LCD connection with on-screen QR code |
| Back office | Sales, tariffs and analytics in an operator account |
| Fiscalization | Cloud fiscal receipt services |

### AquaSync-25

Water vending controller with auto-calibration.

| Parameter | Value |
|---|---|
| Display | LCD 4x20 |
| Payment methods | QR code, CashCode, ccTalk, contactless (PayPass) |
| Connectivity | Wi-Fi, Ethernet |
| Water types | Plain fill, reverse osmosis (1-2 types) |
| Automation | Auto-calibration, filter monitoring |

### Water Vending Kit

Electronics kit for one water vending machine.

- M-AQUA controller.
- 3.5 inch capacitive touch display, 320x480, ESP32-S3 with Wi-Fi and Bluetooth, USB-C, enclosure included, module 94.5x62 mm.
- 4 Weidmuller DRIKIT 24VAC 1CO LD relay modules: 24 V AC coil, 1 changeover contact 10 A, status LED, screw terminals, DIN rail, 15.8 mm wide.
- Cloud operator account: sales, tariffs, telemetry, statistics.

## Vending machine controllers

### M-VEND

Universal vending machine controller for snack, coffee and combo machines.

| Parameter | Value |
|---|---|
| Payment methods | QR code, contactless (PayPass), bill acceptor, coin acceptor |
| Protocols and interfaces | bPOS light, ccTalk, CCNET, pulse, RS-232/RS-485, Ethernet, Modbus |
| Digital I/O | 16 inputs, 11 outputs |
| Display | Panel or LCD connection with on-screen QR code |
| Telemetry | Online monitoring and remote control |
| Software | Fiscalization, operator account, tariff management |

### M-SODA

Controller for soda and carbonated water machines.

| Parameter | Value |
|---|---|
| Functions | Syrup dosing, carbonation, multiple flavours |
| Payment methods | QR code, contactless (PayPass), bill acceptor, coin acceptor |
| Protocols and interfaces | bPOS light, ccTalk, CCNET, pulse, RS-232/RS-485, Ethernet, Modbus |
| Digital I/O | 16 inputs, 11 outputs |
| Sensor inputs | Temperature, level, flow meters |
| Software | Fiscalization, operator account, tariff management |

## Self-service car wash controller

### Car Wash Bay Kit

Electronics for one self-service car wash bay: time and programme tariffing, valves and high-pressure pump, QR and terminal payment, bill and coin acceptors, telemetry per bay.

| Parameter | Value |
|---|---|
| Kit contents | M-VEND controller, M-RELAYS 16-channel MOSFET relay driver, ESP-Matrix display controller |
| Payment methods | QR code, contactless via payment terminal, bill acceptor, coin acceptor |
| Outputs | 16 MOSFET channels that switch the coils of the bay relays and contactors |
| Relay link | Modbus RTU over RS-485 |
| Customer display | LED matrix controller, HUB75 panels, data from the controller over RS-232 |
| Connectivity | Ethernet, Wi-Fi |
| Fiscalization | Cloud fiscal receipt services, cash and cashless |
| Back office | Cloud operator account: sales, tariffs, telemetry, statistics |

## Cashless payment and fiscalization modules

### QRport MDB

MDB fiscalization gateway and MDB to RS-232 converter for coffee machines, coffee vending and any MDB vending machine.

| Parameter | Value |
|---|---|
| Bus protocol | MDB |
| MDB cashless level | Level 3 |
| Fiscalizes devices | Bill validators, coin changers, contactless readers |
| Payment types | Cash, cashless and QR |
| Fiscalization | Cloud fiscal receipt services |

### QRport Lite

Entry-level fiscalization module for vending and self-service equipment. Works with cloud fiscal receipt services.

### FisLight

Compact fiscal and serial bridge module.

| Parameter | Value |
|---|---|
| Serial channels | 2 UART (TX/RX per channel) |
| Control lines | IN and INH (inhibit) signal inputs |
| Connectors | 2 IDC-10 box headers, pin headers for service |
| Power | Onboard step-down converter, powered from the machine |
| Form factor | Narrow board, in-harness mounting |

## Lighting, display and access boards

- **ESP-RGB-4-WS** - four-channel LED controller: ESP32 module with Wi-Fi and Bluetooth, 4 PWM MOSFET outputs on heatsinks (RGBW or 4 single colours), WS281x pixel data channels, 12 V DC supply, pluggable screw terminals.
- **ESP-Matrix** - Wi-Fi matrix and I/O expansion board: ESP32 module, 2 driver or expander ICs on an IDC-10 header, 8-way pluggable terminal block, 12 V DC supply, narrow board for DIN-box or panel mounting.
- **M-Gate Standard** - entry-level gate and access control board: 4 digital inputs, 2 relay outputs, 12 V DC supply, UART-TTL header, 2 LCD panel connectors, socket for a plug-in wireless module.

## Guides

- [MDB protocol (Multi-Drop Bus): how it works](https://modvex.net/docs/mdb-protocol/) - 6-pin connector pinout, 9600 baud frame, device addresses, cashless levels 1-3, how to add a payment terminal.
- [ccTalk, CCNET and pulse: choosing the interface](https://modvex.net/docs/payment-peripheral-protocols/) - what each interface carries, where it is used and what it means for controller wiring.
- [Fiscalization for unattended machines](https://modvex.net/docs/fiscalization/) - cash versus cashless coverage, cloud receipt services and integration pitfalls.
- [Integration checklist](https://modvex.net/docs/integration-checklist/) - what to gather before specifying a board: machine type, existing payment devices, bus, sensors and volumes.

## FAQ

**Which controller do I need for a water vending machine?**
M-AQUA for a new build or a controller replacement. The Water Vending Kit adds a touch display and relay modules for one machine. AquaSync-25 suits a machine with an LCD 4x20 display and auto-calibration.

**How do I add card and QR payment to an existing MDB vending machine?**
QRport MDB connects to the MDB bus as a Level 3 cashless device and also fiscalizes bill validators, coin changers and contactless readers.

**Which bill and coin acceptors are supported?**
Devices with ccTalk, CCNET, bPOS light and pulse interfaces. See the [interface comparison](https://modvex.net/docs/payment-peripheral-protocols/).

**Can one controller run a car wash bay?**
Yes. The Car Wash Bay Kit combines the M-VEND controller with a 16-channel relay driver and a LED matrix display controller.

**Where are pinouts and firmware notes?**
They are sent on request per board revision: https://modvex.net/contacts/#request

## Languages

The website is available in English and Bulgarian (under /bg/). The car wash solution is also available in German: https://modvex.net/de/solutions/self-service-car-wash/

## Contact

https://modvex.net
