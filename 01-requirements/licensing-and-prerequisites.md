# Licensing and Technical Prerequisites

## 1. Introduction

Before implementing Microsoft Defender for Endpoint, I reviewed the licensing, access and technical requirements needed for the endpoint onboarding process.

The purpose was to confirm that the lab environment could support the controlled endpoint security pilot and identify any technical dependencies before implementation.

## 2. Licensing and Platform Requirements

Microsoft Defender for Endpoint capabilities depend on the subscription, licence and tenant configuration.

For this project, I used the Microsoft Defender environment provided through the authorised training lab.

I considered the following requirements:

| Requirement | Purpose |
|---|---|
| Microsoft Defender for Endpoint access | Access endpoint security and monitoring capabilities |
| Supported Windows endpoint | Provide a device for the onboarding pilot |
| Appropriate licensing | Enable the required Defender capabilities |
| Defender portal access | Review device inventory, health and security information |
| Administrative permissions | Perform authorised endpoint configuration |

**Licensing consideration:** I did not assume that every advanced Defender feature was available in the training tenant. Feature availability and licensing would need to be checked before a production deployment.

![Microsoft 365 licensing overview](../screenshots-sanitised/scenario-1/01-M365-Licensing-Overview.png)

## 3. Windows Endpoint Prerequisites

Before onboarding, I considered the following technical requirements:

- A supported Windows operating system.
- Administrative access to the endpoint.
- Required Windows security components.
- Microsoft Defender for Endpoint onboarding package.
- Network connectivity to the required Microsoft services.
- Access to Windows PowerShell for troubleshooting and configuration.

## 4. Practical Prerequisite Checks

During my lab implementation, I used PowerShell to investigate the Windows security components and services.

Initially, I observed that several Defender-related services were not running as expected.

I also identified that the Microsoft Windows Sense Client capability was required before the onboarding process could complete successfully.

I used DISM to install the required capability:

`DISM /Online /Add-Capability /CapabilityName:Microsoft.Windows.Sense.Client~~~~`

After addressing the prerequisite and administrative permission issues, I reran the onboarding script.

The script subsequently reported:

**Successfully onboarded machine to Microsoft Defender for Endpoint.**

I then checked the device in the Defender portal and confirmed that it appeared with an Onboarded status and Active health state.

### Evidence – Successful Microsoft Defender Onboarding

The onboarding script completed successfully and confirmed that the machine was onboarded to Microsoft Defender for Endpoint.

![Microsoft Defender for Endpoint onboarding success](../screenshots-sanitised/scenario-1/03-WIN11-SOC-01-MDE-Onboarding-Success-sanitised.png)

## 5. Important Security Considerations

During the implementation, I treated the onboarding package and access key as confidential.

The following information must never be published in the GitHub repository:

- Onboarding packages.
- Access keys and tokens.
- Tenant identifiers.
- Subscription identifiers.
- Device identifiers.
- Passwords or other credentials.
- Organisation-specific configuration information.

Only sanitised screenshots and non-sensitive documentation will be included in the portfolio.

## 6. Production Recommendations

Before a production deployment, I recommend:

1. Confirming the appropriate Microsoft Defender licensing.
2. Checking operating system compatibility.
3. Verifying endpoint prerequisites and connectivity.
4. Confirming the required administrative permissions.
5. Testing onboarding with a controlled pilot group.
6. Reviewing available Defender features and licensing limitations.
7. Documenting the approved onboarding and rollback procedures.

## 7. Related Documentation

- [Business Requirements](business-requirements.md)
- [Project Assumptions](assumptions.md)
- [Project Scope](project-scope.md)
- [Onboarding Method](../02-design/onboarding-method.md)
- [Onboarding Steps](../03-implementation/onboarding-steps.md)

## 8. Environment Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.
