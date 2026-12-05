# ESP32 Evil Twin Wi-Fi Detector

An ESP32-based defensive network security project that monitors nearby Wi-Fi networks and identifies potentially suspicious access points impersonating trusted network names.

The system uses previously observed Wi-Fi access-point identifiers to establish a baseline and compares subsequent scans against that baseline. Visual LED indicators and a local web dashboard provide detection status and event information.

## Project Overview

An Evil Twin attack involves a rogue wireless access point impersonating a legitimate Wi-Fi network. This project explores a basic defensive approach to identifying potentially suspicious access points through network scanning and identifier comparison.

The ESP32 periodically scans nearby Wi-Fi networks, checks networks matching configured trusted SSIDs, and flags access points whose observed MAC-address prefixes are not present in its learned baseline.

## Features

- Wi-Fi network scanning: Periodically scans nearby wireless networks.
- Trusted SSID monitoring : Checks networks matching a predefined list of trusted SSIDs.
- Baseline learning : Learns observed access-point MAC-address prefixes during its initial scanning phase.
- Suspicious network detection: Flags matching trusted SSIDs with previously unseen prefixes.
- LED indicators:Uses separate LEDs to indicate normal and alert states.
- Web dashboard: Hosts a local dashboard displaying monitoring status and detected events.
- Event logging: Maintains a rolling log of recent events.
- Automatic monitoring: Performs scans periodically without requiring manual intervention.

## Hardware Requirements

- ESP32 development board
- 2 LEDs
- 2 current-limiting resistors
- Breadboard
- Jumper wires
- USB cable for programming and power

## Hardware Connections

| Component | ESP32 GPIO |
| Safe status LED | GPIO 26 |
| Alert status LED | GPIO 27 |

Use appropriate current-limiting resistors with both LEDs.

## Software Requirements

- Arduino IDE
- ESP32 board support package
- ESP32 Arduino core libraries:
  - WiFi.h
  - WebServer.h

## How It Works

The project follows a simple monitoring workflow:

1. **Initialization:** The ESP32 initializes its LED indicators, Wi-Fi functionality, and local web server.
2. **Baseline learning:** During the initial scanning phase, it observes access points broadcasting configured trusted SSIDs and records their MAC-address prefixes.
3. **Continuous scanning:** The ESP32 periodically scans nearby Wi-Fi networks.
4. **Comparison:** Networks matching trusted SSIDs are compared against the learned identifier baseline.
5. **Alert generation:** A matching SSID with an unfamiliar recorded prefix is flagged as potentially suspicious.
6. **Status reporting:** LED indicators and the web dashboard display the current monitoring status and logged events.

## Web Dashboard

The ESP32 hosts a local web dashboard that provides information about:

- Current detection status
- Number of learned trusted prefixes
- Scan count
- System uptime
- Recent event logs

The dashboard refreshes automatically and can be accessed from a device connected to the ESP32's local access point.

Acess point name ESP32- Detector

The access-point password is configurable in the source code. Change the placeholder password before deployment.

## Detection Logic

The current implementation compares the first five octets of an access point's MAC address against the prefixes learned during initialization.

This is a heuristic approach rather than a definitive Evil Twin detection mechanism.

An unfamiliar identifier does not automatically mean an access point is malicious. Similarly, MAC-address spoofing or changes in legitimate network infrastructure may affect detection accuracy.

## Limitations

- Detection is based on SSID and observed MAC-address-prefix comparison.
- A legitimate access point may be flagged if its identifier was not included in the learned baseline.
- A rogue access point present during baseline learning may be incorrectly treated as trusted.
- MAC addresses can be spoofed.
- The system does not independently verify the legitimacy of an access point.
- Detection results should be treated as alerts for further investigation, not proof of an attack.

## Future Improvements

- Improve baseline management and trusted access-point verification.
- Add configurable trusted network profiles.
- Improve detection logic to reduce false positives.
- Introduce more detailed event classification.
- Expand dashboard functionality and monitoring information.
- Explore additional wireless security indicators.

## Project Structure

```text
ESP32--Evil-twin-detector/
│
├── ESP32_Evil_Twin_Detector_copy_20261031145354.ino
├── README.md
└── src/
    └── README.md
```

 Learning Outcomes

This project explores practical concepts involving:

- Wireless network security
- Evil Twin attack detection
- MAC address identification
- ESP32-based embedded systems
- Wi-Fi scanning and monitoring
- Basic web server implementation
- Defensive security monitoring

## Disclaimer

This project is developed for educational and defensive cybersecurity research. Its detection mechanism is experimental and should not be considered a complete wireless intrusion detection system.

---

**Built with:** ESP32 · Arduino C++ · Wi-Fi · Embedded Systems
