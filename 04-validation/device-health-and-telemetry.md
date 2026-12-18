# Device Health and Telemetry Validation

## 1. Purpose

After onboarding the Windows endpoint, I reviewed its health information in Microsoft Defender for Endpoint.

The purpose was to check whether the device appeared active in the Defender portal and understand the importance of endpoint sensor health and security telemetry.

## 2. Device Health Check

I opened the Microsoft Defender portal and reviewed the device information.

The portal displayed:

| Item | Observed result |
|---|---|
| Device type | Workstation |
| Onboarding status | Onboarded |
| Health state | Active |
| Operating system | Windows 10 64-bit |
| Domain | Workgroup |

The Active health state indicated that the device was reported as active in the portal.

## 3. Endpoint Service Observations

During the initial diagnostics, I observed that the Sense and WinDefend services were stopped.

After preparing and onboarding the endpoint, I checked the device information in the Defender portal.

I understand that a device showing as Onboarded does not, by itself, prove that every protection component is healthy or that all expected telemetry is being received.

After preparing and onboarding the endpoint, I checked the device information in the Defender portal.

![Microsoft Defender sensor and antivirus status verification](../screenshots-sanitised/scenario-1/09-WIN11-SOC-01-Sensor-and-Antivirus-Verification.png)

I understand that a device showing as Onboarded does not, by itself, prove that every protection component is healthy or that all expected telemetry is being received.

### Evidence – Cloud Communication Verification

![Microsoft Defender cloud communication verified](../screenshots-sanitised/scenario-1/10-WIN11-SOC-01-Cloud-Communication-Verified.png)

## 4. Why Device Health and Telemetry Matter

Device health helps security teams understand whether an endpoint is communicating with the security platform.

Telemetry provides information about endpoint activity, which can help security analysts:

- Investigate suspicious activity.
- Review security events.
- Identify possible threats.
- Understand endpoint behaviour.
- Support incident investigations.

## 5. Further Validation

I performed a Microsoft Defender Quick Scan to check the endpoint for potential threats.

The quick scan completed successfully, and no threats were detected.

### Evidence – Microsoft Defender Quick Scan

![Microsoft Defender quick scan results](../screenshots-sanitised/scenario-1/03-WIN1-Defender-Quick-Scan-Results.png)

The following checks require further validation:

- Review device timeline events.
- Confirm that expected security telemetry is available.
- Review device alerts and recommendations.

## 6. Outcome

I confirmed that the onboarded device appeared in the Defender portal with an Active health state.

Additional sensor and telemetry checks remain separate validation activities.

## 7. Related Documentation

- [Pre-Onboarding Diagnostics](../03-implementation/pre-onboarding-diagnostics.md)
- [Onboarding Validation](onboarding-validation.md)
- [Expected vs Actual Results](expected-vs-actual-results.md)
- [Evidence Register](evidence.md)

---

*This document distinguishes the device health information observed in the portal from additional sensor and telemetry checks that require verification.*
