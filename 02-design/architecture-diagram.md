# Microsoft Defender for Endpoint – Architecture Design

## 1. Overview

In this project, I used a controlled Windows endpoint to understand how Microsoft Defender for Endpoint provides endpoint visibility and security monitoring.

The architecture below illustrates the main components involved in the pilot and how endpoint information is presented through the Defender portal.

## 2. Endpoint Security Architecture

```mermaid
flowchart TD
    A["Windows Pilot Endpoint"]

    A --> B["Microsoft Defender Antivirus"]
    A --> C["Defender for Endpoint Sensor"]

    B --> D["Endpoint Protection"]
    C --> E["Microsoft Defender for Endpoint"]

    E --> F["Microsoft Defender Portal"]

    F --> G["Device Inventory"]
    F --> H["Device Health"]
    F --> I["Security Alerts"]

    D --> J["EICAR Safe Detection Test"]
    J --> K["Antivirus Detection Result"]

    G --> L["SOC Monitoring"]
    H --> L
    I --> L
    K --> L

    style A fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style F fill:#663399,color:#ffffff
    style K fill:#166534,color:#ffffff
    style L fill:#153b68,color:#ffffff
```

## 3. Architecture Components

| Component | Purpose |
|---|---|
| Windows Pilot Endpoint | Device selected for the controlled pilot |
| Microsoft Defender Antivirus | Provides antivirus protection |
| Defender for Endpoint Sensor | Supports endpoint security telemetry |
| Microsoft Defender for Endpoint | Provides endpoint security monitoring |
| Microsoft Defender Portal | Provides centralised device visibility |
| Device Inventory | Displays onboarded device information |
| Device Health | Shows device health and onboarding status |
| Security Alerts | Provides visibility of detected security events |

## 4. Practical Observations

During my implementation, I confirmed that the endpoint appeared in the Defender portal with an Onboarded status and Active health state.

I also performed an EICAR antivirus test and observed that Microsoft Defender detected a threat.

These results provided practical evidence of successful onboarding and antivirus detection in the lab.

## 5. Architecture Considerations

The diagram represents the logical architecture of the lab implementation. It does not represent a live network connection or prove that every available Defender security feature was enabled.

Additional endpoint protection controls will be documented separately when they are implemented and validated.

## 6. Related Documentation

- [Pilot Design](pilot-design.md)
- [Onboarding Method](onboarding-method.md)
- [Business Requirements](../01-requirements/business-requirements.md)
- [Implementation Steps](../03-implementation/onboarding-steps.md)
- [Validation Results](../04-validation/expected-vs-actual-results.md)

## 7. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
