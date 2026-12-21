# Microsoft Defender for Endpoint – Rollback Plan

## 1. Objective

The purpose of this rollback plan is to provide a safe recovery process if the endpoint protection policies cause unexpected issues on the Windows pilot device.

## 2. Pilot Scope

| Item | Details |
|---|---|
| Pilot device | WIN11-SOC-02 |
| Security group | SG-MDE-Windows-Pilot |
| Management platform | Microsoft Intune |
| Antivirus policy | MDE-Windows-Pilot-Antivirus-Protection |
| ASR policy | MDE-Windows-Pilot-ASR-Rules |

## 3. Rollback Triggers

Rollback may be considered if:

- Business applications stop working after a policy change.
- Legitimate scripts or processes are blocked.
- Users experience unexpected endpoint issues.
- Security policies cause operational disruption.
- A configuration change produces unintended results.

## 4. Rollback Procedure

If a pilot protection policy causes unexpected issues:

1. Review the issue and identify the affected policy.
2. Remove `WIN11-SOC-02` from `SG-MDE-Windows-Pilot` if the entire pilot assignment needs to be stopped.
3. Alternatively, unassign the pilot group from the affected Intune security policy.
4. Restore the previous approved antivirus or endpoint protection settings.
5. Allow the device to receive the updated policy.
6. Check Microsoft Defender Antivirus and real-time protection status.
7. Review the device status and available security events in Microsoft Defender.
8. Record the issue, action taken and final outcome.

## 5. Recovery Verification

After rollback, verify that:

- Microsoft Defender Antivirus is enabled.
- Real-time protection is working.
- The device is operating normally.
- The affected policy is no longer applying as intended.
- No new operational issues are observed.

## 6. Exclusions and Exceptions

No antivirus exclusions were configured as part of this exercise.

Any future exclusions must be justified, reviewed and approved before implementation.

## 7. Scope and Safety Considerations

The policies were restricted to the `SG-MDE-Windows-Pilot` group.

Rollback actions should be performed by an authorised administrator. Removing a device from a group or unassigning a policy does not necessarily reverse every setting immediately; policy synchronisation and device verification are required.

## 8. Conclusion

This rollback plan provides a controlled recovery approach for the Scenario 2 pilot environment. It helps minimise operational disruption while maintaining visibility of endpoint security status.
