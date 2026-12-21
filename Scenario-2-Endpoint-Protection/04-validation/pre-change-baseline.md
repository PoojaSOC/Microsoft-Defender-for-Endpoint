# Microsoft Defender for Endpoint – Pre-Change Baseline

## 1. Defender Antivirus Baseline Results

**Device:** `WIN11-SOC-01`

| Setting | Actual Result | Status |
|---|---|---|
| AMRunningMode | Normal | Passed |
| AMServiceEnabled | True | Passed |
| AntivirusEnabled | True | Passed |
| RealTimeProtectionEnabled | True | Passed |
| BehaviorMonitorEnabled | True | Passed |

**Conclusion:**

Microsoft Defender Antivirus was operating in Normal mode during the baseline assessment.

The antivirus service, antivirus protection, real-time protection and behaviour monitoring were enabled.

## 2. Security Intelligence Baseline

- **Antivirus Signature Version:** 1.467.51.0
- **Last Updated:** 17 December 2026, 11:32 AM
- **Signature Age:** 0 days
- **Status:** Passed

**Conclusion:**

Microsoft Defender security intelligence was recently updated. The signature age was zero days at the time of assessment.

## 3. EDR Sensor Baseline

- **Service Name:** Sense
- **Display Name:** Windows Defender Advanced Threat Protection
- **Service Status:** Running
- **Result:** Passed

**Conclusion:**

The Microsoft Defender for Endpoint Sense service was running on `WIN11-SOC-01` during the baseline assessment.

Portal communication and device reporting were to be checked separately.

## 4. Baseline Scope and Evidence Limitation

These baseline results relate to `WIN11-SOC-01`.

They are historical baseline evidence and must not be treated as current validation results for the Scenario 2 pilot device, `WIN11-SOC-02`.

Scenario 2 configuration and validation results are documented separately in the relevant project files.
