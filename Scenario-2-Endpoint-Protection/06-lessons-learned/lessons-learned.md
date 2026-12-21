
# Microsoft Defender for Endpoint – Lessons Learned

## 1. Overview

This document summarises the key learning outcomes, challenges and practical experience gained during the Scenario 2 endpoint protection exercise.

## 2. Key Learnings

During this exercise, I gained practical experience in:

- Configuring Microsoft Defender Antivirus protection.
- Understanding Attack Surface Reduction (ASR) rules and their security purpose.
- Using Audit mode to observe potential security events before enforcement.
- Understanding cloud-delivered protection and Network Protection.
- Reviewing endpoint security settings through Microsoft Intune.
- Using PowerShell to verify Defender security configuration.
- Reviewing security events and exposure recommendations.
- Planning controlled security improvements for a pilot environment.

## 3. Challenges and Troubleshooting

The exercise provided experience in handling practical lab challenges, including:

- Working with a new Microsoft Defender tenant.
- Configuring and checking endpoint security policies.
- Understanding the difference between policy configuration and successful threat detection.
- Reviewing ASR audit events and investigating missing matching events.
- Working within the limitations of the available lab licensing and portal features.

## 4. Important Security Lessons

The following lessons were particularly important:

1. **Start with a baseline:** Review existing endpoint protection before applying additional policies.
2. **Use a pilot group:** Test security changes on a limited number of devices before wider deployment.
3. **Use Audit mode first:** Monitor potential impact before enforcing ASR rules.
4. **Verify configurations:** Do not assume a policy is working simply because it has been created.
5. **Keep evidence:** Record actual results and document limitations honestly.
6. **Prepare rollback procedures:** Plan how to recover if a security change causes unexpected issues.

## 5. Limitations

The exercise was conducted in a controlled lab environment rather than a production organisation.

The safe ASR demonstration did not confirm a matching event for the selected rule. This highlighted the importance of distinguishing between configured security controls and confirmed detection results.

## 6. Future Improvements

Further improvements could include:

- Performing additional controlled ASR validation.
- Reviewing policy compatibility with business applications.
- Testing selected ASR rules in Block mode in an approved environment.
- Reviewing endpoint security recommendations after configuration changes.
- Expanding pilot testing before considering production deployment.


## 7. Supporting Evidence

The following screenshot shows the Attack Surface Reduction (ASR) rules configured in Audit mode. This supports the learning that security rules should be monitored and validated before moving to Block mode.

![ASR Rules Audit Validation](../screenshots-sanitised/10-MDE-ASR-Rules-Audit-Validation.png)


## 8. Conclusion

Scenario 2 strengthened my practical understanding of endpoint protection, Microsoft Defender Antivirus, ASR policies, security monitoring and remediation planning.

The exercise also reinforced the importance of controlled deployment, evidence-based validation, accurate documentation and safe rollback procedures.
