# Module 03 — Microsoft 365 Subscriptions and Licensing

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B03 |
| Date | Not recorded |
| Level | Beginner |
| Environment | Ankit's CloudLab |
| Lab type | Simulated licence administration |
| Cost | £0 |
| Status | Completed with documented limitations |

This lab demonstrates Microsoft 365 licence administration, product selection, licence assignment, upgrades, removal and seat inventory verification.

## 2. Lab Environment

| Component | Details |
|---|---|
| Tool | Microsoft 365 Admin Center Simulator |
| Organisation | CloudLab Inc. |
| Domain | cloudlabinc.onmicrosoft.com |
| Documentation | Visual Studio Code |

## 3. Licensing Fundamentals

- **Subscription:** A commercial agreement for a Microsoft product or service.
- **Licence seat:** An entitlement available for assignment to a user.
- **Service plan:** An individual service or capability included within a product licence.
- **Group-based licensing:** Automatic licence assignment through eligible group membership.

Removing a user licence releases the seat for reuse but does not automatically reduce the subscription cost.

## 4. Microsoft 365 Product Comparison

| Product | Key capabilities |
|---|---|
| Business Basic | Business email, cloud storage and web-based Office applications |
| Business Standard | Business Basic plus desktop Office applications |
| Business Premium | Business Standard plus Intune, Entra ID P1 and Defender for Business |
| Office 365 E3 | Enterprise productivity services |
| Microsoft 365 E3 | Office 365 E3 plus enterprise Windows, identity and device management capabilities |

Exact entitlements depend on the purchased SKU and subscription terms.

### Microsoft Entra ID Licensing

| Licence | Key capabilities |
|---|---|
| Free | Basic identity management and MFA through security defaults |
| P1 | Conditional Access |
| P2 | Advanced identity protection and risk-based Conditional Access |

## 5. Initial Licence Inventory

Navigate to:

Microsoft 365 Admin Center → Billing → Licenses

| Product | Purchased | Assigned | Available |
|---|---:|---:|---:|
| Business Basic | 25 | 0 | 25 |
| Business Standard | 50 | 0 | 50 |
| Microsoft 365 E3 | 60 | 41 | 19 |
| Microsoft 365 E5 | 30 | 26 | 4 |
| Entra ID P1 | 50 | 0 | 50 |

The table represents selected products rather than the complete inventory.

### Overall Inventory

- Purchased: 530
- Assigned: 101
- Available: 429

![Initial licence inventory](../Screenshots/02-Beginner-Labs/Module-03/01-License-Inventory-Before.png)

## 6. Existing User Licence Inspection

1. Navigate to Users → Active users.
2. Select James Wilson.
3. Open Licenses and apps.
4. Verify the assigned Microsoft 365 E3 licence.

The existing licence was confirmed without modifying the account.

![Existing user licence](../Screenshots/02-Beginner-Labs/Module-03/02-Existing-User-License.png)

## 7. Test User Creation

A fictional employee was created to demonstrate the licence lifecycle.

| Field | Configuration |
|---|---|
| Display name | Sarah Mitchell |
| Username | sarah.mitchell@cloudlabinc.onmicrosoft.com |
| Department | HR |
| Job title | HR Assistant |
| Usage location | United Kingdom |
| Administrative role | Standard user |
| Initial licence | Microsoft 365 Business Basic |

### Procedure

1. Navigate to Users → Active users → Add a user.
2. Enter the fictional employee details.
3. Configure an automatically generated password.
4. Require a password change at first sign-in.
5. Select Business Basic.
6. Review the configuration and create the account.

![New user configuration](../Screenshots/02-Beginner-Labs/Module-03/03-New-User-License-Configuration.png)

## 8. Licence Assignment Verification

After creating the account, the licence inventory was inspected again.

| Metric | Before | After |
|---|---:|---:|
| Business Basic assigned | 0 | 1 |
| Business Basic available | 25 | 24 |
| Total assigned | 101 | 102 |
| Total available | 429 | 428 |

The simulator correctly reflected the licence assignment.

![Inventory after assignment](../Screenshots/02-Beginner-Labs/Module-03/04-License-Inventory-After-Assignment.png)

## 9. Licence Upgrade

