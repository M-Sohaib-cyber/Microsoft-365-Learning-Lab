# Module 01 — Microsoft 365 Fundamentals and Architecture

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B01 |
| Date | 2 December 2026 |
| Level | Beginner |
| Environment | Ankit's CloudLab |
| Lab type | Simulated administration |
| Cost | £0 |
| Status | Completed with documented limitations |
| Practical verification | 7/7 checks passed |

## 2. Objectives

Develop a foundational understanding of Microsoft 365 architecture, core services, identity management, licensing, administrative roles and service health monitoring.

## 3. Learning Outcomes

- Understand Microsoft 365 fundamentals and architecture.
- Differentiate Microsoft 365 from traditional Microsoft Office.
- Identify core Microsoft 365 services and their responsibilities.
- Understand authentication, authorisation and licensing.
- Differentiate Microsoft Entra ID from traditional AD DS.
- Understand role-based access control and least privilege.
- Navigate the Microsoft 365 Admin Center.
- Interpret service health information.
- Identify appropriate administration portals for IT support scenarios.

## 4. Tools and Resources

| Tool | Purpose |
|---|---|
| Windows 11 | Host operating system |
| Web browser | Access the simulated environment |
| Ankit's CloudLab | Microsoft 365 administration simulation |
| Visual Studio Code | Technical documentation |
| PowerShell 7 | Local project and directory management |
| Notion | Technical reference notes |

No paid Microsoft 365 subscription or live tenant was required.

## 5. Microsoft 365 Core Services

| Service | Responsibility |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Exchange Online | Hosted email, calendars and mailboxes |
| Outlook | Email and calendar client |
| SharePoint Online | Organisational document management and collaboration |
| OneDrive for Business | Individual work file storage and sharing |
| Microsoft Teams | Communication and collaboration |
| Microsoft Intune | Endpoint and application management |
| Microsoft Defender | Threat protection, detection and response |
| Microsoft Purview | Data protection, governance and compliance |
| Microsoft 365 Apps | Productivity applications |

Service availability depends on licensing and configuration.

## 6. Microsoft 365 Architecture

Microsoft Entra ID provides cloud identity and authentication for Microsoft 365 applications.

The conceptual access process is:

1. A user attempts to access a Microsoft 365 application.
2. Microsoft Entra ID authenticates the user.
3. Applicable access policies are evaluated.
4. An appropriate token is issued when requirements are satisfied.
5. The application presents the access token to the service.
6. The service validates the token and checks applicable permissions and entitlement.

Authentication verifies identity, authorisation determines permitted access, and licensing determines service entitlement.

These are distinct concepts. Successful authentication does not automatically grant access to every Microsoft 365 resource.

## 7. Practical Implementation

### 7.1 Microsoft 365 Admin Center Dashboard

Procedure:

1. Open Ankit's CloudLab.
2. Launch the Microsoft 365 Admin Center simulator.
3. Navigate to Home.
4. Inspect the organisation details and resource inventory.

Observed results:

| Resource | Value |
|---|---|
| Organisation | CloudLab Inc. |
| Tenant domain | cloudlabinc.onmicrosoft.com |
| Total users | 68 |
| Active users | 68 |
| Groups | 27 |
| Assigned licences | 101 |
| Total licences | 530 |
| Available licences | 429 |
| Teams | 7 |
| SharePoint sites | 8 |

The user count increased from 67 to 68 and the assigned licence count increased from 100 to 101 compared with the [Day 0 baseline](../01-Environment-Setup/Environment-Setup.md). This is consistent with the user creation and licence assignment performed during environment setup.

![Admin Center Dashboard](../Screenshots/02-Beginner-Labs/Module-01/01-Admin-Center-Dashboard.png)

### 7.2 User Account Inspection

Procedure:

1. Navigate to Users.
2. Select Active users.
3. Search for James Wilson.
4. Open the user account.
5. Inspect the account properties.

Observed account details:

| Property | Value |
|---|---|
| Display name | James Wilson |
| User principal name | james.wilson@cloudlabinc.onmicrosoft.com |
| Job title | IT Support Technician |
| Department | IT Support |
| Office | Newcastle |
| Usage location | GB |
| Country | India |

The fictional account created during Day 0 remained available in the simulator.

