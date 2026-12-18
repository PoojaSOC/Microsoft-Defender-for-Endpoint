# Project Assumptions – Microsoft Defender for Endpoint

## 1. Introduction

Before starting the Microsoft Defender for Endpoint implementation, I identified several assumptions about the lab environment, endpoint configuration, licensing and project scope.

These assumptions helped me plan the controlled endpoint pilot and understand the limitations of the training environment.

## 2. Lab Environment Assumptions

- I assumed that the training environment provided authorised access to Microsoft Defender for Endpoint.
- I used an authorised Windows virtual machine as the pilot endpoint.
- I assumed that the lab environment provided the necessary administrative permissions to perform endpoint configuration and onboarding.
- I used a fictional organisation scenario for the practical implementation.
- I treated the lab as a controlled environment rather than a production network.

## 3. Endpoint Assumptions

- The Windows virtual machine was selected as the pilot endpoint.
- The endpoint needed to meet the Microsoft Defender for Endpoint onboarding prerequisites.
- Required Windows components and services would need to be available for successful onboarding.
- I assumed that the endpoint could communicate with the required Microsoft Defender services.

During implementation, I discovered that some Defender-related services were initially stopped and that an additional Windows capability was required. I investigated and addressed these issues before successful onboarding.

## 4. Licensing and Access Assumptions

- Access to Microsoft Defender for Endpoint depended on the training tenant's available licensing and configuration.
- Some advanced security features might not be available in the lab environment.
- I would verify feature availability before recommending any advanced security configuration.
- I would not assume that all enterprise security features were enabled simply because the Defender portal was accessible.

## 5. Security Testing Assumptions

- I would use authorised and safe testing methods.
- The EICAR test would be used to demonstrate antivirus detection behaviour.
- I would review the actual detection result rather than assume that a test had succeeded.
- I would distinguish between a configuration being enabled and a security control being independently validated.
- I would verify endpoint offboarding and re-onboarding results rather than assume that recovery was successful. 

## 6. Project Limitations

- The implementation was limited to a controlled training lab.
- The project did not represent a full enterprise-wide deployment.
- No real employee information or production endpoint data was required.
- Some advanced endpoint protection controls required additional testing and evidence.
- Lab licensing and tenant restrictions could affect available functionality.

## 7. Impact on Implementation Decisions

Based on these assumptions, I selected a controlled pilot approach.

I focused first on checking prerequisites, preparing the endpoint, completing onboarding and verifying the device status in the Microsoft Defender portal.

I also documented technical issues encountered during implementation so that the troubleshooting process could be understood and repeated in a similar authorised environment.

## 8. Related Documentation

- [Project Overview](../README.md)
- [Business Requirements](business-requirements.md)
- [Licensing and Prerequisites](licensing-and-prerequisites.md)
- [Project Scope](project-scope.md)
- [Pilot Design](../02-design/pilot-design.md)

## 9. Disclaimer

All activities were completed in an authorised Pro Trainers Hub training lab environment for educational and professional development purposes.

All organisational and device references are fictional or sanitised.
