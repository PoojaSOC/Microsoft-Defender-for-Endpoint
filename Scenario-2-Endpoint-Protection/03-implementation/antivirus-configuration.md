
# Microsoft Defender Antivirus Configuration

## 1. Objective

The objective was to configure and verify Microsoft Defender Antivirus protection for the Windows pilot device as part of the endpoint protection exercise.

## 2. Pilot Scope

| **Item** | **Configuration** |
|---|---|
| Pilot device | WIN11-SOC-02 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Policy name | MDE-Windows-Pilot-Antivirus-Protection |
| Deployment scope | Controlled pilot group |

## 3. Antivirus Protection Settings

The following protection settings were reviewed and configured:

| **Security setting** | **Configuration** |
|---|---|
| Microsoft Defender Antivirus | Enabled |
| Real-time protection | Enabled |
| Behaviour monitoring | Enabled |
| Cloud-delivered protection | Enabled |
| Automatic sample submission | Enabled |
| Tamper Protection | Enabled |
| Antivirus mode | Normal |

## 4. Configuration Verification

PowerShell was used to verify the Defender Antivirus health and protection status.

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, BehaviorMonitorEnabled, IsTamperProtected, AMRunningMode
```

The results confirmed:

- AMServiceEnabled: True
- AntivirusEnabled: True
- RealTimeProtectionEnabled: True
- BehaviorMonitorEnabled: True
- IsTamperProtected: True
- AMRunningMode: Normal

## 5. Tamper Protection Validation

Tamper Protection was enabled and its behaviour was checked through the Windows Security interface.

During the local protection test, the Real-time protection setting displayed a message indicating that Tamper Protection was preventing changes. The toggle was greyed out and remained ON.

**Result:** The local protection test passed.

This demonstrated protection against changes to the tested Defender setting. It did not establish protection against every possible administrator action or bypass method.

## 6. EDR in Block Mode Review

EDR in Block Mode was reviewed in the Microsoft Defender portal.

**Final decision: Kept OFF.**

Microsoft Defender Antivirus was already running in Normal mode as the active antivirus solution. EDR in Block Mode was therefore not enabled in this pilot configuration.

This was a configuration decision, not a failed test.

## 7. Security Operations Access Review

The Microsoft Defender XDR role-management page was reviewed. The Roles page did not display role entries or user assignments in the lab environment.

No additional administrative permissions were assigned.

Recommended access principles include:

- Apply the Principle of Least Privilege.
- Give users only the permissions required for their responsibilities.
- Reserve administrative roles for authorised personnel.
- Avoid unnecessary Global Administrator access.

Role assignments could not be independently verified in this lab.

## 8. Implementation Outcome

The pilot device had Microsoft Defender Antivirus running in Normal mode, with real-time protection, behaviour monitoring, cloud-delivered protection and Tamper Protection enabled.

The local Tamper Protection test was successful. EDR in Block Mode was reviewed and deliberately left disabled.

The configuration was limited to the controlled pilot device rather than deployed across all organisational endpoints.

## 9. Evidence

### 9.1 Antivirus Policy Configuration

![Microsoft Defender Antivirus Policy Configuration](../screenshots-sanitised/02-MDE-Antivirus-Protection-Configuration.png)

### 9.2 Antivirus Policy Assignment

![Antivirus Policy Assignment Success](../screenshots-sanitised/06-Antivirus-Policy-Assignment-Success.png)

### 9.3 Pilot Security Group Membership

![Pilot Security Group Membership](../screenshots-sanitised/11-SG-MDE-Windows-Pilot-Membership.png)

### 9.4 Defender Antivirus Health Verification

![WIN11-SOC-02 PowerShell Evidence](../screenshots-sanitised/WIN11-SOC-02-PowerShell-Evidence.txt.png)

### 9.5 Tamper Protection Enabled

![Tamper Protection Enabled](../screenshots-sanitised/06-Tamper-Protection-Enabled.png)

### 9.6 Tamper Protection Validation

![Real-Time Protection Tamper Test](../screenshots-sanitised/06-Real-Time-Protection-Tamper-Test.png)

### 9.7 EDR in Block Mode Status

![EDR Block Mode Status](../screenshots-sanitised/06-EDR-Block-Mode-Status.png)

### 9.8 Defender Roles Review

![Microsoft Defender Roles Review](../screenshots-sanitised/06-Defender-Roles-Review.png)
