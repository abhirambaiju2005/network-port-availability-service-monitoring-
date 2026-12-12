# Network Port Availability and Service Monitoring System

An ESP32-S3-based network monitoring solution designed to monitor TCP service availability, identify unexpected port-state changes, and maintain a persistent record of network service events.

## Project Overview

The Network Port Availability and Service Monitoring System is an embedded network monitoring solution developed using the ESP32-S3 microcontroller.

The system continuously checks configured TCP services across specified network hosts and identifies changes in their availability. It records service-state transitions with timestamps, provides network host discovery, and performs port-range auditing to identify accessible services.

Unlike conventional monitoring software that runs directly on a computer or server, this project uses a dedicated ESP32-S3 device as an independent network monitoring unit.

## Key Features

- **Wi-Fi Connectivity:** Scan available wireless networks, connect to a selected network, and retain connection credentials.
- **TCP Port Monitoring:** Continuously monitor configured hosts and their associated TCP services.
- **Service Availability Detection:** Identify when monitored services become unavailable or recover.
- **Unexpected Port Detection:** Detect ports that become accessible despite being configured as expected to remain closed.
- **Host Discovery:** Scan the local network to identify reachable hosts with selected TCP services.
- **Port-Range Auditing:** Scan a specified port range on a target host to identify open ports.
- **Banner Grabbing:** Capture available service banners to obtain additional information about responding services.
- **Event History:** Maintain a timestamped record of confirmed service-state changes.
- **Persistent Storage:** Preserve monitoring configurations and event history across device restarts using ESP32 flash storage.
- **CSV Export:** Export recorded monitoring events through the serial interface.
- **Availability Statistics:** Display service status, time since the last change, and availability percentage.
- **False-Positive Reduction:** Use consecutive confirmation checks to avoid treating a single failed connection as a genuine service outage.
- **Wi-Fi Loss Protection:** Pause monitoring when the ESP32 loses its own network connection to avoid recording false service failures.

## Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32-S3 Development Board | Main monitoring controller |
| LED | Wi-Fi connection status indicator |
| 220–330 Ω Resistor | LED current limiting |
| USB Cable | Power supply and serial communication |
| Wi-Fi Router / Mobile Hotspot | Network connectivity |

## Software and Technologies

| Technology | Application |
|---|---|
| Arduino IDE | Firmware development and uploading |
| ESP32 Arduino Core | Microcontroller programming |
| C++ | Firmware implementation |
| WiFi Library | Wireless connectivity and TCP client connections |
| Preferences (NVS) | Persistent configuration storage |
| LittleFS | Event history storage |
| NTP | Time synchronization |
| Serial Monitor | Configuration and monitoring interface |

## System Architecture

The project follows a modular embedded monitoring architecture.

```text
             Wi-Fi Network
                   |
                   |
              ESP32-S3
                   |
        +----------+----------+
        |                     |
   Wi-Fi Manager        Configuration
        |                  Storage
        |                  (NVS)
        |
   Monitoring Engine
        |
        |
   TCP Port Probing
        |
        |
   Service State Analysis
        |
        |
   Event Classification
        |
        +-------------------+
        |                   |
   Serial Monitor       Event History
                           |
                        LittleFS
                           |
                       CSV Export
```

## Monitoring Methodology

The monitoring engine performs scheduled TCP connection attempts to configured host-and-port combinations.

Each service is evaluated according to its configured expected state:

- **OPEN:** The TCP port accepts a connection.
- **CLOSED:** The TCP connection attempt does not succeed.

The system uses a debounce mechanism requiring two consecutive identical results before accepting a service-state transition.

This reduces false alarms caused by temporary connection failures.

### Event Classification

| Condition | Event |
|---|---|
| Initial state matches expected state | BASELINE OK |
| Expected-open service is unavailable | SERVICE DOWN |
| Previously unavailable service responds again | RECOVERED |
| Expected-closed port becomes accessible | UNEXPECTED OPEN |
| Unexpectedly open port closes again | BACK TO EXPECTED |

