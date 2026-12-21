# Microsoft Defender for Endpoint – Scenario 2: Endpoint Protection and Attack Surface Reduction

## 1. Project Overview

This project demonstrates the configuration, deployment and validation of endpoint security controls using Microsoft Defender for Endpoint.

The practical scenario was based on a fictional organisation, Contoso Professional Services, which wanted to strengthen Windows endpoint protection against ransomware, malicious Office documents, credential theft, unauthorised scripts and potentially unwanted applications.

The project used a controlled pilot endpoint to configure and assess Microsoft Defender security controls.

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


## 2. Project Objectives

The main objectives were to:

- Configure Microsoft Defender Antivirus protection.
- Enable and verify cloud-delivered protection.
- Configure Network Protection and potentially unwanted application (PUA) protection.
- Design and deploy Attack Surface Reduction (ASR) rules.
- Review Tamper Protection and EDR in Block Mode.
- Conduct safe endpoint security tests and collect evidence.
- Review security recommendations and prioritise remediation.
- Develop Audit-to-Block deployment decisions.
- Document exception management, monitoring and rollback considerations.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Security platform | Microsoft Defender for Endpoint |
| Management platform | Microsoft Intune |
| Operating system | Windows 11 lab virtual machine |
| Pilot device | WIN11-SOC-02 |
| Pilot security group | SG-MDE-Windows-Pilot |
| Antivirus policy | MDE-Windows-Pilot-Antivirus-Protection |
| ASR policy | MDE-Windows-Pilot-ASR-Rules |
| ASR deployment mode | Audit mode |
| PUA protection | Block mode |
| Network Protection | Audit mode |


## 4. Learner Responsibilities and Scope Boundaries

### Learner Responsibilities

My responsibilities during this practical project included:

- Reviewing the business scenario and identifying endpoint security requirements.
- Planning the pilot endpoint security configuration.
- Creating and assigning Microsoft Intune security policies.
- Configuring Microsoft Defender Antivirus and protection settings.
- Selecting and configuring seven Attack Surface Reduction rules.
- Enabling and validating Tamper Protection.
- Performing safe security tests and reviewing Defender events.
- Reviewing security recommendations and prioritising remediation.
- Documenting configuration decisions, test results and limitations.
- Preparing recommendations for monitoring, exceptions and rollback.

### Scope Boundaries

This project was conducted in a controlled lab environment using the Windows 11 pilot device `WIN11-SOC-02`.

The scope included:

- One pilot endpoint.
- The `SG-MDE-Windows-Pilot` security group.
- Microsoft Defender Antivirus and ASR policies.
- Endpoint protection configuration and validation.
- Security event review and evidence collection.

This was a practical lab exercise, not a production deployment.

The ASR rules remained in Audit mode. EDR in Block Mode was not enabled. The Microsoft ASR demonstration tool was executed, but a matching event for the selected rule was not confirmed.

All findings and recommendations were based on the available lab evidence.


## 4.0. Security Configuration and Implementation

### 4.0.1 Microsoft Defender Antivirus

Configured and verified Microsoft Defender Antivirus protection on the pilot endpoint.

Validation confirmed:

- Antivirus service enabled.
- Real-time protection enabled.
- Behaviour monitoring enabled.
- Antivirus running in Normal mode.
- Tamper Protection enabled.

### 4.2 Cloud-Delivered and Network Protection

Enabled cloud-delivered protection and automatic sample submission.

Network Protection was configured in Audit mode to observe potential network-related activity before considering enforcement.

### 4.3 Potentially Unwanted Application Protection

Configured PUA protection in Block mode.

Verified the PUA configuration using Microsoft Defender settings and PowerShell.

### 4.4 Attack Surface Reduction Rules

Selected seven relevant ASR rules to help protect against common endpoint attack techniques.

The rules covered:

- Office applications creating child processes.
- Office applications injecting code into other processes.
- Credential theft from LSASS.
- Executable content from email and webmail.
- Potentially obfuscated scripts.
- Ransomware-related activity.
- Untrusted or unsigned processes from USB devices.

The selected rules were deployed in Audit mode to observe their potential impact before enforcement.

### 4.5 Tamper Protection and EDR in Block Mode

Enabled and verified Tamper Protection.

