# Microsoft Defender for Endpoint – Security Recommendations

## 1. Overview

After completing the endpoint onboarding and validation activities, I identified several areas that should be reviewed to strengthen endpoint security.

These recommendations are based on my observations during the controlled training lab.

## 2. Recommended Security Improvements

### 2.1 Maintain Real-Time Protection

Real-time protection should remain enabled to help detect threats as files and applications are accessed.

**Recommendation:** Regularly review the real-time protection status and investigate any unexpected changes.

### 2.2 Enable Cloud-Delivered Protection

Cloud-delivered protection helps Microsoft Defender use cloud-based intelligence to identify emerging threats.

**Recommendation:** Keep cloud-delivered protection enabled where supported by organisational policy.

### 2.3 Review Automatic Sample Submission

Automatic sample submission can help Microsoft analyse suspicious files.

**Recommendation:** Review the organisation's privacy and security policies before enabling or changing sample submission settings.

### 2.4 Monitor Device Health

Security teams should regularly review endpoint health information in Microsoft Defender.

**Recommendation:** Investigate devices that show inactive, unhealthy or unexpected status.
During the lab, I verified that the endpoint displayed an Active health state and later checked the Defender sensor and antivirus status.

### 2.5 Review Security Alerts and Telemetry

Alerts and endpoint telemetry can help analysts identify suspicious activity.

**Recommendation:** Regularly review device alerts, timelines and security events to support threat investigation.

### 2.6 Apply Device Tags and Criticality

Device tags and criticality information can help security teams identify important endpoints.

**Recommendation:** Apply appropriate device tags and business criticality values according to organisational requirements.

### 2.7 Review Access and Administrative Privileges

Administrative privileges should be limited to authorised users.

**Recommendation:** Follow the principle of least privilege and review administrative access regularly.

### 2.8 Establish an Offboarding and Recovery Process

Organisations should have a documented process for removing devices from Defender when they are retired or no longer authorised.

**Recommendation:** Document and test the offboarding and recovery process before deploying the solution more widely.

## 3. Priority Areas

| Priority | Recommendation |
|---|---|
| High | Monitor endpoint health and security alerts |
| High | Maintain endpoint protection settings |
| Medium | Review device tags and criticality |
| Medium | Review administrative access |
| Medium | Document offboarding and recovery procedures |

## 4. Conclusion

This practical exercise helped me understand that successful onboarding is only one part of endpoint security.

Ongoing monitoring, protection configuration, alert investigation and recovery planning are also important for maintaining a secure endpoint environment.

## 5. Related Documentation

- [Onboarding Validation](../04-validation/onboarding-validation.md)
- [Device Health and Telemetry](../04-validation/device-health-and-telemetry.md)
- [Detection Test](../04-validation/detection-test.md)
- [Lessons Learned](../06-lessons-learned/challenges-and-troubleshooting.md)

---

*These are security recommendations for a training portfolio. They are not claims that every recommended control has already been implemented.*
