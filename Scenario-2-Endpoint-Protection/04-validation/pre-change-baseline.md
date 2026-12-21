
# Microsoft Defender for Endpoint – Pre-Change Baseline

## 1. Objective

The objective was to review the existing security configuration of the Windows device `WIN11-SOC-01` before applying additional endpoint protection policies.

The assessment focused on Microsoft Defender Antivirus health, security intelligence, EDR sensor status and available security alerts.

## 2. Defender Antivirus Baseline Results

**Device:** `WIN11-SOC-01`

| **Setting**               | **Actual Result** | **Status** |
| ------------------------- | ----------------- | ---------- |
| AMRunningMode             | Normal            | Passed     |
| AMServiceEnabled          | True              | Passed     |
| AntivirusEnabled          | True              | Passed     |
| RealTimeProtectionEnabled | True              | Passed     |
| BehaviorMonitorEnabled    | True              | Passed     |

**Conclusion:**

Microsoft Defender Antivirus was operating in Normal mode during the baseline assessment.

The antivirus service, antivirus protection, real-time protection and behaviour monitoring were enabled.

## 3. Security Intelligence Baseline

| **Baseline Item**           | **Actual Result**          |
| --------------------------- | -------------------------- |
| Antivirus Signature Version | 1.467.51.0                 |
| Last Updated                | 17 December 2026, 11:32 AM |
| Signature Age               | 0 days                     |
| Status                      | Passed                     |

**Conclusion:**

Microsoft Defender security intelligence was recently updated. The signature age was zero days at the time of assessment.

## 4. EDR Sensor Baseline

| **Baseline Item** | **Actual Result**                            |
| ----------------- | -------------------------------------------- |
| Service Name      | Sense                                        |
| Display Name      | Windows Defender Advanced Threat Protection |
| Service Status    | Running                                      |
| Startup Type      | Automatic                                    |
| Result            | Passed – local check                         |

**Conclusion:**

The Microsoft Defender for Endpoint Sense service was running on `WIN11-SOC-01` during the baseline assessment.

The local service status confirms that the sensor service was running but does not independently prove cloud communication or successful portal reporting. Portal communication and device reporting were to be checked separately.

## 5. Additional Security Baseline Review

| **Baseline Item**        | **Actual Result**                                           | **Status**                   |
| ------------------------ | ----------------------------------------------------------- | ---------------------------- |
| Device onboarding        | Successfully onboarded to Microsoft Defender for Endpoint. | Passed – historical evidence |
| Current alerts           | Defender portal showed zero alerts at the time of review.   | Reviewed                     |
| Security recommendations | Not available in the lab portal during the assessment.      | Not available                |

Security recommendations could not be reviewed because the Recommendations section was not available in the lab tenant. This may have been related to licensing or tenant permissions.

## 6. Evidence Collected

The following screenshots were collected during the earlier onboarding and baseline assessment.

### 6.1 Defender Onboarding Success

![WIN11-SOC-01 Defender Onboarding Success](../screenshots-sanitised/03-WIN11-SOC-01-MDE-Onboarding-Success-sanitised.png)

### 6.2 Defender Antivirus Health Baseline

![WIN11-SOC-01 Defender Antivirus Health Baseline](../screenshots-sanitised/01-WIN11-SOC-01-Defender-Antivirus-Health-Baseline.png)

### 6.3 Security Intelligence Baseline

![WIN11-SOC-01 Security Intelligence Baseline](../screenshots-sanitised/02-WIN11-SOC-01-Security-Intelligence-Baseline.png)

### 6.4 EDR Sensor Status

![WIN11-SOC-01 EDR Sensor Status](../screenshots-sanitised/03-WIN11-SOC-01-EDR-Sensor-Status.png)


## 7. Baseline Assessment

The assessment confirmed that Microsoft Defender Antivirus was enabled and operating in Normal mode.

Real-time protection and behaviour monitoring were enabled, and security intelligence was recently updated.

The local EDR sensor service was running with Automatic startup. However, its running status alone did not confirm cloud communication.

The Defender portal displayed zero alerts at the time of review. Security recommendations were unavailable in the lab portal, so this area could not be fully assessed.

## 8. Conclusion

The initial security baseline showed that `WIN11-SOC-01` had the main Microsoft Defender Antivirus protections enabled and had previously been successfully onboarded to Microsoft Defender for Endpoint.

These results provide historical reference evidence of the earlier endpoint security configuration.

**Evidence limitation:** These screenshots and results relate to `WIN11-SOC-01`. They must not be treated as current validation results or the pre-change baseline for the Scenario 2 pilot device `WIN11-SOC-02`. Current connectivity to the new Defender tenant was not verified through this historical assessment.

Scenario 2 configuration and validation results for `WIN11-SOC-02` are documented separately in the relevant project files.
