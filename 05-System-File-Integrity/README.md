
# Windows System File Integrity

## Scenario
Investigate potential Windows system file corruption
using built-in diagnostic and system servicing tools.

## Tools Used
- Windows Command Prompt (Administrator)
- System File Checker (SFC)
- Deployment Image Servicing and Management (DISM)

## Procedures and Results

### 1. System File Integrity Verification
Command: `sfc /verifyonly`

Results:
- Verification completed at 100%.
- Windows Resource Protection detected integrity violations.
- No repairs were performed.

Diagnostic log: `C:\Windows\Logs\CBS\CBS.log`

### 2. Windows Component Store Health Check
Command: `DISM /Online /Cleanup-Image /CheckHealth`

Results:
- No component store corruption detected.
- Operation completed successfully.

### 3. Windows Component Store Health Scan
Command: `DISM /Online /Cleanup-Image /ScanHealth`

Results:
- Scan completed at 100%.
- No component store corruption detected.
- Operation completed successfully.

## Diagnostic Analysis
SFC identified integrity violations in protected
Windows system files, while DISM detected no
component store corruption.

These tools examine different aspects of Windows
system integrity.

## Recommended Next Steps
- Review the CBS diagnostic log.
- Run `sfc /scannow` to attempt repairs.
- Repeat integrity verification after repairs.

## Conclusion
Successfully performed Windows system integrity
diagnostics and identified an issue requiring
further investigation.

No repairs were performed during this exercise.

## Skills Demonstrated
- Windows system diagnostics
- System File Checker (SFC)
- DISM administration
- System corruption identification
- Diagnostic result interpretation
- Technical documentation

## Screenshots

### System File Checker
![SFC Results](sfc-results.png)

### DISM Health Diagnostics
![DISM Results](dism-results.png)
