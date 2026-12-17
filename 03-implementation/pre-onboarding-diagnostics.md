# Pre-Onboarding Diagnostics

## 1. Purpose

Before onboarding the Windows endpoint to Microsoft Defender for Endpoint, I performed initial checks to understand the endpoint's security status and identify any issues that could affect onboarding.

## 2. Initial Endpoint Checks

I used PowerShell to review the Microsoft Defender status and related Windows services.

The initial checks showed that several Defender components were not running.

Some of the results included:

| Component | Initial observation |
|---|---|
| AMServiceEnabled | False |
| AntivirusEnabled | False |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| WinDefend service | Stopped |
| Sense service | Stopped |
| SecurityHealthService | Running |
| WdNisSvc | Disabled |

These results helped me identify that the endpoint required further preparation.

## 3. Troubleshooting Performed

I investigated the endpoint configuration and prepared the required Microsoft Defender for Endpoint component.

I used the Windows DISM capability installation process to add the Microsoft Defender for Endpoint sensor capability.

I also checked the onboarding package and prepared the local onboarding script.

### Evidence – Group Policy Configuration

The Group Policy settings showed that the policy to turn off Microsoft Defender Antivirus was enabled. I identified this as a configuration issue during troubleshooting.

![Microsoft Defender Antivirus Group Policy setting](../screenshots-sanitised/scenario-1/06-Group-Policy-Defender-Antivirus-Disabled.png)

## 4. Administrative Privileges Issue

When I first ran the onboarding script, it reported an insufficient privileges issue.

I addressed this by running the script with sufficient administrative privileges.

The script then continued and completed the onboarding process successfully.

## 5. Key Learning

This exercise helped me understand why pre-onboarding checks are important.

Checking Defender services and endpoint components before onboarding can help identify configuration issues early and reduce troubleshooting time.

## 6. Related Documentation

- [Onboarding Steps](onboarding-steps.md)
- [Configuration Decisions](configuration-decisions.md)
- [Onboarding Validation](../04-validation/onboarding-validation.md)

---

*The observations in this document reflect the initial state of the training endpoint before successful onboarding.*
