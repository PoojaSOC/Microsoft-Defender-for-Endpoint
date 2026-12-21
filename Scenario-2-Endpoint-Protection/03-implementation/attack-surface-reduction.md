
# Attack Surface Reduction (ASR) Configuration

## 1. Objective

The objective was to configure Microsoft Defender Attack Surface Reduction (ASR) rules to help protect the Windows pilot device against common attack techniques.

## 2. Pilot Scope

| **Item** | **Configuration** |
|---|---|
| Pilot device | WIN11-SOC-02 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Policy name | MDE-Windows-Pilot-ASR-Rules |
| Deployment scope | Controlled pilot group |

## 3. ASR Rules Selected

Seven ASR rules were selected and configured in **Audit mode**.

| **No.** | **ASR protection rule** | **Mode** |
|---|---|---|
| 1 | Block Office apps from creating child processes | Audit |
| 2 | Block Office apps from injecting code into other processes | Audit |
| 3 | Block credential stealing from LSASS | Audit |
| 4 | Block executable content from email and webmail | Audit |
| 5 | Block potentially obfuscated scripts | Audit |
| 6 | Use advanced protection against ransomware | Audit |
| 7 | Block untrusted/unsigned processes from USB | Audit |

## 4. Reason for Using Audit Mode

Audit mode allows the organisation to monitor how ASR rules would respond to activity without actively blocking it.

This helps identify possible business application compatibility issues before moving selected rules into Block mode.

## 5. Configuration Verification

The ASR rule configuration was reviewed on the pilot endpoint using PowerShell.

The following commands were used:

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids

Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Actions
```

The reported action value `2` represented Audit mode for the selected rules.

## 6. Implementation Outcome

Seven selected ASR rules were configured in Audit mode for the Windows pilot environment.

The configuration provided visibility into potential attack surface reduction events while avoiding immediate disruption to normal business activities.

No ASR rules were changed to Block mode during this exercise.

## 7. Evidence

Relevant sanitised screenshots are stored in the existing `screenshots-sanitised/` folder.

### 7.1 ASR Policy Configuration

![Microsoft Defender ASR Policy Configuration](../screenshots-sanitised/08-MDE-ASR-Policy-Configuration.png)

### 7.2 ASR Policy Deployment Success

![ASR Pilot Device Deployment Success](../screenshots-sanitised/09-MDE-ASR-Pilot-Device-Deployment-Success.png)

### 7.3 ASR Per-Setting Deployment Status

![ASR Per-Setting Deployment Status](../screenshots-sanitised/10-MDE-ASR-Per-Setting-Deployment-Status.png)

### 7.4 ASR Rules Audit Validation

![ASR Rules Audit Validation](../screenshots-sanitised/10-MDE-ASR-Rules-Audit-Validation.png)

### 7.5 ASR Audit Events

![ASR Audit Events](../screenshots-sanitised/07-06-ASR-Audit-Events.png)

### 7.6 ASR Device Timeline

![ASR Device Timeline](../screenshots-sanitised/07-07-ASR-Device-Timeline.png)

### 7.7 ASR Policy Review

![ASR Policy Review](../screenshots-sanitised/ASR-Policy-Review.png)

### 7.8 PowerShell Configuration Evidence

![WIN11-SOC-02 PowerShell Evidence](../screenshots-sanitised/WIN11-SOC-02-PowerShell-Evidence.txt.png)
