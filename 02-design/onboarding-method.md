# Onboarding Method

## 1. Overview

For this practical lab, I used the Microsoft Defender for Endpoint onboarding package provided for the controlled pilot environment.

The package included an onboarding script that I ran on the authorised Windows virtual machine to establish communication with Microsoft Defender for Endpoint.

## 2. Selected Onboarding Method

I selected the local script onboarding method supplied through the Microsoft Defender for Endpoint portal.

This method was suitable for the lab because:

- It allowed me to onboard a specific Windows endpoint.
- It was appropriate for a small, controlled pilot.
- It provided a straightforward way to apply the onboarding configuration.
- I could verify the device onboarding status in the Defender portal.

## 3. Other Onboarding Methods

Microsoft Defender for Endpoint supports different onboarding approaches depending on the organisation's environment and device management tools.

Examples include:

- Local script deployment.
- Microsoft Intune.
- Group Policy.
- Microsoft Configuration Manager.

  ![Microsoft Defender for Endpoint onboarding options](../screenshots-sanitised/scenario-1/02-MDE-Onboarding-Options.png)

For this practical exercise, I used the local script method rather than deploying onboarding across multiple devices.

## 4. Why This Method Was Appropriate

I used the local script method because the exercise involved onboarding an individual Windows virtual machine.

It allowed me to perform the onboarding process in a controlled environment and check the result before considering a wider deployment.

This approach also helped me understand the relationship between the Windows endpoint and the Microsoft Defender for Endpoint portal.

## 5. Security Considerations

During the onboarding process, I considered the following security requirements:

- Use an authorised lab device only.
- Run the onboarding script with the required administrative privileges.
- Keep the onboarding package and access key confidential.
- Do not upload access keys, tokens or onboarding packages to GitHub.
- Verify the device onboarding status in the Defender portal.

## 6. Verification

After running the onboarding script, I checked the Microsoft Defender portal.

The portal showed the Windows device with an **Onboarded** status and an **Active** health state.

Further validation and supporting evidence will be documented in the [Validation](../04-validation/test-plan.md) and [Evidence](../04-validation/evidence.md) documents.

### Evidence – Endpoint Onboarding Verification

![Microsoft Defender Device Inventory showing WIN1 Active and Onboarded](../screenshots-sanitised/scenario-1/06-WIN1-Onboarding-and-Sensor-Health.png)

## 7. Related Documentation

- [Pilot Design](pilot-design.md)
- [Architecture Diagram](architecture-diagram.md)
- [Implementation Steps](../03-implementation/onboarding-steps.md)
- [Project Scope](../01-requirements/project-scope.md)

---

*This documentation describes the onboarding method used in my controlled training lab. It does not represent a production-wide deployment.*
