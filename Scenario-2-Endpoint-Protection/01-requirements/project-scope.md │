# Project Scope

## 1. Project Purpose

The purpose of this project was to configure and assess Microsoft Defender endpoint security controls in a controlled pilot environment.

The work focused on strengthening endpoint protection, validating security configurations and understanding how endpoint security policies can be tested before wider deployment.

## 2. In-Scope Activities

The following activities were included:

- Configure Microsoft Defender Antivirus protection.
- Enable cloud-delivered protection and automatic sample submission.
- Configure Network Protection in Audit mode.
- Configure Potentially Unwanted Application (PUA) protection.
- Select and configure seven Attack Surface Reduction (ASR) rules in Audit mode.
- Enable and verify Tamper Protection.
- Review EDR in Block Mode and document the deployment decision.
- Perform endpoint security validation, including a Microsoft Defender quick scan.
- Review Defender security events and device timeline.
- Review Microsoft Defender exposure recommendations.
- Prepare Audit-to-Block deployment decisions.
- Document monitoring, exception management and rollback considerations.

## 3. Out-of-Scope Activities

The following activities were not included:

- Deployment across a production organisation.
- Applying security policies to all corporate endpoints.
- Enforcing all ASR rules in Block mode.
- Enabling EDR in Block Mode.
- Conducting real malware or destructive attack testing.
- Making unapproved changes to production systems.
- Implementing every recommendation from the exposure review.

## 4. Pilot Scope

| Item | Scope |
|---|---|
| Pilot device | `WIN11-SOC-02` |
| Security group | `SG-MDE-Windows-Pilot` |
| Operating system | Windows 11 lab virtual machine |
| Management platform | Microsoft Intune |
| Security platform | Microsoft Defender for Endpoint |
| Antivirus policy | `MDE-Windows-Pilot-Antivirus-Protection` |
| ASR policy | `MDE-Windows-Pilot-ASR-Rules` |
| ASR deployment | Seven rules in Audit mode |
| Deployment approach | Controlled pilot |

The Antivirus policy was assigned to the dedicated pilot security group, with `WIN11-SOC-02` included in the group.

The pilot was restricted to the selected device rather than targeting all users or devices in the tenant.

## 5. Key Protection Configuration

The following protection settings were included in the pilot:

| Security Control | Configuration |
|---|---|
| Microsoft Defender Antivirus | Enabled, Normal mode |
| Real-time protection | Enabled |
| Behaviour monitoring | Enabled |
| Cloud-delivered protection | Enabled |
| Automatic sample submission | Enabled |
| Tamper Protection | Enabled |
| Network Protection | Audit mode |
| PUA protection | Block potentially unwanted apps |
| ASR rules | Seven selected rules in Audit mode |
| EDR in Block Mode | Reviewed, not enabled |

The PUA configuration had **Block apps enabled** and **Block downloads disabled**.

Network Protection was configured in Audit mode separately; it was not configured within the Antivirus policy described in the pilot policy documentation.

## 6. Project Boundaries and Limitations

All configurations and tests were performed within the available training lab environment.

The project focused on practical configuration, validation, evidence collection and security decision-making.

The seven ASR rules remained in Audit mode. No ASR rules were moved to Block mode during the pilot.

EDR in Block Mode was reviewed but not enabled.

Recommendations for future enforcement were documented separately from controls actually implemented during the exercise.

The project does not represent a complete production security assessment or an organisation-wide deployment.

## 7. Expected Project Outcome

The expected outcome was to:

- Establish a controlled endpoint protection pilot.
- Configure and review key Microsoft Defender security controls.
- Validate available protection settings and collect supporting evidence.
- Identify potential security improvements through exposure recommendations.
- Make informed decisions about future ASR enforcement.
- Document monitoring, exceptions and rollback procedures before wider deployment.
