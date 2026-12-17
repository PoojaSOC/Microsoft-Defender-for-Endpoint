# Endpoint Security Pilot Design

## 1. Introduction

For this project, I designed a controlled pilot to onboard a Windows endpoint to Microsoft Defender for Endpoint (MDE).

I selected a single authorised lab device so I could understand the onboarding process, investigate technical dependencies and verify the endpoint's visibility in the Microsoft Defender portal before considering a wider deployment.

## 2. Pilot Objectives

My objectives were to:

- Review Microsoft Defender for Endpoint onboarding prerequisites.
- Prepare an authorised Windows endpoint.
- Select an appropriate onboarding method.
- Complete endpoint onboarding.
- Verify device inventory and health status.
- Perform an authorised EICAR antivirus detection test.
- Document technical challenges and recommendations.

## 3. Pilot Scope and Configuration

| Pilot Item | Configuration |
|---|---|
| Pilot Name | MDE-Windows-Pilot |
| Pilot Scope | One authorised Windows lab device |
| Design Reference Device | WIN11-SOC-01 |
| Assigned User in Lab Scenario | Daniel Silva – Cybersecurity Analyst |
| Proposed Device Tag | MDE-PILOT-SOC |
| Environment | Pro Trainers Hub training lab |

**Practical Implementation Note:** The assignment identified WIN11-SOC-01 as the design reference device. However, the Defender portal displayed the actual lab device as WIN1, running Windows 10 (22H2, build 19045.2846). This difference is documented to distinguish the planned configuration from the observed lab environment.

The assigned user and proposed device tag represent design details and are not claimed as verified configuration unless supported by lab evidence.

![Windows pilot device identification](../screenshots-sanitised/scenario-1/05-WIN1-Device-Identification.png)

### Evidence – Actual Lab Device

The Microsoft Defender portal confirmed that the actual lab device was WIN1, with an Active health state and Onboarded status.

![Microsoft Defender device inventory showing WIN1 as Active and Onboarded](../screenshots-sanitised/scenario-1/06-WIN1-Onboarding-and-Sensor-Health.png)


## 4. Ownership Model

The proposed ownership model for the pilot is:

- **Pilot owner:** Cybersecurity team
- **Assigned user:** Daniel Silva – Cybersecurity Analyst (lab scenario)
- **Device administration:** Authorised IT administrator
- **Monitoring:** Security Operations Centre (SOC)

The cybersecurity team is responsible for monitoring the pilot and reviewing its results.

## 5. Endpoint Onboarding Workflow

The following flowchart illustrates the onboarding and validation process I followed during my practical lab implementation.

```mermaid

flowchart TD
    A["Prepare Windows Endpoint"] --> B["Check Prerequisites"]
    B --> C["Prepare Defender Components"]
    C --> D["Download Onboarding Package"]
    D --> E["Run Onboarding Script"]
    E --> F["Verify Device in Defender Portal"]
    F --> G["Check Device Health"]
    G --> H["Perform EICAR Test"]
    H --> I["Record Results and Evidence"]

    classDef process fill:#e8e5ff,stroke:#7563c7,color:#252044,stroke-width:1.5px
    class A,B,C,D,E,F,G,H,I process

```

## 6. Pilot Environment

| Component | Description |
|---|---|
| Environment | Pro Trainers Hub training lab |
| Endpoint | Authorised Windows virtual machine |
| Security Platform | Microsoft Defender for Endpoint |
| Onboarding Method | Lab-provided onboarding package and script |
| Administration | Windows PowerShell |
| Supporting Tool | DISM |
| Validation | Defender portal and EICAR test |

![WIN11-SOC-01 Windows virtual machine running](../screenshots-sanitised/scenario-1/02-WIN11-SOC-01-VM-Running.png)

## 7. Pilot Design Decisions

### 7.1 Single-Device Pilot

I selected one authorised Windows endpoint for the initial implementation.

This allowed me to focus on the onboarding process and troubleshoot technical dependencies without affecting other devices.

### 7.2 Onboarding Approach

I used the Microsoft Defender for Endpoint onboarding package and script provided through the training lab.

During implementation, I encountered issues with Windows security components and administrative permissions. I investigated these issues before successfully running the onboarding script.

### 7.3 Validation Approach

I verified the onboarding outcome using:

- The onboarding script completion message.
- Device visibility in the Microsoft Defender portal.
- The device onboarding status.
- The device health state.

I also performed an authorised EICAR antivirus test to demonstrate antivirus detection behaviour.

## 8. Pilot Success Criteria

I considered the main onboarding pilot successful when:

1. The onboarding script completed successfully.
2. The endpoint appeared in Defender device inventory.
3. The onboarding status displayed as Onboarded.
4. The device health state displayed as Active.
5. Microsoft Defender detected the EICAR test.

These outcomes were observed during my practical lab work.

Additional checks for connectivity, detailed sensor health and telemetry should be completed separately before considering a wider deployment.

## 9. Rollback Approach

The proposed rollback approach, if the pilot needs to be stopped, is:

1. Review the official Microsoft Defender for Endpoint offboarding procedure.
2. Obtain the required administrator approval.
3. Download the supported offboarding package from the Microsoft Defender portal.
4. Run the offboarding package on the authorised pilot device.
5. Verify the device's offboarding status in the portal.

Manual deletion of Defender services or registry entries will not be used as a rollback method.

**Status:** This is a proposed rollback plan. Offboarding was not recorded as a completed activity in this practical exercise.

## 10. Security Considerations

I kept the pilot limited to an authorised training device.

I treated the onboarding package, access key and tenant information as confidential and excluded them from my GitHub portfolio.

Only sanitised evidence will be published.

## 11. Deployment Limitations

The practical pilot was restricted to one authorised Windows lab device.

An organisation-wide deployment should not proceed until device health, connectivity, sensor reporting and security telemetry have been adequately validated.

The lab results should not be treated as proof of production readiness.

## 12. Recommendations Before Wider Deployment

Based on my practical experience, I recommend:

- Testing onboarding on additional authorised devices.
- Confirming operating system compatibility.
- Establishing a standard onboarding procedure.
- Monitoring device health and sensor reporting.
- Reviewing endpoint protection policies separately.
- Documenting offboarding and recovery procedures.
- Confirming device tagging and criticality requirements.

## 13. Expected Outcome

The expected outcome of the pilot design is a documented approach covering:

- Pilot scope and configuration.
- Ownership and responsibilities.
- Onboarding and validation criteria.
- Security considerations.
- Rollback approach.
- Recommendations before wider deployment.

## 14. Related Documentation

- [Business Requirements](../01-requirements/business-requirements.md)
- [Project Assumptions](../01-requirements/assumptions.md)
- [Project Scope](../01-requirements/project-scope.md)
- [Architecture Diagram](architecture-diagram.md)
- [Onboarding Method](onboarding-method.md)
- [Onboarding Steps](../03-implementation/onboarding-steps.md)
- [Onboarding Validation](../04-validation/onboarding-validation.md)

## 15. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