## Main Menu Functions

The firmware provides a 15-option serial-menu interface.

| Option | Function |
|---|---|
| 1 | Hardware Information |
| 2 | Scan Wi-Fi Networks |
| 3 | Connect to Wi-Fi |
| 4 | Network Information |
| 5 | Discover Hosts on the Network |
| 6 | Start / Stop Monitoring |
| 7 | Add Host |
| 8 | Add Service to a Host |
| 9 | Remove Host |
| 10 | Show Service Status |
| 11 | View Change History |
| 12 | Export History as CSV |
| 13 | Clear All Configuration |
| 14 | Disconnect from Wi-Fi |
| 15 | Port-Range Audit Scan |

## Technical Specifications

| Parameter | Configuration |
|---|---|
| Microcontroller | ESP32-S3 |
| Maximum Configured Hosts | 16 |
| Maximum Services per Host | 8 |
| Monitoring Protocol | TCP |
| Normal Check Interval | 5 seconds per service |
| Pending Change Recheck | 1 second |
| TCP Connection Timeout | 500 ms |
| State Confirmation | 2 consecutive results |
| Wi-Fi Reconnection Interval | 10 seconds |
| In-Memory Event History | 100 events |
| Persistent History | LittleFS |
| History File Rotation | 32 KB |
| Serial Communication | 115200 baud |
| Status Indicator | GPIO 4 |

## Storage and Event Logging

The system uses two storage mechanisms:

**1. Non-Volatile Storage (NVS)**

Used to preserve:
- Wi-Fi credentials.
- Configured network hosts.
- Associated TCP services.
- Expected service states.

**2. LittleFS**

Used to maintain timestamped CSV event records.

The history is retained across reboots. When the active history file exceeds 32 KB, it is rotated to an older file to control flash storage usage.

## Applications in Cybersecurity

The project demonstrates practical applications of network service monitoring and attack-surface awareness.

Potential applications include:

- Monitoring the availability of critical network services.
- Identifying unexpected open ports.
- Detecting service interruptions and recoveries.
- Identifying changes in network exposure.
- Performing basic network reconnaissance on authorized hosts.
- Supporting continuous network security monitoring.

## Digital Forensics Relevance

The system also demonstrates how independent network monitoring can support digital forensic investigations.

Its timestamped event history can help:

- Reconstruct service availability timelines.
- Identify when a monitored service became unavailable.
- Identify when an unexpected TCP port became accessible.
- Correlate service-state changes with host and network logs.
- Preserve monitoring records independently of the monitored computer.

**Note:** This prototype is a monitoring and triage tool, not a forensic-grade evidence acquisition system. Its logs do not currently provide cryptographic integrity verification or tamper protection.

## Limitations

- Monitoring is limited to TCP connection availability.
- It does not inspect packet contents or application-level health.
- Closed and filtered ports may appear identical.
- Short-lived service interruptions may be missed between checks.
- Monitoring depends on the ESP32's Wi-Fi connectivity.
- Host discovery is limited to selected TCP ports.
- Banner capture depends on whether a service provides a readable banner.
- Event history is subject to finite flash storage.
- Logs are not cryptographically protected.

## Ethical and Legal Considerations

This project is intended for educational, laboratory, and authorized network-monitoring purposes.

Host discovery and port-range auditing should only be performed on systems and networks owned by the operator or for which explicit authorization has been obtained.

## Future Improvements

Potential enhancements include:

- Cryptographic hashing of event logs using SHA-256.
- Remote event forwarding to a centralized monitoring platform.
- Improved timestamp verification.
- Authentication and access control for configuration.
- Enhanced service identification and reporting.
- Extended storage and historical analysis capabilities.

## Author

**Abhiram Baiju**

M.Sc. Digital Forensics and Information Security  
JAIN School of Sciences

## Project Focus

Embedded Systems | Network Monitoring | TCP Service Availability | Cybersecurity | Digital Forensics | ESP32-S3
