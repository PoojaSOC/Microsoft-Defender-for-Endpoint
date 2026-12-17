# Endpoint Security Pilot Design

## 1. Introduction

For this project, I designed a controlled pilot to onboard a Windows endpoint to Microsoft Defender for Endpoint (MDE).

I chose a single authorised lab device so I could understand the onboarding process, investigate technical dependencies and verify the endpoint's visibility in the Microsoft Defender portal before considering a wider deployment.

## 2. Pilot Objectives

My objectives were to:

- Review Microsoft Defender for Endpoint onboarding prerequisites.
- Prepare an authorised Windows endpoint.
- Select an appropriate onboarding method.
- Complete endpoint onboarding.
- Verify device inventory and health status.
- Perform an authorised EICAR antivirus detection test.
- Document technical challenges and recommendations.


## Endpoint Onboarding Workflow

The following flowchart illustrates the onboarding and validation process I followed during my practical lab implementation.

```mermaid
flowchart TD
    A["Windows Pilot Endpoint"] --> B["Review Prerequisites"]
    B --> C{"Prerequisites Ready?"}

    C -->|No| D["Troubleshoot Windows Components"]
    D --> B

    C -->|Yes| E["Select Onboarding Method"]
    E --> F["Run Onboarding Script"]

    F --> G{"Onboarding Successful?"}

    G -->|No| H["Investigate Errors and Permissions"]
    H --> F

    G -->|Yes| I["Microsoft Defender Portal"]

    I --> J["Verify Device Inventory"]
    J --> K["Check Onboarding Status"]
    K --> L["Verify Device Health"]

    L --> M{"Device Active and Onboarded?"}

    M -->|No| N["Investigate Device Reporting"]
    M -->|Yes| O["Perform Safe EICAR Detection Test"]

    O --> P["Document Results and Evidence"]

    style A fill:#0078D4,color:#ffffff
    style I fill:#663399,color:#ffffff
    style O fill:#166534,color:#ffffff
    style P fill:#166534,color:#ffffff
```

## 3. Pilot Environment

| Component | Description |
|---|---|
| Environment | Pro Trainers Hub training lab |
| Endpoint | Authorised Windows virtual machine |
| Security platform | Microsoft Defender for Endpoint |
| Onboarding method | Lab-provided onboarding package and script |
| Administration | Windows PowerShell |
| Supporting tool | DISM |
| Validation | Defender portal and EICAR test |

## 4. Pilot Design Decisions

### 4.1 Single-device pilot

I selected one authorised Windows endpoint for the initial implementation.

This allowed me to focus on the onboarding process and troubleshoot technical dependencies without affecting other devices.

### 4.2 Onboarding approach

I used the Microsoft Defender for Endpoint onboarding package and script provided through the training lab.

During implementation, I encountered issues with Windows security components and administrative permissions. I investigated these issues before successfully running the onboarding script.

### 4.3 Validation approach

I planned to verify the onboarding outcome using:

- The onboarding script completion message.
- Device visibility in the Microsoft Defender portal.
- The device onboarding status.
- The device health state.

I also performed an authorised EICAR antivirus test to demonstrate antivirus detection behaviour.

## 5. Pilot Success Criteria

I considered the onboarding pilot successful when:

1. The onboarding script completed successfully.
2. The endpoint appeared in Defender device inventory.
3. The onboarding status displayed as Onboarded.
4. The device health state displayed as Active.
5. Microsoft Defender detected the EICAR test.

These outcomes were observed during my practical lab work.

## 6. Security Considerations

I kept the pilot limited to an authorised training device.

I treated the onboarding package, access key and tenant information as confidential and excluded them from my GitHub portfolio.

Only sanitised evidence will be published.

## 7. Recommendations Before Wider Deployment

Based on my practical experience, I recommend:

- Testing onboarding on additional authorised devices.
- Confirming operating system compatibility.
- Establishing a standard onboarding procedure.
- Monitoring device health and sensor reporting.
- Reviewing endpoint protection policies separately.
- Documenting offboarding and recovery procedures.

## 8. Related Documentation

- [Business Requirements](../01-requirements/business-requirements.md)
- [Project Assumptions](../01-requirements/assumptions.md)
- [Project Scope](../01-requirements/project-scope.md)
- [Architecture Diagram](architecture-diagram.md)
- [Onboarding Method](onboarding-method.md)
- [Onboarding Steps](../03-implementation/onboarding-steps.md)

## 9. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
