
# Windows Hardware Troubleshooting

## Scenario
An employee reports a potential hardware or driver
issue. The objective is to inspect hardware components,
identify device status, and examine driver information.

## Tools Used
- Windows Device Manager
- Device Properties
- Windows Driver Management

## Procedures and Results

### 1. Hardware Inspection
Opened Device Manager using `devmgmt.msc`.

Inspected the following hardware categories:
- Disk drives
- Display adapters
- Network adapters
- Processors
- Sound, video and game controllers

No yellow warning indicators were observed in the
inspected categories.

### 2. Disabled Network Adapter Investigation
Device: TP-Link Wireless N PCI Express Adapter

Identified a disabled network adapter and inspected
its device properties.

Result: This device is disabled (Code 22).

Determined that the device was disabled rather than
confirmed to be defective.

### 3. Working Network Adapter Verification
Device: Intel Wi-Fi 6E AX210 160MHz

Verified the device status through Device Manager.

Result: This device is working properly.

### 4. Driver Information Analysis
- Driver provider: Intel
- Driver version: 22.250.1.2
- Driver date: August 7, 2023
- Digital signer: Microsoft Windows Hardware
  Compatibility Publisher

Successfully located and documented installed driver
information.

## Conclusion
Successfully inspected hardware components, identified
a disabled network adapter, verified a functioning
adapter, and reviewed driver information.

No hardware or driver configuration changes were made.

## Skills Demonstrated
- Hardware diagnostics
- Device Manager administration
- Windows device error code identification
- Driver information analysis
- Network adapter troubleshooting
- Technical documentation

## Screenshots

### Device Manager Overview
![Device Manager](device-manager-overview.png)

### Disabled Network Adapter
![Disabled Adapter](disabled-adapter-status.png)

### Working Network Adapter
![Working Adapter](working-adapter-status.png)

### Driver Information
![Driver Information](driver-information.png)
