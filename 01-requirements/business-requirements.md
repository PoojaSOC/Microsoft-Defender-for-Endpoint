# Business Requirements – Microsoft Defender for Endpoint

## 1. Business Background

For this practical project, I worked with a fictional organisation that wanted to improve the security and visibility of its Windows endpoints using Microsoft Defender for Endpoint (MDE).

The objective was to introduce endpoint security monitoring through a controlled pilot rather than immediately deploying the solution across the entire organisation.

During the lab, I worked through the endpoint onboarding process, investigated Windows security components and verified the device status through the Microsoft Defender portal.

## 2. Business Problem

An organisation needs visibility of its Windows devices and the ability to identify potential endpoint security threats.

Without centralised endpoint monitoring, security teams may find it difficult to identify device health issues, investigate security alerts and understand whether endpoints are successfully reporting security information.

I used the Microsoft Defender for Endpoint pilot to demonstrate how these challenges could be addressed.

## 3. Business Requirements

| ID | Business requirement | Expected outcome |
|---|---|---|
| BR-01 | Endpoint onboarding | Authorised Windows endpoint successfully onboarded |
| BR-02 | Device visibility | Endpoint visible in Microsoft Defender inventory |
| BR-03 | Device health monitoring | Device health and onboarding status available |
| BR-04 | Threat detection | Safe antivirus test detected |
| BR-05 | Endpoint protection | Selected protection settings enabled |
| BR-06 | Troubleshooting | Onboarding issues investigated and resolved |
| BR-07 | Security improvement | Recommendations documented for future deployment |

### Evidence – Successful Endpoint Onboarding

The Microsoft Defender Device Inventory confirms that the pilot endpoint WIN1 was successfully onboarded. The sensor health state is Active, and the onboarding status is Onboarded.

![Microsoft Defender Device Inventory](../screenshots-sanitised/scenario-1/06-WIN1-Onboarding-and-Sensor-Health.png)

### Evidence – Endpoint Protection Settings

The selected Microsoft Defender protection settings were enabled during the practical exercise.

![Microsoft Defender protection settings](../screenshots-sanitised/scenario-1/09-Defender-Protection-Settings.png)

## 4. Practical Implementation Observations

During my practical lab work, I identified several issues that needed to be resolved before onboarding could be completed.

Initially, some Defender-related Windows services were stopped, and the required Microsoft Windows Sense Client capability was not available.

I investigated these issues using Windows PowerShell and checked the relevant Windows services.

I then used DISM to install the required Windows capability and reran the onboarding script with sufficient administrative privileges.

The onboarding script eventually reported successful onboarding, and I confirmed that the device appeared in the Microsoft Defender portal.

The portal displayed:

- Onboarding status: Onboarded
- Device health state: Active

I also performed an EICAR antivirus test, and Microsoft Defender detected a threat.

![Microsoft Defender EICAR threat detection](../screenshots-sanitised/scenario-1/07-WIN11-SOC-01-EICAR-MDE-Timeline-Detection.png)

These observations demonstrated the importance of checking endpoint prerequisites and validating the result through the Defender portal rather than relying only on the onboarding script output.

## 5. Expected Business Outcomes

Based on the requirements, I identified the following expected outcomes:

- Improved visibility of the pilot Windows endpoint.
- Centralised access to device onboarding and health information.
- Demonstrated antivirus detection capability through a safe test.
- Better understanding of endpoint onboarding requirements.
- Documented troubleshooting procedures.
- Recommendations for improving endpoint security before production deployment.
- Device successfully onboarded.
- Endpoint protection settings enabled.
- Safe antivirus detection demonstrated.

## 6. Practical Recommendations

Based on my lab observations, I recommend the following before a production rollout:

1. Confirm Windows operating system and Microsoft Defender for Endpoint prerequisites.
2. Verify required Windows services and endpoint sensor health.
3. Test onboarding with a small group of authorised pilot devices.
4. Establish a process for monitoring device health and reporting status.
5. Validate endpoint protection policies independently.
6. Document troubleshooting, offboarding and recovery procedures.
7. Review security recommendations before expanding the deployment.

## 7. Related Project Documentation

- [Project Overview](../README.md)
- [Project Assumptions](assumptions.md)
- [Licensing and Prerequisites](licensing-and-prerequisites.md)
- [Project Scope](project-scope.md)
- [Pilot Design](../02-design/pilot-design.md)
- [Onboarding Steps](../03-implementation/onboarding-steps.md)
- [Validation Results](../04-validation/expected-vs-actual-results.md)

## 8. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.

Organisation, user and device references are fictional or sanitised. No confidential information or access credentials are included.
