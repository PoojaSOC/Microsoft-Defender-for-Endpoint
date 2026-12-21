# Microsoft Defender Antivirus Configuration

## 1. Objective

The objective was to configure Microsoft Defender Antivirus protection for the Windows pilot device as part of the Scenario 2 endpoint protection exercise.

## 2. Pilot Scope

| Item | Configuration |
|---|---|
| Pilot device | WIN11-SOC-02 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Policy name | MDE-Windows-Pilot-Antivirus-Protection |
| Deployment scope | Controlled pilot group |

## 3. Antivirus Protection Settings

The following protection settings were reviewed and configured for the pilot:

| Security setting | Configuration |
|---|---|
| Microsoft Defender Antivirus | Enabled |
| Real-time protection | Enabled |
| Behaviour monitoring | Enabled |
| Cloud-delivered protection | Enabled |
| Automatic sample submission | Enabled |
| Tamper Protection | Enabled |
| Antivirus mode | Normal |

## 4. Configuration Verification

The Windows pilot device was checked to confirm that the main Defender Antivirus protection components were enabled.

The PowerShell command below was used to review the device's antivirus status:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, BehaviorMonitorEnabled, IsTamperProtected, AMRunningMode
```

The reported results showed that the main antivirus protection components were enabled and Microsoft Defender Antivirus was running in Normal mode.

## 5. Implementation Outcome

The pilot antivirus configuration established a baseline of endpoint protection for the Windows device. Cloud-delivered protection and automatic sample submission were also enabled to support threat detection and protection.

The configuration was limited to the pilot scope rather than being deployed across all organisational devices.

## 6. Evidence

Relevant sanitised screenshots should be stored in the `screenshots-sanitised/` folder, including evidence of:

- Antivirus policy configuration.
- Real-time and behaviour monitoring status.
- Cloud-delivered protection and automatic sample submission.
- Defender Antivirus health on WIN11-SOC-02.
