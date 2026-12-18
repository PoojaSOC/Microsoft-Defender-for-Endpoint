# Project Scope – Microsoft Defender for Endpoint

## 1. Project Overview

This project focuses on the practical implementation of Microsoft Defender for Endpoint through a controlled endpoint security pilot.

I completed the first scenario of the Pro Trainers Hub Endpoint Security practical assignment, focusing on endpoint onboarding, device visibility, basic protection configuration and safe antivirus detection testing.

The implementation was performed in an authorised training lab environment.

## 2. In-Scope Activities

The following activities were included in my Scenario 1 implementation:

| Activity | Scope |
|---|---|
| Lab preparation | Review the authorised training environment |
| Prerequisite assessment | Investigate Windows and Defender requirements |
| Pilot design | Plan controlled endpoint onboarding |
| Onboarding method | Select and execute the onboarding script |
| Windows troubleshooting | Investigate services and install the required Windows capability |
| Endpoint onboarding | Successfully onboard the authorised Windows device |
| Device verification | Confirm device visibility in Defender portal |
| Health validation | Confirm Active health state and Onboarded status |
| Safe detection test | Perform EICAR antivirus detection testing |
| Protection settings | Enable selected antivirus protection settings |
| Documentation | Record implementation results and evidence |
| Advanced feature review | Review Defender advanced feature settings and record their status |
| Offboarding and recovery | Perform endpoint offboarding and re-onboarding validation |

## 3. Out-of-Scope Activities

The following activities are not claimed as completed within this Scenario 1 portfolio submission:

- Enterprise-wide endpoint deployment.
- Production device management.
- Full Attack Surface Reduction (ASR) implementation and validation.
- Complete network protection and PUA testing.
- Advanced EDR policy validation.
- Enterprise-wide security monitoring integration.
- Full production incident response implementation.

These activities may be considered in future practical exercises where applicable.

## 4. Project Deliverables

The expected project deliverables include:

- Business and technical requirements documentation.
- Endpoint pilot design and architecture diagram.
- Documented onboarding procedure.
- Configuration decisions and implementation record.
- Validation plan and actual results.
- Sanitised screenshots as supporting evidence.
- Troubleshooting documentation.
- Security recommendations and future improvements.

## 5. Success Criteria

I considered the following outcomes important for evaluating the pilot:

1. The onboarding script successfully completes.
2. The device appears in Microsoft Defender inventory.
3. The portal displays an Onboarded status.
4. The device health state displays Active.
5. Microsoft Defender detects the authorised EICAR test.
6. Implementation activities and limitations are documented accurately.
7. Advanced Defender feature settings are reviewed and documented.
8. Endpoint offboarding and recovery activities are tested and documented.

The onboarding and EICAR detection outcomes were observed during my lab work and are supported by the practical results recorded for this project.

## 6. Project Limitations

This was a controlled training lab, not a production deployment.

The results demonstrate the practical onboarding and testing activities completed in the lab. They do not establish that all enterprise endpoint protection controls are fully configured or that the environment is ready for production deployment.

### Evidence – EICAR Threat Detection

Microsoft Defender detected and prevented the EICAR test file. The detection events were recorded in the Defender device timeline.

![EICAR threat detection in Microsoft Defender](../screenshots-sanitised/scenario-1/07-WIN11-SOC-01-EICAR-MDE-Timeline-Detection.png)

## 7. Related Documentation

- [Business Requirements](business-requirements.md)
- [Project Assumptions](assumptions.md)
- [Licensing and Prerequisites](licensing-and-prerequisites.md)
- [Pilot Design](../02-design/pilot-design.md)
- [Implementation Steps](../03-implementation/onboarding-steps.md)
- [Validation Results](../04-validation/expected-vs-actual-results.md)

## 8. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
