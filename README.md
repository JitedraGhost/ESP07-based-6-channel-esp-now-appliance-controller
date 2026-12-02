# ESP07-based-6-channel-esp-now-appliance-controller
The project is baswewd on solution of a problem that is controlling appliance via wireless switch which looks like a normal switch board but can be attached to any wall

# ESP32 Wireless Appliance Control System

## Project Overview

The ESP32 Wireless Appliance Controller is a microcontroller-based system designed to remotely control multiple electrical appliances using wireless communication.

The system consists of two independent units: a wireless transmitter built around an ESP32-C3 SuperMini and a receiver unit built around an ESP32 development board with six relay channels.

The transmitter sends wireless commands over Wi-Fi to the receiver, which processes the commands and switches the corresponding relays ON or OFF. This allows users to control appliances such as lights, fans, and other electrical devices without requiring physical switches or wired control connections between the transmitter and receiver.

## System Architecture

The project is divided into two main units:

### 1. Transmitter Unit – ESP32-C3 SuperMini

- ESP32-C3 SuperMini microcontroller.
- Physical home switch for appliance control.
- Wi-Fi-based wireless communication.
- Sends ON/OFF commands to the receiver.
- Compact and low-power hardware design.
- battery powered and deep sleep mode.
- led for status

### 2. Receiver Unit – ESP32 Development Board

- ESP32 development board.
- Six-channel relay module.
- Receives wireless commands from the transmitter.
- Processes commands and controls individual relay channels.
- Switches connected electrical appliances ON and OFF.

## Key Features

- **6-Channel Appliance Control:** Independently control six electrical appliances.
- **Wireless Communication:** Commands are transmitted over Wi-Fi.
- **Two-Microcontroller Architecture:** Separate transmitter and receiver units.
- **Remote Switching:** Control appliances without direct wired connections between the control unit and relay unit.
- **Multiple Appliance Support:** Suitable for lights, fans, and other electrical loads.
- **Expandable Architecture:** Additional control channels and features can be integrated.
- **Compact Transmitter:** ESP32-C3 SuperMini provides a small hardware footprint.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main receiver controller |
| ESP32-C3 SuperMini | Wireless transmitter |
| 6-Channel Relay Module | Appliance switching |
| Push Buttons | Manual ON/OFF commands |
| Power Supply | System power |

## Working Principle

1. The ESP32-C3 SuperMini reads the user's switch input.
2. When a switch is pressed, the transmitter generates the corresponding appliance control command.
3. The command is transmitted wirelessly over Wi-Fi.
4. The receiver ESP32 receives and processes the command.
5. The corresponding relay channel is activated or deactivated.
6. The connected appliance turns ON or OFF.

## Communication

The system uses Wi-Fi communication between the ESP32-C3 transmitter and ESP32 receiver.
it will use esp-now protocol

The wireless architecture eliminates the need for physical control wiring between the transmitter and receiver, making the system suitable for distributed appliance control and additionall the switch board can be attached to wall acting as real switch board.

## Technologies Used

- ESP32
- ESP32-C3 SuperMini
- Embedded C/C++
- Arduino IDE
- Wi-Fi communication
- GPIO interfacing
- Relay-based switching
- Wireless control systems

## Applications

- Smart home automation
- Wireless lighting control
- Fan speed-independent ON/OFF control
- Electrical appliance automation
- Wireless switch panels
- DIY IoT projects

## Future Improvements

- Mobile application control
- Two-way communication and relay status feedback
- Wi-Fi signal loss detection
- Automatic reconnection
- Appliance scheduling and timers
- Power consumption monitoring
- Over-the-air (OTA) firmware updates
- Encrypted communication and authentication

## Project Specifications

| Parameter | Description |
|---|---|
| Architecture | Transmitter–Receiver |
| Transmitter | ESP32-C3 SuperMini |
| Receiver | ESP32 Development Board |
| Switching Channels | 6 |
| Communication | Wi-Fi | esp-now]
| Output Control | 6-channel relay module |
| Control Type | Wireless ON/OFF |
| Development Environment | Arduino IDE |
| Programming Language | C/C++ |

---

**Project Category:** Embedded Systems / IoT / Home Automation  
**Controller Architecture:** Dual-Microcontroller Wireless System
