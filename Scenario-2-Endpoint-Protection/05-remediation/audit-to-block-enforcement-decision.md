
# Audit to Block Enforcement Decision

## 1. Objective

The objective of this task was to evaluate the seven configured Microsoft Defender Attack Surface Reduction (ASR) rules and decide whether they should remain in Audit mode or move to Block mode.

The decision considered security benefits, business application compatibility, false positives, monitoring, exceptions and rollback readiness.

## 2. Current Pilot Configuration

| **Item**          | **Details**                 |
| ----------------- | --------------------------- |
| Pilot device      | WIN11-SOC-02                |
| Security group    | SG-MDE-Windows-Pilot        |
| ASR policy        | MDE-Windows-Pilot-ASR-Rules |
| Number of rules   | 7                           |
| Current mode      | Audit                       |
| Policy assignment | Succeeded                   |

All seven rules remained in Audit mode during this exercise.

## 3. ASR Enforcement Decision Matrix

| **No.** | **ASR rule**                                                       | **Proposed decision**             | **Reason**                                                         |
| ------- | ------------------------------------------------------------------ | --------------------------------- | ------------------------------------------------------------------ |
| 1       | Block Office applications from creating child processes            | Remain in Audit                   | Monitor legitimate Office workflows and identify false positives. |
| 2       | Block Office applications from injecting code into other processes | Remain in Audit initially         | Check business application compatibility before enforcement.       |
| 3       | Block credential stealing from LSASS                               | Candidate for Block after testing | Helps protect sensitive credentials from theft.                    |
| 4       | Block executable content from email and webmail                    | Candidate for Block after testing | Helps prevent malicious executable content from email.             |
| 5       | Block execution of potentially obfuscated scripts                  | Remain in Audit                   | Review legitimate administrative scripts and audit activity.       |
| 6       | Use advanced protection against ransomware                         | Candidate for Block after testing | Helps protect endpoints against ransomware activity.               |
| 7       | Block untrusted and unsigned processes from USB                    | Remain in Audit                   | Check whether legitimate business processes rely on USB devices.   |

## 4. Requirements Before Enforcement

Before moving any rule to Block mode, the security team should:

- Review relevant ASR audit events.
- Identify legitimate applications and processes that may be affected.
- Perform compatibility testing on pilot devices.
- Investigate false positives.
- Document and approve any required exceptions.
- Confirm help desk and security team support readiness.
- Prepare a rollback procedure.

## 5. Monitoring and Rollback

After an approved rule is moved to Block mode, the security team should monitor ASR events, Defender alerts, device activity and user reports.

If unacceptable business disruption occurs, the affected rule should be reviewed and, if approved, returned to Audit mode through the management policy.

The policy assignment and device configuration should then be checked to confirm that the change has taken effect.

## 6. Final Enforcement Decision

The recommended approach is to retain all seven rules in Audit mode until sufficient compatibility and monitoring evidence is available.

Three rules are identified as candidates for Block mode after successful testing:

- Credential theft protection.
- Email and webmail executable protection.
- Advanced ransomware protection.

The other four rules should remain in Audit mode initially while their business impact is assessed.

**No ASR rules were changed to Block mode during this exercise.** These are proposed enforcement decisions, not completed production changes.

## 7. Conclusion

This task established a controlled approach for progressing ASR protection from Audit mode to Block mode.

The decisions balance security improvements with business application compatibility and operational readiness.

A staged enforcement process, supported by monitoring, exception management and rollback planning, helps strengthen endpoint security while reducing the risk of business disruption.
