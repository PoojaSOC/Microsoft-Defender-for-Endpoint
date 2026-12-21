
# Microsoft Defender for Endpoint – Validation Test Plan

## 1. Objective

The objective of this test plan is to validate the endpoint protection configuration applied to the Windows pilot device `WIN11-SOC-02` during Scenario 2.

The testing focuses on Microsoft Defender Antivirus, Attack Surface Reduction (ASR), cloud protection, Network Protection and endpoint security status.

## 2. Test Environment

| **Item**            | **Details**                     |
| ------------------- | ------------------------------- |
| Business scenario   | Contoso Professional Services   |
| Pilot device        | WIN11-SOC-02                    |
| Operating system    | Windows 11                      |
| Security group      | SG-MDE-Windows-Pilot            |
| Management platform | Microsoft Intune                |
| Security platform   | Microsoft Defender for Endpoint |

## 3. Validation Objectives

The following objectives were defined:

- Confirm Microsoft Defender Antivirus is enabled and running.
- Verify real-time protection and behaviour monitoring.
- Confirm cloud-delivered protection and automatic sample submission.
- Verify the seven selected ASR rules are configured in Audit mode.
- Review Network Protection and PUA protection settings.
- Check Tamper Protection status.
- Review available security events and device information.
- Identify configuration issues and security recommendations.

## 4. Test Cases

| **Test ID** | **Validation activity**          | **Expected result**                                                 |
| ----------- | -------------------------------- | ------------------------------------------------------------------- |
| TC01        | Check Defender Antivirus health  | Antivirus enabled and running in Normal mode                        |
| TC02        | Check real-time protection       | Real-time protection enabled                                        |
| TC03        | Check behaviour monitoring       | Behaviour monitoring enabled                                        |
| TC04        | Review cloud protection settings | Cloud-delivered protection and automatic sample submission enabled |
| TC05        | Review ASR rules                 | Seven selected rules configured in Audit mode                       |
| TC06        | Review Network Protection        | Network Protection configured in Audit mode                         |
| TC07        | Review PUA protection            | PUA protection configured in Block mode                              |
| TC08        | Review Tamper Protection         | Tamper Protection enabled                                           |
| TC09        | Run antivirus quick scan         | Scan completes and results are recorded                             |
| TC10        | Perform safe ASR demonstration   | Relevant ASR audit event reviewed, if generated                     |
| TC11        | Review Defender security events  | Available events and device timeline reviewed                       |
| TC12        | Review exposure recommendations  | Available recommendations reviewed and prioritised                  |

## 5. Testing Approach

Validation was performed using Microsoft Intune, the Microsoft Defender portal and PowerShell commands on the Windows pilot device.

Configuration checks were used to confirm policy settings. A quick antivirus scan and a safe ASR demonstration were also performed where possible.

Expected results were compared with actual observations. Any unavailable evidence or unconfirmed detection was recorded as a limitation rather than reported as a successful test.

## 6. Test Scope and Limitations

Testing was restricted to the controlled Windows pilot environment.

The ASR demonstration did not confirm a matching event for the selected rule. Therefore, successful ASR detection was not claimed.

The exercise was a lab validation and did not represent a full production security assessment.

## 7. Test Completion Criteria

The validation exercise was considered complete when:

- The configured endpoint protection settings were reviewed.
- Test results were recorded.
- Available security events were examined.
- Any limitations were documented.
- Improvement actions were identified for further review.

## 8. Supporting Evidence

The following sanitised screenshots provide supporting evidence for the validation activities.

### 8.1 Defender Antivirus Validation

![Microsoft Defender Antivirus Validation](../screenshots-sanitised/03-MDE-Antivirus-Protection-Validation.png)

### 8.2 Defender Antivirus Health – PowerShell

![WIN11-SOC-02 Defender PowerShell Evidence](../screenshots-sanitised/WIN11-SOC-02-PowerShell-Evidence.txt.png)

### 8.3 Cloud Security Intelligence Update

![Defender Security Intelligence Update](../screenshots-sanitised/07-02-Security-Intelligence-Update.png)

### 8.4 ASR Rules Audit Validation

![ASR Rules Audit Validation](../screenshots-sanitised/10-MDE-ASR-Rules-Audit-Validation.png)

### 8.5 Network Protection Audit Mode

![Network Protection Audit Mode](../screenshots-sanitised/07-05-Network-Protection-Audit-Mode.png)

### 8.6 PUA Protection Configuration

![PUA Protection Configuration](../screenshots-sanitised/07-04-PUA-Protection-Configuration.png)

### 8.7 Tamper Protection Status

![Defender Tamper Protection Status](../screenshots-sanitised/06-Defender-Tamper-Protection-Status.png)

### 8.8 Antivirus Quick Scan

![Defender Quick Scan Completed](../screenshots-sanitised/07-03-Quick-Scan-Completed.png)

### 8.9 ASR Demonstration

![ASR Demo Tool Execution](../screenshots-sanitised/07-09-ASR-Demo-Tool-Execution.png)

### 8.10 Defender Device Timeline

![Defender Device Timeline](../screenshots-sanitised/07-07-ASR-Device-Timeline.png)