EDR in Block Mode was left disabled in this lab. The decision and its applicability were documented rather than enabling a setting without a suitable deployment requirement.

## 5. Validation and Testing

The following validation activities were performed on the pilot endpoint `WIN11-SOC-02`:

| Test | Result |
|---|---|
| Defender Antivirus health | Verified |
| Cloud-delivered protection | Enabled |
| Behaviour monitoring | Enabled |
| Security intelligence update | Current at time of testing |
| Quick scan | Completed; 31,637 files scanned and 0 threats detected |
| PUA protection | Block mode verified |
| Network Protection | Audit mode verified |
| ASR configuration | Seven rules verified in Audit mode |
| Tamper Protection | Enabled |
| ASR demonstration | Tool executed; matching event for the selected rule was not confirmed |
| Defender timeline and events | Reviewed |
| Incident review | No incident generated during the lab validation |

**Validation limitation:** The Microsoft ASR demonstration tool was executed using the obfuscated-script demonstration. However, no matching ASR event for the selected rule was identified. Existing ASR audit events for another rule were also reviewed. This result was documented accurately rather than treated as a confirmed successful detection.

For detailed test cases, expected versus actual results and supporting evidence, see the [Endpoint Protection Validation Report](04-validation/07-endpoint-protection-validation.md).

## 6. Exposure Review and Remediation Planning

Reviewed Microsoft Defender security recommendations and considered their potential security impact.

Examples of recommendations reviewed included:

- Blocking executable content from email clients and webmail.
- Blocking Office applications from injecting code into other processes.
- Blocking potentially obfuscated scripts.
- Improving account lockout duration.
- Applying advanced protection against ransomware.

Recommendations were assessed for security impact and potential remediation priority.

## 7. Audit-to-Block Deployment Decisions

The seven ASR rules were initially deployed in Audit mode.

The proposed approach was to:

- Keep selected Office and script-related rules in Audit mode while reviewing compatibility.
- Consider moving LSASS credential protection, email executable protection and ransomware protection to Block mode after testing and approval.
- Monitor events and application compatibility before enforcement.
- Review business requirements and document any required exceptions.

No ASR rules were changed to Block mode as part of this lab's documented deployment decision.

## 8. Exception Management, Monitoring and Rollback

A controlled deployment should include:

- Documented approval for security exceptions.
- A clear business justification and scope for each exception.
- Regular review of security events and policy status.
- Monitoring for false positives and application compatibility issues.
- A rollback plan to return a policy to its previous approved configuration if problems occur.
- Review and removal of exceptions when they are no longer required.

These controls help reduce disruption while maintaining endpoint security.

## 9. Layered Endpoint Security Baseline

This project demonstrated how multiple endpoint controls work together:

| Security layer | Purpose |
|---|---|
| Microsoft Defender Antivirus | Detects and protects against malware |
| Cloud-delivered protection | Uses cloud intelligence to improve threat protection |
| Network Protection | Helps protect against malicious network destinations |
| PUA protection | Blocks potentially unwanted applications |
| ASR rules | Reduces common attack techniques |
| Tamper Protection | Helps prevent unauthorised changes to security settings |
| Monitoring and validation | Helps security teams assess endpoint security status |

A layered security baseline provides multiple defensive controls rather than relying on antivirus protection alone.

## 10. Skills and Learning Outcomes

Through this practical project, I developed experience in:

- Microsoft Defender for Endpoint configuration.
- Microsoft Defender Antivirus administration.
- Microsoft Intune security policies.
- Endpoint protection and security baselines.
- Attack Surface Reduction rule design.
- PowerShell-based security validation.
- Security event and device timeline review.
- Exposure management and remediation prioritisation.
- Audit-to-Block deployment planning.
- Security evidence collection and technical documentation.
- Exception governance and rollback planning.

## 11. Conclusion

This project provided practical experience in planning, configuring and validating Microsoft Defender endpoint security controls in a controlled pilot environment.

It strengthened my understanding of endpoint protection, attack surface reduction, security monitoring, risk-based remediation and controlled security policy deployment.

The project also demonstrated the importance of collecting evidence, identifying validation limitations and documenting security decisions before moving controls into enforcement.

**Project status:** Scenario 2 practical configuration, validation and documentation completed, with the ASR demonstration limitation recorded.
