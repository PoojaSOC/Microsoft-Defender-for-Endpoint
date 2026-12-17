# Microsoft Defender for Endpoint – Onboarding Implementation

## 1. Overview

In this practical lab, I onboarded a Windows virtual machine to Microsoft Defender for Endpoint.

The purpose was to connect the endpoint to the Defender portal and verify that it appeared as an onboarded device.

## 2. Lab Environment

| Item | Details |
|---|---|
| Platform | Microsoft Defender for Endpoint |
| Environment | Controlled training lab |
| Virtual machine | WIN11-SOC-01 |
| Resource group | RG-Defender-Lab |
| Azure region | Australia East |
| Onboarding method | Local onboarding script |

**Note:** The Defender portal displayed Windows 10, version 22H2, build 19045.2846 for the onboarded device. I will use the portal's reported operating system details as the verification record.

## 3. Implementation Steps

### Step 1 – Prepare the Windows Virtual Machine

I accessed the Windows virtual machine prepared for the practical exercise.

I checked the endpoint before starting the onboarding process.

### Step 2 – Download the Onboarding Package

I accessed the Microsoft Defender portal and downloaded the onboarding package provided for the lab.

The package contained the local onboarding script.

I kept the access key and onboarding package private and did not include them in this GitHub repository.

### Step 3 – Prepare the Endpoint

During preparation, I checked the Defender components and identified that some services were not running.

I used the required Windows capability installation process to prepare the endpoint for onboarding.

### Step 4 – Run the Onboarding Script

I extracted the downloaded package and ran:

`WindowsDefenderATPLocalOnboardingScript.cmd`

I initially encountered an administrative permission issue.

After running the script with sufficient privileges, the onboarding process completed successfully.

The script displayed:

**Successfully onboarded machine to Microsoft Defender for Endpoint.**

### Evidence – Onboarding Script Success

The onboarding script completed successfully and confirmed that the endpoint was onboarded.

![Microsoft Defender onboarding script success](../screenshots-sanitised/scenario-1/03-WIN11-SOC-01-MDE-Onboarding-Success-sanitised.png)


### Step 5 – Verify the Device in the Defender Portal

I opened the Microsoft Defender portal and checked the device inventory.

The device appeared with:

- Onboarding status: Onboarded
- Health state: Active
- Device type: Workstation

This confirmed that the endpoint had successfully registered in the Defender portal.

### Evidence – Device Verification

The Defender portal showed the device as Active and Onboarded.

![Microsoft Defender device onboarding verification](../screenshots-sanitised/scenario-1/06-WIN1-Onboarding-and-Sensor-Health.png)

## 4. Implementation Outcome

The Windows endpoint was successfully onboarded to Microsoft Defender for Endpoint.

I confirmed the onboarding result through the success message from the script and the device information displayed in the Defender portal.

## 5. Related Documentation

- [Onboarding Method](../02-design/onboarding-method.md)
- [Configuration Decisions](configuration-decisions.md)
- [Test Plan](../04-validation/test-plan.md)
- [Evidence](../04-validation/evidence.md)

---

*This implementation was completed in a controlled training environment. Sensitive access keys, tenant information and credentials are not included.*
