
# Microsoft Defender for Endpoint – Validation Test Results

## 1. Overview

Validation was performed on the Windows pilot device `WIN11-SOC-02` to review the endpoint protection configuration implemented during Scenario 2.

The results below record the observed configuration and testing outcomes.

## 2. Test Environment

| Item | Details |
|---|---|
| Business scenario | Contoso Professional Services |
| Pilot device | WIN11-SOC-02 |
| Operating system | Windows 11 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Security platform | Microsoft Defender for Endpoint |

## 3. Test Results

| Test ID | Validation activity | Expected result | Actual result | Status |
|---|---|---|---|---|
| TC01 | Defender Antivirus health | Antivirus enabled in Normal mode | Antivirus was enabled and running in Normal mode | Passed |
| TC02 | Real-time protection | Enabled | Enabled | Passed |
| TC03 | Behaviour monitoring | Enabled | Enabled | Passed |
| TC04 | Cloud protection settings | Cloud-delivered protection and automatic sample submission enabled | Both settings were enabled | Passed |
| TC05 | ASR rules | Seven selected rules in Audit mode | Seven rules configured with action value `2` (Audit) | Passed |
| TC06 | Network Protection | Audit mode configured | Configured in Audit mode | Passed |
| TC07 | PUA protection | Block mode configured | PUA protection value `1` (Block) | Passed |
| TC08 | Tamper Protection | Enabled | Enabled | Passed |
| TC09 | Antivirus quick scan | Scan completes and results are recorded | Scan completed: 31,637 files scanned, 0 threats detected, 34 seconds | Passed |
| TC10 | Safe ASR demonstration | Relevant ASR audit event recorded | Demonstration performed, but a matching event for the selected rule was not confirmed | Not confirmed |
| TC11 | Defender security events | Available events reviewed | Device timeline and available ASR audit events reviewed | Reviewed |
| TC12 | Exposure recommendations | Available recommendations reviewed | Five recommendations reviewed and prioritised | Completed |

## 4. ASR Validation Notes

Seven selected ASR rules were configured in Audit mode.

PowerShell showed action value `2` for the selected rules, confirming the Audit configuration.

The safe ASR demonstration did not produce a confirmed matching event for the selected rule. Therefore, successful detection was not claimed.

## 5. Antivirus Scan Results

The Microsoft Defender Antivirus quick scan completed successfully.

| Scan detail | Result |
|---|---|
| Scan type | Quick scan |
| Files scanned | 31,637 |
| Threats detected | 0 |
| Scan duration | 34 seconds |
| Result | Completed |

## 6. Validation Limitations

- A matching ASR event for the safe demonstration was not confirmed.
- The validation was conducted in a controlled lab environment.
- The results do not represent a full production security assessment.

## 7. Overall Outcome

The main endpoint protection configurations were successfully reviewed on the pilot device. Antivirus protection was enabled, seven ASR rules were configured in Audit mode, Network Protection was in Audit mode, and PUA protection was configured in Block mode.

The quick scan completed without detecting threats. The ASR demonstration limitation was recorded accurately for further investigation.

