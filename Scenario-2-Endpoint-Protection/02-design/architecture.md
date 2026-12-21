
# Pilot Security Design

## 1. Design Overview

The pilot security design was developed to assess Microsoft Defender endpoint protection controls on a controlled Windows 11 virtual machine before considering wider deployment.

Microsoft Intune was used to manage and assign the endpoint security policies.

## 2. Pilot Architecture

The design included the following components:

| Component | Role |
|---|---|
| Microsoft Intune | Manage and deploy endpoint security policies. |
| SG-MDE-Windows-Pilot | Define the pilot security group. |
| WIN11-SOC-02 | Windows 11 pilot endpoint. |
| Microsoft Defender for Endpoint | Provide endpoint protection and security monitoring. |
| Antivirus Protection Policy | Configure Microsoft Defender Antivirus settings. |
| ASR Policy | Apply seven selected Attack Surface Reduction rules. |


## Architecture

The pilot architecture shows how Microsoft Intune, the pilot security group, endpoint security policies and Microsoft Defender for Endpoint work together.

For the full architecture diagram

```mermaid
flowchart TB
    A["Microsoft Intune<br/>Policy Management"]

    B["Security Group<br/>SG-MDE-Windows-Pilot"]
    C["Antivirus Protection Policy"]
    D["Attack Surface Reduction Policy<br/>7 Rules - Audit Mode"]

    E["Pilot Endpoint<br/>WIN11-SOC-02"]
    F["Endpoint Security Controls"]
    G["Validation and Testing"]
    H["Security Events and<br/>Device Timeline"]
    I["Microsoft Defender for Endpoint<br/>Security Portal"]
    J["Exposure Review and<br/>Remediation Planning"]

    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E

    E --> F
    F --> G
    G --> H
    H --> I
    I --> J

    I -.-> A

    classDef blue fill:#e4f3fc,stroke:#b8d9ec,color:#174c70,stroke-width:1px
    class A,B,C,D,E,F,G,H,I,J blue

    linkStyle default stroke:#999,stroke-width:1px
```
## 3. Policy Design

Two endpoint security policies were prepared for the pilot:

| Policy | Purpose | Deployment approach |
|---|---|---|
| MDE-Windows-Pilot-Antivirus-Protection | Configure antivirus and related protection settings. | Assigned to the pilot group. |
| MDE-Windows-Pilot-ASR-Rules | Reduce exposure to common attack techniques. | Seven selected rules configured in Audit mode. |

## 4. Pilot Deployment Approach

The pilot followed a controlled deployment approach:

1. Identify the Windows 11 pilot endpoint.
2. Create the pilot security group.
3. Prepare the antivirus and ASR policies.
4. Assign the policies to the pilot group.
5. Verify policy application on the endpoint.
6. Review endpoint security settings and events.
7. Record findings and limitations before considering wider enforcement.

## 5. Design Decisions

- Use a limited pilot scope rather than deploying policies across all endpoints.
- Start ASR rules in Audit mode to observe potential business impact.
- Configure PUA protection in Block mode for applications.
- Enable Tamper Protection.
- Review EDR in Block Mode without enabling it during this exercise.
- Collect evidence before recommending further enforcement.

## 6. Design Outcome

The design established a controlled pilot structure for endpoint security configuration, testing and monitoring.

The implementation and validation results are documented in their respective repository folders.
