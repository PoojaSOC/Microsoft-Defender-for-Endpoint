# Microsoft Defender for Endpoint – Offboarding and Recovery

## 1. Introduction

This document records the endpoint offboarding and recovery activities performed during Scenario 1 of the Pro Trainers Hub practical assignment.

The purpose was to understand how to offboard a Windows endpoint from Microsoft Defender for Endpoint and then restore its connection through the re-onboarding process.

The activities were performed in an authorised training lab environment.

## 2. Offboarding Purpose

Offboarding was performed to understand how a Windows endpoint can be disconnected from Microsoft Defender for Endpoint.

This exercise also helped me understand the importance of having a recovery process to restore endpoint protection and device visibility after offboarding.

## 3. Offboarding Implementation

I performed the endpoint offboarding activity using the Microsoft Defender for Endpoint offboarding package provided for the lab exercise.

The offboarding process was executed on the authorised Windows virtual machine.

The successful execution of the offboarding process was recorded as practical evidence.

### Evidence – Successful Offboarding

![Microsoft Defender for Endpoint offboarding success](../screenshots-sanitised/scenario-1/08-WIN11-SOC-01-MDE-Offboarding-Success.png)

## 4. Re-Onboarding and Recovery

After completing the offboarding activity, I performed the re-onboarding process to restore the endpoint's connection to Microsoft Defender for Endpoint.

I used the re-onboarding process provided in the lab environment and verified the result.

### Evidence – Successful Re-Onboarding

![Microsoft Defender for Endpoint re-onboarding success](../screenshots-sanitised/scenario-1/08.2-WIN11-SOC-01-MDE-ReOnboarding-Success.png)

## 5. Recovery Validation

After re-onboarding, I checked the endpoint status in the Microsoft Defender portal.

The device was visible in the portal, with its onboarding status showing Onboarded and its health state showing Active.

This confirmed that the endpoint had successfully returned to the Defender environment.

### Evidence – Recovery Verification

![Microsoft Defender device recovery status](../screenshots-sanitised/scenario-1/08.3-WIN11-SOC-01-MDE-Recovery-Active-Onboarded.png)

### Evidence – Offboarding Status Verification

![Microsoft Defender offboarding success and verification](../screenshots-sanitised/scenario-1/08-WIN11-SOC-01-MDE-Offboarding-Success-and-Verification.png)

## 6. Results

The offboarding and recovery exercise helped demonstrate the endpoint lifecycle process in Microsoft Defender for Endpoint.

The practical outcomes were:

- The endpoint offboarding process was successfully executed.
- The endpoint was re-onboarded after offboarding.
- The device was visible again in the Microsoft Defender portal.
- The onboarding status showed Onboarded.
- The device health state showed Active.

## 7. Security Considerations

- Offboarding should only be performed by authorised administrators.
- Offboarding packages and onboarding scripts should be handled securely.
- Endpoint protection and monitoring status should be checked after recovery.
- Re-onboarding should be validated in the Defender portal.
- Recovery activities should be documented for audit and troubleshooting purposes.

## 8. Conclusion

This practical exercise improved my understanding of Microsoft Defender for Endpoint offboarding and recovery.

It demonstrated the importance of validating endpoint status after re-onboarding to confirm that the device is visible and reporting its expected health and onboarding status.

All activities were performed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
