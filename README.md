# Microsoft Defender for Endpoint – Endpoint Security Implementation

## Project Overview

This project demonstrates a practical implementation of Microsoft Defender for Endpoint in an authorised Pro Trainers Hub training lab.

The project focuses on controlled endpoint onboarding, endpoint protection configuration, security validation, troubleshooting and remediation recommendations.

## Business Scenario

A fictional organisation wants to improve endpoint security and gain better visibility of its Windows devices using Microsoft Defender for Endpoint.

A controlled pilot was conducted to demonstrate endpoint onboarding and security monitoring capabilities.

## Project Objectives

- Prepare and onboard an authorised Windows endpoint.
- Establish device visibility in the Microsoft Defender portal.
- Verify device onboarding and health status.
- Configure selected endpoint protection settings.
- Perform a safe antivirus detection test.
- Document troubleshooting and security recommendations.

## Technologies Used

- Microsoft Defender for Endpoint
- Microsoft Defender Antivirus
- Microsoft Defender Portal
- Windows Virtual Machine
- Windows PowerShell
- DISM
- EICAR antivirus test

## Project Structure

- `01-requirements/` – Business requirements, assumptions, licensing and scope.
- `02-design/` – Pilot design, architecture and onboarding method.
- `03-implementation/` – Onboarding steps and configuration decisions.
- `04-validation/` – Test plan, results and evidence.
- `05-remediation/` – Security recommendations.
- `06-lessons-learned/` – Troubleshooting and future improvements.
- `screenshots-sanitised/` – Sanitised project evidence.

## Project Documentation

| Document | Description |
|---|---|
| [Onboarding Steps](03-implementation/onboarding-steps.md) | Practical endpoint onboarding process |
| [Onboarding Validation](04-validation/onboarding-validation.md) | Portal verification and onboarding results |
| [Detection Test](04-validation/detection-test.md) | Safe EICAR antivirus detection test |
| [Device Health and Telemetry](04-validation/device-health-and-telemetry.md) | Sensor and endpoint health checks |
| [Expected vs Actual Results](04-validation/expected-vs-actual-results.md) | Validation results |
| [Security Recommendations](05-remediation/security-recommendations.md) | Recommended security improvements |

## Verified Outcomes

- Endpoint onboarding script completed successfully.
- Device appeared in Microsoft Defender device inventory.
- Onboarding status displayed as Onboarded.
- Device health state displayed as Active.
- Microsoft Defender detected the EICAR antivirus test.
- Defender sensor service was verified as Running.
- Antivirus and real-time protection were verified as enabled.

## Security and Confidentiality

All work was completed in an authorised training lab environment.

Confidential information, tenant identifiers, subscription IDs, access keys and onboarding packages are excluded from this repository.

This project is for educational and professional development purposes.

## Future Work

- Continue with Scenario 2 – Endpoint Protection.
- Explore Microsoft Defender XDR investigations.
- Develop further skills in endpoint monitoring and incident response.

Scenario 2 will be documented separately after completion and validation.
