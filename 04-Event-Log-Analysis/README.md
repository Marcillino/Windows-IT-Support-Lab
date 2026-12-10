
# Windows System Event Log Analysis

## Scenario
Investigate Windows system errors and service startup
failures using Event Viewer and command-line diagnostic
tools.

## Tools Used
- Windows Event Viewer
- Windows Command Prompt (Administrator)
- Service Control Manager
- sc qc
- sc query
- dir

## Procedures and Results

### 1. Inspect System Event Logs
Opened Windows Event Viewer using `eventvwr.msc`
and navigated to Windows Logs > System.

### 2. Filter System Events
Filtered the system logs by:
- Critical
- Error
- Warning

Results:
- Total system events: 37,778
- Filtered events: 8,649

### 3. Investigate DistributedCOM Warnings
- Event ID: 10016
- Source: DistributedCOM
- Severity: Warning

Identified recurring Local Activation permission
warnings. Such warnings can occur by design and
do not necessarily require corrective action.

### 4. Investigate Service Startup Failure
- Event ID: 7000
- Source: Service Control Manager
- Service: AMDRyzenMasterDriverV20
- Severity: Error
- Error: The system cannot find the file specified.

### 5. Inspect Service Configuration
Command: `sc qc AMDRyzenMasterDriverV20`

Results:
- Service type: Kernel driver
- Startup type: Automatic
- Configured driver file: AMDRyzenMasterDriver.sys

### 6. Verify Service Status
Command: `sc query AMDRyzenMasterDriverV20`

Results:
- Service status: Stopped
- Windows exit code: 2 (0x2)
- Error classification: File not found

### 7. Verify Driver File Existence
Command:
`dir "C:\Windows\System32\AMDRyzenMasterDriver.sys"`

Results:
- Driver file exists
- File size: 48,328 bytes

Although the service reported a file-not-found
error, the configured driver file was present
during inspection.

Further investigation would be required to
determine the underlying cause.

## Conclusion
Successfully investigated Windows system logs,
identified a service startup failure, inspected
service configuration, and verified driver file
existence.

No system modifications were performed.

## Skills Demonstrated
- Windows Event Viewer
- System log analysis
- Event severity classification
- Service troubleshooting
- Driver diagnostics
- Root cause investigation
- Technical documentation

## Screenshots

### System Event Logs
![System Logs](system-event-logs.png)

### Filtered Event Logs
![Filtered Logs](filtered-event-logs.png)

### Service Startup Error
![Event Error](event-error-details.png)

### Service and Driver Diagnostics
![Service Diagnostics](service-diagnostics.png)
