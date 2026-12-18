# Expected vs Actual Test Results

## 1. Overview

I performed validation checks after onboarding the Windows endpoint to Microsoft Defender for Endpoint.

This document compares the expected outcomes with the results I observed during the practical lab.

## 2. Test Results

| Test ID | Validation activity | Expected result | Actual result | Status |
|---|---|---|---|---|
| TC01 | Run onboarding script | Script completes successfully | Script displayed "Successfully onboarded machine to Microsoft Defender for Endpoint." | Passed |
| TC02 | Check device inventory | Device appears in Defender portal | Device appeared in the Defender portal | Passed |
| TC03 | Check onboarding status | Device displays Onboarded | Portal displayed Onboarded | Passed |
| TC04 | Check device health | Device displays Active | Portal displayed Active | Passed |
| TC05 | Perform safe EICAR test | Defender detects the test file | Microsoft Defender detected a threat during the test | Passed |
| TC06 | Review protection settings | Selected protection settings are enabled | Real-time protection, cloud-delivered protection and automatic sample submission were turned on | Passed |
| TC07 | Check Defender sensor and antivirus status | Sensor and antivirus services are running | Sense service was Running, AMRunningMode was Normal, and antivirus and real-time protection were enabled | Passed |
| TC08 | Perform endpoint offboarding | Endpoint is successfully offboarded | Offboarding process completed successfully in the lab | Passed |
| TC09 | Perform endpoint re-onboarding | Endpoint can be onboarded again | Re-onboarding process completed successfully | Passed |
| TC10 | Verify endpoint recovery | Device returns to Active and Onboarded status | Defender portal displayed Active health state and Onboarded status | Passed |

## 3. Key Observations

### Successful Onboarding

The onboarding script completed successfully after I resolved an administrative privileges issue.

The Defender portal showed the device as onboarded.

### Device Health

The device inventory displayed an Active health state.

### Safe Detection Test

I used the EICAR test file as a safe antivirus detection test.

Microsoft Defender detected a threat during the exercise.

### Protection Settings

I turned on the following settings:

- Real-time protection
- Cloud-delivered protection
- Automatic sample submission

## 4. Items Requiring Further Validation

Although the main onboarding checks were successful, I have identified additional areas for review:

- Detailed alert and incident information.
- Device timeline and telemetry.
- Device tagging and criticality configuration, if required.
- Offboarding and recovery procedures.

These items should only be marked complete after the relevant checks and evidence are available.

## 5. Conclusion

The main onboarding validation checks were successful.

I confirmed that the Windows endpoint appeared in Microsoft Defender for Endpoint with an Onboarded status and an Active health state.

The safe EICAR test also resulted in a threat detection.

Further validation is required before treating every endpoint protection and recovery requirement as complete.

## 6. Related Documentation

- [Test Plan](test-plan.md)
- [Onboarding Steps](../03-implementation/onboarding-steps.md)
- [Configuration Decisions](../03-implementation/configuration-decisions.md)
- [Evidence](evidence.md)

---

*Results are based on observations from my controlled training lab. Additional validation items are not marked as completed.*
