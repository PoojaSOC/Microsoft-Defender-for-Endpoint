
# Cloud and Network Protection Configuration

## 1. Objective

The objective was to configure cloud-based protection and Network Protection to improve the Windows pilot device's ability to detect and respond to potentially harmful content and network activity.

## 2. Pilot Scope

| **Item**            | **Configuration**      |
| ------------------- | ---------------------- |
| Pilot device        | WIN11-SOC-02           |
| Security group      | SG-MDE-Windows-Pilot   |
| Management platform | Microsoft Intune       |
| Deployment scope    | Controlled pilot group |

## 3. Cloud-Delivered Protection

The following Microsoft Defender Antivirus settings were enabled:

| **Setting**                 | **Configuration** |
| --------------------------- | ----------------- |
| Cloud-delivered protection  | Enabled           |
| Automatic sample submission | Enabled           |

Cloud-delivered protection helps Microsoft Defender use cloud intelligence to identify emerging threats. Automatic sample submission allows relevant suspicious samples to be submitted for analysis, subject to the configured privacy and organisational settings.

## 4. Network Protection

Network Protection was configured in **Audit mode**.

Audit mode allows the organisation to observe network activity that may be blocked by Network Protection without actively blocking it.

This provides an opportunity to review potential business impact before considering enforcement.

## 5. Configuration Verification

The Windows pilot device's Defender Antivirus status was reviewed using PowerShell:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, BehaviorMonitorEnabled
```

The Network Protection policy configuration was reviewed in Microsoft Intune.

## 6. Implementation Outcome

Cloud-delivered protection and automatic sample submission were enabled. Network Protection was configured in Audit mode for the pilot environment.

These settings supported the layered endpoint security approach while allowing network activity to be assessed before enforcement.

## 7. Evidence

Store relevant sanitised screenshots in the `screenshots-sanitised/` folder.

### 7.1 Cloud-Delivered Protection and Security Intelligence

![Cloud-Delivered Protection and Security Intelligence](../screenshots-sanitised/07-02-Security-Intelligence-Update.png)

### 7.2 Network Protection Audit Mode Configuration

![Network Protection Audit Mode](../screenshots-sanitised/07-05-Network-Protection-Audit-Mode.png)

### 7.3 Network Protection Audit Mode Validation

![Network Protection Audit Mode Validation](../screenshots-sanitised/06-MDE-Network-Protection-Audit-Mode-Validation.png)

### 7.4 Defender Antivirus Status Verification

![Defender Antivirus PowerShell Evidence](../screenshots-sanitised/WIN11-SOC-02-PowerShell-Evidence.txt.png)
