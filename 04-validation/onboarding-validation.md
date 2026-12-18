# Microsoft Defender for Endpoint – Onboarding Validation

## 1. Purpose

After completing the onboarding process, I verified that the Windows endpoint was successfully connected to Microsoft Defender for Endpoint.

The purpose of this validation was to confirm that the device appeared in the Defender portal and showed the expected onboarding status.

## 2. Validation Process

I opened the Microsoft Defender portal and navigated to the device inventory.

I located the Windows pilot device and reviewed its device information.

### Evidence – Device Inventory Before Onboarding

This screenshot shows the device before it was onboarded to Microsoft Defender for Endpoint.

![Device inventory before onboarding](../screenshots-sanitised/scenario-1/01-device-inventory-before-onboarding.png)

## 3. Validation Results

The Defender portal displayed the following information:

| Validation item | Observed result |
|---|---|
| Device type | Workstation |
| Operating system | Windows 10 64-bit |
| Operating system release | 22H2 |
| Build | 19045.2846 |
| Domain | Workgroup |
| Onboarding status | Onboarded |
| Health state | Active |

### Evidence – Device Inventory After Onboarding

![Microsoft Defender device inventory showing onboarded device](../screenshots-sanitised/scenario-1/04-WIN11-SOC-01-Device-Inventory-Onboarded.png)
## 4. Onboarding Confirmation

The onboarding script displayed the following success message:

**Successfully onboarded machine to Microsoft Defender for Endpoint.**

![Successful Microsoft Defender for Endpoint onboarding](../screenshots-sanitised/scenario-1/03-WIN11-SOC-01-MDE-Onboarding-Success-sanitised.png)

I also confirmed that the device appeared in the Defender portal with an Onboarded status.

Both checks supported the successful completion of the onboarding process.

![Device onboarding and health status in Microsoft Defender portal](../screenshots-sanitised/scenario-1/06-WIN1-Onboarding-and-Sensor-Health.png)

### Evidence – Onboarding Status Verification

![Microsoft Defender onboarding status verified](../screenshots-sanitised/scenario-1/05-WIN1-MDE-Onboarding-Status-Verified.png)

## 5. Outcome

The Windows endpoint was successfully onboarded and visible in the Microsoft Defender portal.

This confirmed that the onboarding configuration had been applied successfully in the controlled training environment.

## 6. Supporting Evidence

Supporting screenshots will be stored in the `screenshots-sanitised` folder.

See the [Evidence Register](evidence.md) for the evidence list.

## 7. Related Documentation

- [Onboarding Steps](../03-implementation/onboarding-steps.md)
- [Pre-Onboarding Diagnostics](../03-implementation/pre-onboarding-diagnostics.md)
- [Test Plan](test-plan.md)
- [Expected vs Actual Results](expected-vs-actual-results.md)

---

*Validation results are based on observations from my practical training lab.*