An inconsistency was observed between the intended UK-based employee profile and the displayed country attribute. Usage location and country are separate properties. The cause of the discrepancy was not established.

No account properties were modified during this inspection.

![User Account Details](../Screenshots/02-Beginner-Labs/Module-01/02-User-Account-Details.png)

### 7.3 Licence Assignment Verification

Procedure:

1. Open the James Wilson account.
2. Select Licenses and apps.
3. Inspect the assigned product licences.
4. Review the displayed licence availability.

Observed licence inventory:

| Licence | Total | Assigned | Available |
|---|---:|---:|---:|
| Microsoft 365 Business Basic | 25 | 0 | 25 |
| Microsoft 365 Business Standard | 50 | 0 | 50 |
| Microsoft 365 E3 | 60 | 41 | 19 |
| Microsoft 365 E5 | 30 | 26 | 4 |
| Microsoft Entra ID P1 | 50 | 0 | 50 |
| Microsoft Entra ID P2 | 10 | 4 | 6 |

The displayed assigned counts were calculated by subtracting available licences from total licences.

Microsoft 365 E3 remained selected for James Wilson.

E3 licence utilisation: 41 out of 60 licences, approximately 68.3%.

The table represents the visible products rather than the entire tenant inventory.

No licences were added or removed.

![Licence Assignment](../Screenshots/02-Beginner-Labs/Module-01/03-User-License-Assignment.png)

### 7.4 Administrative Role Verification

Procedure:

1. Open the James Wilson account.
2. Select Roles.
3. Inspect the selected administrative roles.

Observed results:

- Helpdesk Administrator was selected.
- Global Administrator was not selected.
- The simulator's standard User option was selected.

This demonstrates the concept of assigning limited administrative privileges according to job responsibilities.

Security principles:

- Role-Based Access Control (RBAC).
- Principle of Least Privilege (PoLP).
- Avoidance of unnecessary Global Administrator privileges.

Actual permission enforcement was not tested.

![Administrative Roles](../Screenshots/02-Beginner-Labs/Module-01/04-User-Administrative-Roles.png)

### 7.5 Specialist Administration Centres

Procedure:

1. Close the user account panel.
2. Return to the Admin Center.
3. Locate the Admin centers navigation section.
4. Identify the available specialist administration areas.

| Administration area | Responsibility |
|---|---|
| Exchange | Email and mailbox administration |
| Exchange — Mail flow | Message tracing and mail flow rules |
| Exchange — Recipients + Hybrid | Recipient and hybrid Exchange administration |
| SharePoint — Content + Search | Content and search management |
| SharePoint | Sites, libraries and sharing |
| Teams | Communication and collaboration policies |
| Defender | Security incidents and threat protection |
| Compliance | Microsoft Purview capabilities |
| Endpoint Manager | Microsoft Intune capabilities |
| Entra ID | Identity and access management |

The simulator uses some older Microsoft product terminology.

Navigation visibility was verified. Individual specialist portal functionality was not tested.

![Specialist Admin Centers](../Screenshots/02-Beginner-Labs/Module-01/05-Specialist-Admin-Centers.png)

### 7.6 Billing and Administrative Navigation

The following navigation areas were identified:

- Purchase services.
- Your products.
- Licenses.
- Bills and payments.
- Setup.
- Reports.
- Roles and admins.
- Organisation settings.
- Security and Identity.
- Exchange threat protection.
- Health.
- Hands-on Labs — Break/Fix.

The Break/Fix section is a CloudLab-specific learning feature and was not explored during this module.

No purchases or configuration changes were performed.

![Billing and Health Navigation](../Screenshots/02-Beginner-Labs/Module-01/06-Billing-and-Health-Navigation.png)

### 7.7 Service Health Monitoring

Procedure:

1. Navigate to Health.
2. Open the Service health overview.
3. Review the displayed service statuses.
4. Identify simulated incidents and advisories.

Dashboard summary:

| Status | Count |
|---|---:|
| Healthy | 10 |
| Active issues | 2 |
| Advisories | 4 |

Visible service statuses:

