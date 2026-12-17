# Microsoft Defender for Endpoint – Test Plan

## 1. Purpose

The purpose of this test plan is to verify that the Windows pilot endpoint was successfully onboarded to Microsoft Defender for Endpoint.

I used the Microsoft Defender portal and a controlled detection test to check the onboarding outcome.

## 2. Test Objectives

The main objectives were to:

- Confirm that the onboarding script completed successfully.
- Confirm that the device appeared in the Defender portal.
- Check the device onboarding status and health state.
- Perform a safe test to check whether Microsoft Defender detected a test threat.
- Record the results and identify any items requiring further validation.

## 3. Test Cases

| Test ID | Test description | Expected result |
|---|---|---|
| TC01 | Run the onboarding script | Script completes successfully |
| TC02 | Check the device in the Defender portal | Device appears in the device inventory |
| TC03 | Check onboarding status | Status displays Onboarded |
| TC04 | Check device health state | Device displays an Active health state |
| TC05 | Perform a safe detection test | Microsoft Defender detects the test file |
| TC06 | Review protection settings | Selected protection settings are turned on |
| TC07 | Check Defender sensor and antivirus status | Sense service is running and antivirus protection is enabled |

## 4. Test Environment

The tests were performed using the Windows virtual machine in the controlled training environment.

Microsoft Defender for Endpoint was used to review the device onboarding information.

## 5. Test Approach

I used the following approach:

1. Checked the onboarding script result.
2. Opened the Microsoft Defender portal.
3. Located the onboarded Windows device.
4. Reviewed its onboarding status and health state.
5. Performed a safe detection test using the EICAR test file.
6. Reviewed the protection settings used during the exercise.
7. Checked the Defender sensor service and antivirus protection status using PowerShell.

## 6. Test Evidence

I will use sanitised screenshots to support the test results.

The screenshots will be stored in the `screenshots-sanitised` folder and referenced in the [Evidence](evidence.md) document.

## 7. Items Requiring Further Testing

The following areas may require additional validation:

- Review detailed device telemetry and security events.
- Confirm device tagging and criticality settings, if required.
- Review alert details and remediation actions.
- Complete offboarding and recovery testing, if required by the exercise.

## 8. Related Documentation

- [Onboarding Implementation](../03-implementation/onboarding-steps.md)
- [Configuration Decisions](../03-implementation/configuration-decisions.md)
- [Expected vs Actual Results](expected-vs-actual-results.md)
- [Evidence](evidence.md)

---

*This test plan describes the validation activities for the controlled training lab. Expected results are not presented as actual results until verified.*
