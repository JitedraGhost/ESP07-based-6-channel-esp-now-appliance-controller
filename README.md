# ESP07-based-6-channel-esp-now-appliance-controller

## Project Overview

This project is designed to solve a common problem: controlling household electrical appliances wirelessly using a switchboard that looks and functions like a conventional wall-mounted switchboard.

The system allows users to install a wireless switch panel anywhere on a wall without requiring physical control wiring between the switches and the appliance control unit.

The project consists of two independent units: a battery-powered wireless transmitter built around an ESP-07 module and a receiver unit built around another ESP-07 module with six relay channels.

The transmitter sends wireless commands to the receiver, which processes the commands and controls the corresponding relay channels to switch appliances ON or OFF.

## System Architecture

### 1. Transmitter Unit – ESP-07

- ESP-07 ESP8266 Wi-Fi module.
- Physical push-button switches arranged like a conventional switchboard.
- Wireless communication with the receiver.
- Sends ON/OFF commands for individual appliances.
- Battery-powered operation.
- Deep-sleep functionality for power optimization.
- LED status indication.
- Compact design suitable for wall mounting.

### 2. Receiver Unit – ESP-07

- ESP-07 ESP8266 Wi-Fi module.
- Six-channel relay module.
- Receives wireless commands from the transmitter.
- Processes commands and controls individual relay channels.
- Switches connected electrical appliances ON and OFF.

## Key Features

- **6-Channel Appliance Control:** Independently control six electrical appliances.
- **Wireless Communication:** Communicate between transmitter and receiver using Wi-Fi.
- **Wall-Mountable Wireless Switchboard:** Install the switch panel anywhere without running control wires.
- **Battery-Powered Transmitter:** Designed for portable, battery-powered operation.
- **Low-Power Design:** Uses ESP8266 deep-sleep capabilities.
- **Two-Microcontroller Architecture:** Separate transmitter and receiver units.
- **Multiple Appliance Support:** Suitable for lights, fans, and other electrical devices.
- **Expandable Architecture:** Additional wireless switches and control channels can be integrated.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP-07 ESP8266 | Wireless transmitter |
| ESP-07 ESP8266 | Receiver controller |
| 6-Channel Relay Module | Appliance switching |
| Push Buttons | Manual appliance control |
| Battery | Transmitter power supply |
| Power Supply | Receiver power supply |
| LED | Status indication |

## Working Principle

1. The ESP-07 transmitter monitors the physical switch inputs.
2. When a switch is pressed, the transmitter generates the corresponding appliance control command.
3. The command is transmitted wirelessly to the receiver.
4. The receiver ESP-07 processes the incoming command.
5. The corresponding relay channel is activated or deactivated.
6. The connected appliance turns ON or OFF.

## Communication

The system uses wireless Wi-Fi communication between two ESP-07 ESP8266 modules.

Since ESP8266 does not natively support ESP-NOW, the wireless communication implementation must use a compatible protocol such as UDP or a custom connectionless Wi-Fi protocol.

The wireless architecture eliminates the need for physical control wiring between the switchboard and relay controller.

## Technologies Used

- ESP-07 (ESP8266)
- Embedded C/C++
- Arduino IDE
- Wi-Fi communication
- GPIO interfacing
- Relay-based switching
- Deep-sleep power management
- Wireless control systems

## Applications

- Smart home automation
- Wireless lighting control
- Fan ON/OFF control
- Electrical appliance automation
- Wireless wall-mounted switchboards
- Battery-powered wireless switches
- DIY home automation projects

## Future Improvements

- Two-way communication and relay status feedback
- Low-battery detection
- Wireless switch pairing
- Multiple transmitter support
- Appliance scheduling and timers
- Power consumption monitoring
- Mobile application integration
- Secure wireless communication

## Project Specifications

| Parameter | Description |
|---|---|
| Architecture | Transmitter–Receiver |
| Transmitter | ESP-07 (ESP8266) |
| Receiver | ESP-07 (ESP8266) |
| Switching Channels | 6 |
| Communication | Wi-Fi (UDP/custom protocol) |
| Output Control | 6-channel relay module |
| Control Type | Wireless ON/OFF |
| Transmitter Power | Battery |
| Power Optimization | Deep Sleep |
| Development Environment | Arduino IDE |
| Programming Language | C/C++ |

---

**Project Category:** Embedded Systems / Wireless Home Automation

**Controller Architecture:** Dual ESP8266 Wireless System
