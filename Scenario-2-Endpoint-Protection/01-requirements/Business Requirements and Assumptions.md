# Business Requirements and Assumptions

## 1. Business Scenario

Contoso Professional Services wants to strengthen endpoint security across its Windows environment. The organisation is concerned about ransomware, malicious Office documents, credential theft, unauthorised scripts and potentially unwanted applications.

A controlled pilot was required to assess endpoint protection settings before considering wider deployment.

## 2. Business Requirements

The pilot should support the following security requirements:

| ID | Requirement | Security objective |
|---|---|---|
| BR01 | Configure Microsoft Defender Antivirus | Improve malware prevention and detection |
| BR02 | Enable cloud-delivered protection | Use cloud intelligence to support threat detection |
| BR03 | Configure Network Protection | Help protect endpoints from malicious network destinations |
| BR04 | Configure PUA protection | Prevent potentially unwanted applications |
| BR05 | Deploy relevant ASR rules | Reduce exposure to common attack techniques |
| BR06 | Enable Tamper Protection | Help prevent unauthorised changes to security settings |
| BR07 | Validate endpoint controls | Confirm configuration and collect test evidence |
| BR08 | Review security recommendations | Identify and prioritise security improvements |
| BR09 | Plan controlled enforcement | Define conditions for moving suitable ASR rules from Audit to Block |
| BR10 | Document exceptions and rollback | Support safe and controlled policy changes |

## 3. Assumptions

The project was based on the following assumptions:

- A Windows 11 virtual machine was available for pilot testing.
- Microsoft Defender and Microsoft Intune lab access was available.
- The pilot security group could be created and assigned to the endpoint.
- Security policies could be configured within the permissions and features available in the lab.
- Safe testing would be used rather than real malware or harmful attack activity.
- The pilot configuration would not be treated as a production-wide deployment.

## 4. Licensing and Lab Limitations

The practical work was completed using the available training lab and tenant resources.

The following limitations were considered:

- Available Microsoft licensing and tenant features depended on the lab environment.
- Some Defender features or portal capabilities might not be available in every lab configuration.
- EDR in Block Mode was not enabled during this exercise.
- ASR rules remained in Audit mode during the pilot.
- Validation results were limited to the evidence available from the lab.

Exact licensing entitlements were not independently confirmed as part of this document.

## 5. Requirements Outcome

The business requirements provided the basis for the pilot design and implementation.

The project focused on configuring endpoint protection, assessing security controls, collecting evidence and documenting recommendations before considering wider enforcement.

