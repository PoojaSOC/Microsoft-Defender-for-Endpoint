
# Attack Surface Reduction (ASR) Configuration

## 1. Objective

The objective was to configure Microsoft Defender Attack Surface Reduction (ASR) rules to help protect the Windows pilot device against common attack techniques.

## 2. Pilot Scope

| Item | Configuration |
|---|---|
| Pilot device | WIN11-SOC-02 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Policy name | MDE-Windows-Pilot-ASR-Rules |
| Deployment scope | Controlled pilot group |

## 3. ASR Rules Selected

Seven ASR rules were selected and configured in **Audit mode**.

| No. | ASR protection rule | Mode |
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

Relevant sanitised screenshots should be stored in the `screenshots-sanitised/` folder:

- ASR policy configuration in Microsoft Intune.
- Seven selected ASR rules and their Audit mode settings.
- PowerShell output showing the ASR rule actions.
- Relevant ASR audit events, where available.
