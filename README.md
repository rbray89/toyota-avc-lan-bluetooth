# Toyota AVC LAN Bluetooth

Hardware and firmware for bridging Toyota AVC LAN vehicle bus to Bluetooth audio. This project allows streaming Bluetooth audio through a Toyota vehicle's factory head unit by interfacing with the AVC (Audio Video Controller) LAN protocol.

## Overview

The device sits between the Toyota head unit and its peripherals, translating AVC LAN protocol messages to control audio playback, while receiving audio commands via Bluetooth from a paired device (phone, etc.).

## Project Structure

```
├── code/               Firmware source and build files
│   ├── src/            C source files for the AVR microcontroller
│   │   ├── main.c      Entry point and initialization
│   │   ├── AVC.c/h     AVC LAN protocol implementation
│   │   ├── AVC_messages.c/h  Predefined AVC message commands
│   │   ├── bluetooth.c/h     Bluetooth module interface (AT commands)
│   │   ├── USART.c/h   UART communication
│   │   └── task_man.c/h  Task management/scheduler
│   ├── Makefile        AVR-GCC build configuration
│   └── .gitignore
├── eagle/              PCB design files (EAGLE CAD)
│   ├── AVC-LAN-2.sch   Schematic
│   ├── AVC-LAN-2.brd   Board layout
│   └── *.lbr           Library components
└── README.md
```

## Hardware

- **MCU**: ATmega168 running at 12 MHz
- **AVC LAN**: Direct bit-banged interface on PORTD (pins RI, TO, RE, TE)
- **Bluetooth**: UART-connected Bluetooth module configured via AT commands
- **Programmer**: USBtinyISP (configurable in Makefile)

## Firmware

### Building

Requires [AVR-GCC](http://www.nongnu.org/avr-libc/) toolchain and make.

```bash
cd code
make all
```

### Flashing

```bash
make program
```

### Source Files

- **AVC.c/h** - Implements the Toyota AVC LAN serial protocol, including bit-banged transmit/receive with acknowledgment handling, message queuing, and frame parsing
- **AVC_messages.c/h** - Predefined message templates for AVC LAN commands (device registration, audio control, volume, source selection, etc.)
- **bluetooth.c/h** - Manages the Bluetooth module via AT commands over UART: pairing, connection tracking, and audio playback control (play, pause, next, previous)
- **USART.c/h** - Polling-mode UART driver for Bluetooth communication
- **task_man.c/h** - Simple cooperative task scheduler with periodic timing
- **main.c** - Initializes peripherals, starts the task scheduler, and runs the main loop

## AVC LAN Protocol

The Toyota AVC LAN is a single-wire, half-duplex serial bus protocol used in Toyota/Plexus/Denso head units for communication between the main unit and external peripherals (DVD changers, subwoofers, etc). This implementation handles:

- Start bit detection and line busy checking
- Master/slave address framing with acknowledgments
- Variable-length data payload transfer
- Device registration and broadcast messages

## Bluetooth Control

The Bluetooth module supports audio playback commands mapped to AVC LAN messages, allowing phone audio controls to drive the factory head unit. Features include:

- Automatic device pairing (up to 3 remembered devices)
- Connection state tracking
- Play/pause, next/previous song commands
- Device ID reporting back over AVC LAN

## License

This project is licensed under the [GNU Lesser General Public License v3](https://www.gnu.org/licenses/lgpl-3.0.en.html).
