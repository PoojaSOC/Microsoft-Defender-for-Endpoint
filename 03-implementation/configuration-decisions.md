# Configuration Decisions

## 1. Overview

During this practical exercise, I reviewed the endpoint configuration and completed the Microsoft Defender for Endpoint onboarding process.

This document records the configuration decisions and settings I worked with during the controlled lab.

## 2. Endpoint Configuration

I used a Windows virtual machine as the pilot endpoint.

The device was onboarded using the local onboarding script supplied for the lab.

After onboarding, I checked the device information in the Microsoft Defender portal.

## 3. Microsoft Defender Protection Settings

I enabled or checked the following Windows security settings during the exercise:

| Security setting | Lab status |
|---|---|
| Real-time protection | Turned on |
| Cloud-delivered protection | Turned on |
| Automatic sample submission | Turned on |

These settings help Microsoft Defender detect and respond to potential threats.

### Evidence – Microsoft Defender Protection Settings

The screenshot below shows the antivirus protection settings enabled during my practical lab exercise.

![Microsoft Defender protection settings](../screenshots-sanitised/scenario-1/09-Defender-Protection-Settings.png)

## 4. Onboarding Configuration

I used the local onboarding script rather than deploying the configuration across multiple devices.

This kept the exercise limited to the selected pilot endpoint.

The onboarding script required sufficient administrative privileges to complete successfully.

## 5. Security Decisions

I followed these security considerations during the exercise:

- Limit onboarding to the authorised lab endpoint.
- Keep onboarding keys and deployment packages confidential.
- Avoid sharing sensitive tenant or subscription information.
- Verify the device status in the Defender portal.
- Use a controlled test to check threat detection.

## 6. Advanced Feature Configuration

During the lab, I reviewed the following Microsoft Defender advanced features and recorded their configuration status.

### Intune Connection
![Intune connection status](../screenshots-sanitised/scenario-1/06.1-Intune-Connection-Disabled.png)

### Authenticated Telemetry
![Authenticated telemetry status](../screenshots-sanitised/scenario-1/06.2-Authenticated-Telemetry-Initial-Status.png)

### EDR in Block Mode
![EDR block mode status](../screenshots-sanitised/scenario-1/06.3-EDR-Block-Mode-Disabled.png)

### Live Response
![Live Response status](../screenshots-sanitised/scenario-1/06.4-Live-Response-Disabled.png)

### Tamper Protection
![Tamper Protection status](../screenshots-sanitised/scenario-1/06.5-Tamper-Protection-Enabled.png)

### Preview Features
![Preview features status](../screenshots-sanitised/scenario-1/06.6-Preview-Features-Initial-Status.png)

### Advanced Features Configuration Review

![Microsoft Defender advanced features configuration review](../screenshots-sanitised/scenario-1/09-MDE-Advanced-Features-Configuration-Review.png)
## 7. Items Requiring Further Validation

The following items should be checked and documented separately before treating the endpoint as fully protected:

- Confirm the final endpoint protection configuration.
- Review the device's security recommendations.
- Confirm the device tag and criticality settings, if required by the lab.
- Review available security alerts and device telemetry.
- Complete the planned offboarding and recovery validation, if required.

## 8. Related Documentation

- [Onboarding Steps](onboarding-steps.md)
- [Onboarding Method](../02-design/onboarding-method.md)
- [Test Plan](../04-validation/test-plan.md)
- [Evidence](../04-validation/evidence.md)

---

*This document records the settings and decisions observed during the training lab. Items requiring further validation are not presented as completed work.*
