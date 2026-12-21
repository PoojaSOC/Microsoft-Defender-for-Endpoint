
# Microsoft Defender for Endpoint – Validation Test Results

## 1. Overview

Validation was performed on the Windows pilot device `WIN11-SOC-02` to review the endpoint protection configuration implemented during Scenario 2.

The results below record the observed configuration and testing outcomes.

## 2. Test Environment

| **Item**            | **Details**                   |
| ------------------- | ----------------------------- |
| Business scenario   | Contoso Professional Services |
| Pilot device        | WIN11-SOC-02                  |
| Operating system    | Windows 11                    |
| Security group      | SG-MDE-Windows-Pilot          |
| Management platform | Microsoft Intune              |
| Security platform   | Microsoft Defender for Endpoint |

## 3. Test Results

| **Test ID** | **Validation activity**   | **Expected result**                                                 | **Actual result**                                                                                                                  | **Status**            |
| ----------- | ------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| TC01        | Defender Antivirus health | Antivirus enabled in Normal mode                                    | Antivirus was enabled and running in Normal mode. PowerShell confirmed AMServiceEnabled and AntivirusEnabled were True.            | Passed                |
| TC02        | Real-time protection      | Enabled                                                             | Real-time protection was enabled.                                                                                                  | Passed                |
| TC03        | Behaviour monitoring      | Enabled                                                             | Behaviour monitoring was enabled.                                                                                                   | Passed                |
| TC04        | Cloud protection settings | Cloud-delivered protection and automatic sample submission enabled | Both settings were enabled.                                                                                                        | Passed                |
| TC05        | ASR rules                 | Seven selected rules in Audit mode                                  | Seven rules were configured on WIN11-SOC-02 with action value `2` (Audit).                                                         | Passed                |
| TC06        | Network Protection        | Audit mode configured and activity reviewed                        | Audit mode was configured. No matching Network Protection events were found during the review.                                     | Partially validated   |
| TC07        | PUA protection            | Block mode configured                                               | PUA protection was set to Block apps. Block downloads was OFF.                                                                     | Configuration verified |
| TC08        | Tamper Protection         | Enabled                                                             | Tamper Protection was enabled.                                                                                                     | Passed                |
| TC09        | Antivirus quick scan      | Scan completes and results are recorded                             | Scan completed: 31,637 files scanned, 0 threats detected, in 34 seconds.                                                           | Passed                |
| TC10        | Safe ASR demonstration    | Relevant ASR audit event recorded                                   | No separate controlled ASR demonstration was performed. A matching event for a specific demonstration was therefore not confirmed. | Not performed         |
| TC11        | Defender security events  | Available security events reviewed                                  | Four Event ID 1122 ASR audit entries were identified, and ASR-related activity was visible in the device timeline.                 | Reviewed              |
| TC12        | Exposure recommendations  | Available recommendations reviewed                                  | Five security recommendations were reviewed and prioritised.                                                                       | Completed             |
| TC13        | Incident and alert review | Review generated incidents and alerts                               | Defender Cases page showed zero incident cases during the review.                                                                  | Reviewed – no incident found |

## 4. ASR Validation Notes

Seven selected ASR rules were configured in Audit mode.

PowerShell showed action value `2` for the selected rules, confirming the Audit configuration.

Four Event ID 1122 ASR audit entries were identified, and ASR-related activity was visible in the Defender device timeline. These events were not treated as proof of a specific controlled demonstration.

## 5. Antivirus Scan Results

The Microsoft Defender Antivirus quick scan completed successfully.

| **Scan detail**  | **Result** |
| ---------------- | ---------- |
| Scan type        | Quick scan |
| Files scanned    | 31,637     |
| Threats detected | 0          |
| Scan duration    | 34 seconds |
| Result           | Completed  |

## 6. Validation Limitations

- ASR rules remained in Audit mode.
- No incident was generated during the review.
- A separate controlled ASR demonstration was not performed.
- No matching Network Protection event was observed.
- The validation was conducted in a controlled lab environment.
- The results do not represent a full production security assessment.

## 7. Overall Outcome

The main endpoint protection configurations were successfully reviewed on the pilot device.

Antivirus protection was enabled, seven ASR rules were configured in Audit mode, Network Protection was in Audit mode, and PUA protection was configured in Block mode.

The quick scan completed without detecting threats. The ASR demonstration limitation was recorded accurately for further investigation.

## 8. Supporting Evidence

The following sanitised screenshots provide supporting evidence for the recorded validation results.

### 8.1 Defender Antivirus Validation

![Defender Antivirus Validation](../screenshots-sanitised/03-MDE-Antivirus-Protection-Validation.png)

### 8.2 Defender Antivirus PowerShell Results

![WIN11-SOC-02 PowerShell Evidence](../screenshots-sanitised/WIN11-SOC-02-PowerShell-Evidence.txt.png)

### 8.3 ASR Audit Configuration Validation

![ASR Rules Audit Validation](../screenshots-sanitised/10-MDE-ASR-Rules-Audit-Validation.png)

### 8.4 ASR Audit Events

![ASR Audit Events](../screenshots-sanitised/07-06-ASR-Audit-Events.png)

### 8.5 Defender Device Timeline

![Defender Device Timeline](../screenshots-sanitised/07-07-ASR-Device-Timeline.png)

### 8.6 Antivirus Quick Scan Results

![Defender Quick Scan Completed](../screenshots-sanitised/07-03-Quick-Scan-Completed.png)

### 8.7 Defender Incident Review

![Defender Incident Review](../screenshots-sanitised/07-08-Defender-Incident-Review.png)

### 8.8 Network Protection Audit Mode

![Network Protection Audit Mode](../screenshots-sanitised/07-05-Network-Protection-Audit-Mode.png)

### 8.9 PUA Protection Configuration

![PUA Protection Configuration](../screenshots-sanitised/07-04-PUA-Protection-Configuration.png)

### 8.10 Tamper Protection Status

![Defender Tamper Protection Status](../screenshots-sanitised/06-Defender-Tamper-Protection-Status.png)
