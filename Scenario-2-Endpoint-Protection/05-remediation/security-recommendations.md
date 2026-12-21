
# Microsoft Defender for Endpoint – Security Recommendations

## 1. Objective

The objective of this document is to identify endpoint security improvements based on the Scenario 2 configuration review and Microsoft Defender exposure recommendations.

## 2. Findings and Recommendations

Five security recommendations were reviewed in the Defender exposure management section.

| **Recommendation**                                         | **Exposed devices** | **Impact score** | **Recommended action**                                                       |
| ---------------------------------------------------------- | ------------------- | ---------------- | ---------------------------------------------------------------------------- |
| Block executable content from email and webmail            | 1/1                 | 9.00             | Review in Audit mode, then consider Block mode after testing.                |
| Block Office apps from injecting code into other processes | 1/1                 | 9.00             | Assess compatibility and consider enforcement after pilot testing.           |
| Block execution of potentially obfuscated scripts          | 1/1                 | 9.00             | Monitor audit events and investigate before enforcement.                     |
| Set account lockout duration to 15 minutes or more         | 1/1                 | 6.00             | Review account lockout policy and align it with organisational requirements. |
| Use advanced protection against ransomware                 | 1/1                 | 9.00             | Validate the rule and consider Block mode after testing and approval.        |

## 3. Prioritisation

Recommendations were prioritised using their reported impact scores and potential security benefits.

**High priority:**

- Email and webmail executable protection.
- Office application code-injection protection.
- Obfuscated script protection.
- Advanced ransomware protection.

**Medium priority:**

- Account lockout duration.

These priorities are based on the lab's exposure review and should be reassessed against business requirements before production deployment.

## 4. Recommended Improvement Actions

1. Continue monitoring ASR rules in Audit mode.
2. Review audit events for false positives and business application impact.
3. Test selected ASR rules with relevant applications.
4. Consider moving suitable rules to Block mode after approval.
5. Review account lockout settings to improve protection against password attacks.
6. Continue monitoring Defender security recommendations.
7. Document exceptions and obtain approval before making policy changes.

## 5. Implementation Considerations

Before enforcing additional security controls, the organisation should:

- Confirm compatibility with business applications.
- Review potential user impact.
- Obtain security and business approval.
- Define an exception process.
- Prepare a rollback plan.
- Monitor the pilot device after policy changes.

## 6. Conclusion

The exposure review identified opportunities to strengthen endpoint protection against malicious email content, Office application attacks, obfuscated scripts, ransomware and account-based attacks.

The recommendations provide a prioritised improvement plan. Any move from Audit to Block mode should follow testing, business approval and documented rollback preparation.

## 7. Supporting Evidence

The following screenshots provide supporting evidence of the recommendations and exposure review.

### 7.1 Defender Incident and Exposure Review

![Defender Incident Review](../screenshots-sanitised/07-08-Defender-Incident-Review.png)

### 7.2 ASR Policy Configuration

![ASR Policy Configuration](../screenshots-sanitised/08-MDE-ASR-Policy-Configuration.png)

### 7.3 ASR Audit Events

![ASR Audit Events](../screenshots-sanitised/07-06-ASR-Audit-Events.png)