### Scenario

The employee requires installed desktop Office applications. Business Standard provides the required entitlement.

### Procedure

1. Navigate to Users → Active users.
2. Select Sarah Mitchell.
3. Open Licenses and apps.
4. Select Microsoft 365 Business Standard.
5. Remove the superseded Business Basic assignment.
6. Save changes.
7. Verify the user licence and inventory.

![User licence upgrade](../Screenshots/02-Beginner-Labs/Module-03/05-User-License-Upgrade.png)

### Verification

| Metric | Before | After |
|---|---:|---:|
| Business Basic available | 24 | 25 |
| Business Standard available | 50 | 49 |
| Total assigned | 102 | 102 |
| Total available | 428 | 428 |

![Inventory after upgrade](../Screenshots/02-Beginner-Labs/Module-03/06-License-Inventory-After-Upgrade.png)

## 10. Licence Removal

Licence removal was simulated under the assumption that the required offboarding approvals and data preservation requirements had already been satisfied.

### Procedure

1. Select Sarah Mitchell under Active users.
2. Open Licenses and apps.
3. Uncheck Microsoft 365 Business Standard.
4. Save changes.
5. Return to Billing → Licenses.
6. Verify that the licence seat has been released.

The test account was retained.

![Inventory after removal](../Screenshots/02-Beginner-Labs/Module-03/07-License-Inventory-After-Removal.png)

## 11. Licence Lifecycle Results

| Stage | Basic available | Standard available | Total assigned |
|---|---:|---:|---:|
| Initial baseline | 25 | 50 | 101 |
| Initial assignment | 24 | 50 | 102 |
| Licence upgrade | 25 | 49 | 102 |
| Licence removal | 25 | 50 | 101 |

The licence inventory successfully returned to its original baseline.

## 12. Practical Results

| Test | Result |
|---|---|
| Initial inventory inspection | Pass |
| Existing user licence inspection | Pass |
| Fictional employee creation | Pass |
| Business Basic assignment | Pass |
| Business Standard upgrade | Pass |
| Upgrade inventory verification | Pass |
| Licence removal and seat recovery | Pass |

All seven simulated technical checks passed.

## 13. Troubleshooting Reference

| Issue | Recommended action |
|---|---|
| No available licence seats | Review inventory and request authorised reclamation or procurement |
| Desktop Office displays Unlicensed Product | Verify desktop application entitlement and activation |
| User cannot access mailbox | Check Exchange Online entitlement, service plan and provisioning |
| Group licence not inherited | Check direct membership, available seats and assignment errors |
| Licence assignment failure | Check usage location, capacity, permissions and conflicting service plans |

## 14. Security and Administrative Considerations

- Obtain approval before assigning or removing licences.
- Follow the principle of least privilege.
- Verify available seats and usage location.
- Protect credentials and redact passwords from screenshots.
- Block sign-in and revoke sessions during approved employee offboarding.
- Preserve required business data and check retention policies before removing licences.
- Verify changes and document administrative actions.

## 15. Lab Limitations

This exercise was conducted entirely within a third-party simulator.

The following were not verified:

- Live Microsoft 365 licence administration.
- Actual Exchange Online mailbox provisioning.
- Desktop Office activation.
- Individual service plan configuration.
- Group-based licence assignment.
- Actual billing changes.
- Complete employee offboarding and data retention enforcement.

The results demonstrate simulated administrative workflows and inventory behaviour rather than production Microsoft 365 functionality.

## 16. Official References

- [Assign licences to users](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users)
- [Manage group-based licensing](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses)
- [Compare Microsoft 365 Business products](https://www.microsoft.com/en-gb/microsoft-365/business/compare-all-microsoft-365-business-products)
- [Microsoft 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library)

## 17. Conclusion

The simulated Microsoft 365 licence lifecycle was successfully demonstrated through inventory inspection, user creation, licence assignment, product upgrade and licence removal.

All seven simulated technical checks passed, with the licence inventory returning to its original baseline.

No subscriptions were purchased, and no financial costs were incurred.

---

[Previous — Module 02](Module-02-Cloud-Computing.md) · [Project home](../README.md) · [Next — Module 04](Module-04-Tenants-Domains-DNS.md)
