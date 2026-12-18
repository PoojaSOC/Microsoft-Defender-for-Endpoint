# Microsoft Defender for Endpoint – Safe Detection Test

## 1. Purpose

I performed a safe antivirus detection test using the EICAR test file.

The purpose was to check whether Microsoft Defender could identify a recognised antivirus test file on the Windows endpoint.

The EICAR test file is designed to test antivirus detection without using real malware.

## 2. Test Environment

| Item | Details |
|---|---|
| Security platform | Microsoft Defender |
| Endpoint | Windows pilot virtual machine |
| Test method | EICAR test file |
| Test type | Safe antivirus detection test |

## 3. Test Procedure

I used the EICAR test file in the controlled lab environment.

I then checked the endpoint's Microsoft Defender protection response to see whether the test file was detected.

## 4. Actual Observation

During the exercise, Microsoft Defender detected a threat.

This confirmed that the test file triggered an antivirus detection.

## 5. Expected vs Actual Result

| Item | Result |
|---|---|
| Expected result | Microsoft Defender detects the EICAR test file |
| Actual observation | Microsoft Defender detected a threat |
| Overall result | Detection observed |

## 6. Security Learning

This exercise helped me understand how security teams can use a recognised safe test file to check antivirus detection.

I also learned the importance of reviewing detection results rather than assuming that protection is working simply because a device is onboarded.

## 7. Evidence

Microsoft Defender detected the EICAR test file and recorded the detection event in the device timeline.

![EICAR threat detection in Microsoft Defender](../screenshots-sanitised/scenario-1/07-WIN11-SOC-01-EICAR-MDE-Timeline-Detection.png)

The screenshot provides supporting evidence of the antivirus detection observed during the lab.

### Evidence – EICAR Threat Quarantined

![Microsoft Defender EICAR threat quarantined](../screenshots-sanitised/scenario-1/06-WIN11-SOC-01-EICAR-Threat-Quarantined.png)

### Evidence – EICAR Threat Detection Notification

![Microsoft Defender EICAR threat detection notification](../screenshots-sanitised/scenario-1/10-EICAR-Threat-Detection-Notification.png)

### Evidence – Defender Protection History

![Microsoft Defender Protection History showing blocked threat](../screenshots-sanitised/scenario-1/11-Defender-Protection-History-Threat-Blocked.png)

### Evidence – EICAR Threat Detection Details

![Microsoft Defender EICAR threat detection details](../screenshots-sanitised/scenario-1/12-EICAR-Threat-Detection-Details.png)


## 8. Related Documentation

- [Test Plan](test-plan.md)
- [Expected vs Actual Results](expected-vs-actual-results.md)
- [Device Health and Telemetry](device-health-and-telemetry.md)
- [Onboarding Validation](onboarding-validation.md)

---

*This was a controlled antivirus test using the EICAR test file. No real malware was used.*
