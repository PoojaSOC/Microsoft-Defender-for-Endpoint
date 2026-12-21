# Microsoft Defender for Endpoint – Scenario 2 Architecture

## 1. Architecture Overview

The Scenario 2 architecture uses Microsoft Intune to manage endpoint security policies and deploy them to a controlled Windows pilot device.

The pilot device, `WIN11-SOC-02`, is included in the security group `SG-MDE-Windows-Pilot`. This group provides the scope for the endpoint protection and Attack Surface Reduction (ASR) policies.

## 2. Architecture Components

| Component | Purpose |
|---|---|
| Microsoft Intune | Manage and deploy endpoint security policies. |
| SG-MDE-Windows-Pilot | Define the pilot deployment scope. |
| Antivirus Protection Policy | Configure Microsoft Defender Antivirus protection. |
| ASR Policy | Configure seven selected Attack Surface Reduction rules in Audit mode. |
| WIN11-SOC-02 | Windows 11 pilot endpoint used for testing. |
| Microsoft Defender for Endpoint | Monitor endpoint security status and security events. |

## 3. Deployment Flow

1. Create the pilot security group in the management environment.
2. Add `WIN11-SOC-02` to the pilot group.
3. Configure the Antivirus and ASR security policies.
4. Assign the policies to the pilot group.
5. Validate the endpoint protection settings.
6. Review security events and recommendations in Microsoft Defender.

## 4. Architecture Diagram Reference

The architecture diagram is included in the main [Scenario 2 README](../README.md) to avoid duplicating the same diagram in multiple documents.

## 5. Design Outcome

The architecture provides a controlled pilot environment for testing endpoint protection settings before considering wider deployment.
