
# Microsoft Defender for Endpoint – Rollback and Recovery Plan

## 1. Objective

The purpose of this rollback plan is to provide a safe and controlled recovery process if Microsoft Defender endpoint protection policies cause unexpected issues on the Windows pilot device.

The plan aims to minimise operational disruption while maintaining appropriate endpoint security.

## 2. Pilot Scope

| **Item**            | **Details**                              |
| ------------------- | ---------------------------------------- |
| Pilot device        | `WIN11-SOC-02`                           |
| Security group      | `SG-MDE-Windows-Pilot`                   |
| Management platform | Microsoft Intune                         |
| Security platform   | Microsoft Defender for Endpoint          |
| Antivirus policy    | `MDE-Windows-Pilot-Antivirus-Protection` |
| ASR policy          | `MDE-Windows-Pilot-ASR-Rules`            |
| Deployment approach | Controlled pilot                         |

The policies were assigned to a dedicated pilot security group rather than all users or devices in the tenant.

## 3. Rollback Triggers

Rollback may be considered if:

- Business applications stop working after a policy change.
- Legitimate scripts or processes are blocked.
- Users experience unexpected endpoint issues.
- Security policies cause operational disruption.
- A configuration change produces unintended results.

## 4. Antivirus Policy Rollback Procedure

If the pilot Antivirus policy causes unexpected issues, follow these steps:

1. Review the issue and identify the affected policy.
2. Remove `WIN11-SOC-02` from `SG-MDE-Windows-Pilot` if the entire pilot assignment needs to be stopped.
3. Alternatively, unassign the pilot group from the affected Intune security policy.
4. Check the previously approved Defender Antivirus configuration, where available.
5. Restore the previous approved settings where they can be confirmed.
6. Allow the device to synchronise with the updated policy.
7. Check Microsoft Defender Antivirus and real-time protection status.
8. Review the device health and available security events in Microsoft Defender.
9. Record the issue, actions taken and final outcome.

**Baseline limitation:** The original Antivirus configuration was not separately exported before the new policy was applied. Therefore, the exact previous settings must be verified before attempting a full configuration rollback.

## 5. ASR Rollback and Recovery Procedure

If an Attack Surface Reduction (ASR) rule affects a legitimate application or process, follow these steps:

1. Identify the affected device and application.
2. Review Microsoft Defender alerts and ASR events.
3. Identify the ASR rule associated with the issue.
4. Confirm whether the affected application or process is legitimate.
5. Obtain security approval before changing the policy.
6. If the affected rule is in Block mode, change only that rule to Audit mode. Use Disabled only when justified and approved.
7. Synchronise the affected device with Microsoft Intune.
8. Test the application again.
9. Review security events and confirm normal operation.
10. Record the investigation, policy changes and recovery outcome.

**Current ASR status:** All seven selected ASR rules remain in Audit mode on `WIN11-SOC-02`. No Block-mode enforcement has been performed during this pilot. The ASR rollback procedure is documented for potential future enforcement.

## 6. Recovery Verification

After a rollback or policy adjustment, verify that:

- Microsoft Defender Antivirus is enabled.
- Real-time protection is working.
- The device is operating normally.
- The affected policy has synchronised.
- The unwanted policy behaviour has been resolved.
- Relevant security events and alerts have been reviewed.
- No further operational issues are observed.

## 7. Exclusions and Exceptions

No Antivirus exclusions were configured as part of this exercise.

Any future exclusions must be justified, reviewed and approved before implementation.

Do not disable all ASR rules to resolve an issue affecting one application. Review the specific rule and consider a targeted policy change.

## 8. Scope and Safety Considerations

- The policies were restricted to the `SG-MDE-Windows-Pilot` group.
- Rollback actions should be performed by an authorised administrator.
- Removing a device from a group or unassigning a policy does not necessarily reverse every setting immediately.
- Policy synchronisation and endpoint verification are required.
- Previous approved settings should be checked before restoring the original configuration.
- All rollback actions and exceptions should be documented.

## 9. Conclusion

This rollback plan provides a controlled recovery approach for the Scenario 2 pilot environment.

It covers Microsoft Defender Antivirus and ASR policy recovery, including rollback triggers, recovery steps, validation checks and security considerations.

The documented approach supports controlled pilot management while helping minimise operational disruption and maintain endpoint security.


## 10. Supporting Evidence

The following screenshots show the endpoint protection policies covered by this rollback plan.

### 10.1 Microsoft Defender Antivirus Policy

![Antivirus Policy Configuration](../screenshots-sanitised/02-MDE-Antivirus-Protection-Configuration.png)

### 10.2 Attack Surface Reduction Policy

![ASR Policy Configuration](../screenshots-sanitised/08-MDE-ASR-Policy-Configuration.png)