| Service | Status |
|---|---|
| Exchange Online | Healthy |
| SharePoint Online | Healthy |
| OneDrive for Business | Service degradation |
| Microsoft Teams | Healthy |
| Microsoft Entra ID | Healthy |
| Microsoft Intune | Healthy |
| Microsoft Purview | Advisory |
| Microsoft Defender XDR | Healthy |
| Microsoft 365 Apps | Healthy |

The Service health page loaded successfully.

The displayed information represents simulated incidents, not actual Microsoft service availability.

![Service Health Overview](../Screenshots/02-Beginner-Labs/Module-01/07-Service-Health-Overview.png)

## 8. IT Support Troubleshooting Scenarios

| Scenario | Initial investigation |
|---|---|
| Outlook desktop cannot receive emails but webmail works | Client connectivity, synchronisation and authentication |
| Multiple employees cannot send or receive emails | Incident scope, network connectivity and Microsoft 365 service health |
| User can sign in but cannot access their mailbox | Exchange Online licensing and mailbox provisioning |
| Teams channel document cannot be accessed | SharePoint permissions and membership |
| Private Teams chat file cannot be accessed | OneDrive sharing permissions |
| Corporate laptop fails compliance | Intune device status and compliance policies |
| Suspicious phishing email | Microsoft Defender |
| Sensitive information shared externally | Microsoft Purview DLP |

Recommended troubleshooting workflow:

1. Establish the scope and collect evidence.
2. Check connectivity and service health.
3. Identify the affected service.
4. Investigate relevant identity, licensing and permissions.
5. Apply an authorised solution or escalate.
6. Verify resolution.
7. Document the findings.

## 9. Practical Results

| Test ID | Verification | Result |
|---|---|---|
| B01-T01 | Dashboard accessibility | Pass |
| B01-T02 | User account persistence | Pass |
| B01-T03 | E3 licence assignment display | Pass |
| B01-T04 | Helpdesk Administrator role display | Pass |
| B01-T05 | Specialist admin centre navigation | Pass |
| B01-T06 | Billing and health navigation | Pass |
| B01-T07 | Service health page accessibility | Pass |

Total checks: 7

Passed: 7

Failed: 0

Simulated inspection success rate: 100%.

These results verify the observed simulator interface and displayed information only.

## 10. Lab Limitations

- No live Microsoft 365 tenant was available.
- CloudLab is a third-party simulator.
- Actual Microsoft 365 service provisioning was not tested.
- Administrative permission enforcement was not tested.
- Specialist admin centre functionality was not independently verified.
- The user profile displayed an inconsistent country attribute.
- A role display inconsistency and group management loading issue were previously observed during Day 0.
- Service health information was simulated.
- No production systems or real employee accounts were used.

## 11. Lessons Learned

- Microsoft 365 is an integrated platform rather than a single application.
- Identity, licensing and administrative permissions serve different purposes.
- Outlook is a client, whereas Exchange Online is a hosted email service.
- OneDrive is primarily individual-oriented storage, while SharePoint supports shared organisational content.
- Microsoft Teams integrates with several underlying Microsoft 365 services.
- Microsoft Entra ID and Intune provide complementary identity and endpoint management capabilities.
- Service health should be considered before making unnecessary configuration changes.
- Least privilege is essential when assigning administrative roles.

## 12. Official References

- [Microsoft 365 Documentation](https://learn.microsoft.com/en-us/microsoft-365/)
- [Microsoft 365 Admin Center Documentation](https://learn.microsoft.com/en-us/microsoft-365/admin/)
- [Microsoft Entra Documentation](https://learn.microsoft.com/en-us/entra/)
- [Microsoft 365 Service Descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library)
- [Microsoft Intune Documentation](https://learn.microsoft.com/en-us/intune/)
- [Ankit's CloudLab](https://ankitcloudlab.in/)

## 13. Conclusion

The simulated Admin Center inspection was completed. All seven defined interface inspection checks passed.

This module established foundational knowledge of Microsoft 365 architecture, service integration, identity management, licensing, administrative roles and service health monitoring.

The results document observed simulator behaviour, not production-level Microsoft 365 administration.

**Total expenditure:** £0

---

[Previous — Environment setup](../01-Environment-Setup/Environment-Setup.md) · [Project home](../README.md) · [Next — Module 02](Module-02-Cloud-Computing.md)
