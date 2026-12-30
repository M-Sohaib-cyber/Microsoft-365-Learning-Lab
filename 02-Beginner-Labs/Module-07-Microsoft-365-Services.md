# Module 07 — Introduction to Microsoft 365 Services

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B07 |
| Date | Not recorded |
| Level | Beginner |
| Environment | Ankit's CloudLab |
| Lab type | Read-only simulated administrative investigation |
| Cost | Not recorded |
| Status | Completed with documented limitations |

The objective of this lab was to develop practical familiarity with the Microsoft 365 service ecosystem, understand the responsibilities of individual services and identify appropriate administrative tools for common IT service desk incidents.

## 2. Lab Environment

- Focus: Service administration, troubleshooting, security and access management

All investigations were conducted in a simulated environment. No production systems or organisation-wide policies were modified.

**Reading the screenshots:** CloudLab combines several services under Security & Identity and uses older labels such as Endpoint Manager. The routes and controls below describe this simulator. A portal that failed to open here may still be available in Microsoft 365.

## 3. Microsoft 365 Service Overview

| Service | Primary responsibility |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Exchange Online | Email and mailbox administration |
| SharePoint Online | Organisational document management |
| OneDrive for Business | Individual work file storage |
| Microsoft Teams | Communication and collaboration |
| Microsoft 365 Apps | Productivity applications |
| Microsoft Intune | Device and application management |
| Microsoft Defender | Threat detection and protection |
| Microsoft Purview | Data security, governance and compliance |

## 4. Exchange Online

### 4.1 Mailbox Administration

Navigated to the Exchange Admin Center and inspected existing user mailboxes.

Information available included:

- Display name
- Email address
- Mailbox type
- Storage utilisation
- Forwarding status
- Archive status

For example, Ankit Sharma's mailbox showed 6.53 GB of storage used against a 100 GB quota.

![Exchange mailbox administration](../Screenshots/02-Beginner-Labs/Module-07/01-Exchange-Mailboxes.png)

### 4.2 Mail Flow and Transport Rules

Inspected existing transport rules controlling email processing and security.

Examples included:

- Blocking messages containing known malicious attachment hashes.
- Adding external sender warning banners.
- Blocking automatic forwarding to external personal email addresses.
- Protecting sensitive HR information.

Transport rules can automatically apply actions when predefined message conditions are met. The attachment-hash example is a CloudLab rule. Check the supported Exchange Online conditions in Section 16 before designing a production rule.

![Exchange mail flow rules](../Screenshots/02-Beginner-Labs/Module-07/02-Exchange-Mail-Flow-Rules.png)

### 4.3 Message Trace

Message trace is a diagnostic tool used to investigate email delivery.

The direct navigation option did not respond. An alternative working route was identified:

Reports → Diagnostics → Message trace

The simulator displayed messages with different delivery outcomes, including delivered, blocked and phishing-related quarantine events.

![Exchange message trace](../Screenshots/02-Beginner-Labs/Module-07/03-Message-Trace.png)

A simulated message titled "URGENT: Wire transfer" was identified as high-confidence phishing and quarantined.

The individual delivery report could not be opened due to a simulator limitation.

### Service Desk Application

When investigating a missing email, collect:

- Sender address
- Recipient address
- Date and approximate time
- Message subject
- Non-delivery report, if available

An email appearing in Sent Items does not guarantee successful delivery.

## 5. SharePoint Online

### 5.1 Active Sites

Navigated to the SharePoint Admin Center and inspected existing organisational sites.

The simulator displayed seven active sites with approximately 1,775.3 GB of storage used.

![SharePoint active sites](../Screenshots/02-Beginner-Labs/Module-07/04-SharePoint-Active-Sites.png)

Different sites had different storage allocations, sensitivity labels and external sharing configurations.

### 5.2 Finance Site Overview

Inspected the Finance departmental site.

| Property | Configuration |
|---|---|
| Site type | Team site |
| Owner | finance-leads@contoso.com |
| Storage used | 412.8 GB |
| Storage quota | 500 GB |
| Sensitivity | Confidential |
| Hub | Finance hub |

![Finance site overview](../Screenshots/02-Beginner-Labs/Module-07/05-SharePoint-Finance-Overview.png)

### 5.3 SharePoint Permissions

Inspected the standard SharePoint site permission groups.

| Group | Permission level |
|---|---|
| Site Owners | Full Control |
| Site Members | Edit |
| Site Visitors | Read |

![Finance site permissions](../Screenshots/02-Beginner-Labs/Module-07/06-SharePoint-Finance-Permissions.png)

These permission levels demonstrate the principle of least privilege.

A SharePoint site owner is not automatically a Microsoft 365 Global Administrator.

### 5.4 External Sharing

Inspected sharing restrictions for the confidential Finance site.

| Setting | Configuration |
|---|---|
| External sharing | Only people in your organisation |
| Default sharing link | Specific people |
| Default link permission | View |
| Guest sharing | Not allowed |

![Finance site sharing configuration](../Screenshots/02-Beginner-Labs/Module-07/07-SharePoint-Finance-Sharing.png)

The displayed configuration restricts external sharing and defaults to targeted, read-only sharing links.

Internal employees still require appropriate resource permissions.

### Service Desk Application

When an employee cannot access a SharePoint document, investigate:

1. User identity and account status.
2. Relevant security group membership.
3. Site permissions.
4. Document library, folder and file permissions.
5. Applicable access and sharing policies.

A Microsoft 365 licence does not automatically grant access to confidential departmental resources.

## 6. Microsoft Teams

### 6.1 Teams Admin Center

Explored the Microsoft Teams administrative dashboard.

The simulator displayed:

- Seven active teams.
- Twenty-one channels.
- Two Teams policies.
- Two meeting policies.

![Teams admin dashboard](../Screenshots/02-Beginner-Labs/Module-07/08-Teams-Admin-Dashboard.png)

### 6.2 Team Membership

Inspected existing teams and their membership information.

Available information included:

- Team privacy
- Members
- Owners
- Channel count
- Classification

![Teams membership](../Screenshots/02-Beginner-Labs/Module-07/09-Teams-Membership.png)

The simulator displayed some team names as undefined. Membership and privacy information remained visible, but team identification was limited.

### 6.3 Teams Policies

Compared the organisation-wide default policy with a restricted custom policy for interns.

| Setting | Global Default | Restricted-Interns |
|---|---|---|
| Meeting chat | Enabled | Enabled |
| Private channels | Enabled | Disabled |
| Guest access | Enabled | Disabled |
| External access | Enabled | Disabled |

![Teams policies](../Screenshots/02-Beginner-Labs/Module-07/10-Teams-Policies.png)

The simulated policies demonstrate how different categories of employees can have different collaboration capabilities. CloudLab combines these controls in one table. In Teams, meeting policies govern meeting chat, while guest access has a separate organisation-wide setting. The table does not establish that the intern policy alone can disable guest access.

### Service Desk Application

If a Teams feature is unavailable to an employee, investigate their assigned policies before reinstalling the application.

Files uploaded to standard Teams channels are stored in SharePoint.

Files uploaded directly into Teams chats from a device are stored in the uploader's OneDrive and shared with chat participants.

## 7. Microsoft Intune

Microsoft Intune provides cloud-based device and application management.

Its capabilities include:

- Device enrolment.
- Configuration policies.
- Device compliance.
- Application management.
- Endpoint security configuration.

Attempted to access Intune through the Endpoint Manager navigation option.

![Intune simulator limitation](../Screenshots/02-Beginner-Labs/Module-07/11-Intune-Simulator-Limitation.png)

The simulator did not provide a functional dedicated Intune portal.

Device enrolment and compliance configuration could therefore not be practically tested during this lab.

### MDM and MAM

| Technology | Purpose |
|---|---|
| Mobile Device Management (MDM) | Manage and configure devices |
| Mobile Application Management (MAM) | Manage and protect organisational data within supported applications |

Intune can report device compliance status to Microsoft Entra ID, where Conditional Access evaluates applicable access requirements.

## 8. Email Security and Threat Protection

The dedicated Defender Admin Center was unavailable.

An alternative route was identified through:

Microsoft 365 Admin Center → Exchange threat protection

### 8.1 Email Authentication

Inspected email authentication configuration.

| Technology | Purpose |
|---|---|
| SPF | Identifies authorised email-sending sources |
| DKIM | Uses digital signatures to verify signed message content and signing domains |
| DMARC | Provides domain alignment checks, policy instructions and reporting |

![Email authentication](../Screenshots/02-Beginner-Labs/Module-07/12-Email-Authentication.png)

The simulator displayed a valid SPF record and enabled DKIM configuration.

No authentication records or signing keys were modified.

### 8.2 Email Quarantine

Inspected quarantine policies and existing quarantined messages.

| Release permission | Purpose |
|---|---|
| Admin only | Release restricted to authorised administrators |
| Request release | Users may request release approval |
| Direct release | Users may release eligible messages |

![Email quarantine](../Screenshots/02-Beginner-Labs/Module-07/13-Email-Quarantine.png)

A simulated high-confidence phishing message was identified within quarantine.

No messages were released or deleted.

### 8.3 Defender Threat Policies

Additional security functionality was discovered through:

Security & Identity → Threat policies

Inspected existing anti-phishing and anti-spam policies.

![Defender threat policies](../Screenshots/02-Beginner-Labs/Module-07/14-Defender-Threat-Policies.png)

The available settings demonstrated:

- Impersonation protection.
- Spoof intelligence.
- Mailbox intelligence.
- Quarantine actions.
- External sender safety warnings.

This provided introductory exposure to Microsoft 365 email threat protection without requiring access to the dedicated Defender portal.

## 9. Microsoft Purview and Audit

The dedicated Compliance Admin Center was unavailable.

Limited audit functionality was accessible through:

Security & Identity → Audit log

### 9.1 Audit Log Search

Inspected the simulated audit search interface and previous search summaries.

![Audit log search](../Screenshots/02-Beginner-Labs/Module-07/15-Audit-Log-Search.png)

Audit logs support investigations involving activities such as:

- File deletion.
- User sign-ins.
- Mailbox access.
- Group membership changes.
- Administrative activities.

### 9.2 Audit Investigation Attempt

Attempted to search for the following activity:

| Parameter | Value |
|---|---|
| Activity | FileDeleted |
| Start date | 23 December 2026 |
| End date | 29 December 2026 |
| User filter | None |

![Audit search attempt](../Screenshots/02-Beginner-Labs/Module-07/16-Audit-Search-Attempt.png)

The search button did not produce new results.

The audit interface and existing search summaries were successfully inspected, but execution of a new audit search could not be verified.

### Defender and Purview

| Microsoft Defender | Microsoft Purview |
|---|---|
| Threat protection | Data protection |
| Phishing and malware detection | Data Loss Prevention |
| Security investigation | Audit and compliance |
| Incident response | Retention and information governance |

## 10. Microsoft 365 Message Center

Discovered an alternative route to Message Center:

Security & Identity → Message Center

![Microsoft 365 Message Center](../Screenshots/02-Beginner-Labs/Module-07/17-Message-Center.png)

Inspected simulated announcements covering:

- Microsoft Teams feature changes.
- Conditional Access policy templates.
- Legacy authentication retirement.
- SharePoint feature improvements.
- Microsoft Purview sensitivity labels.

Message Center helps administrators prepare for upcoming service changes and required administrative actions.

### Service Health and Message Center

| Service Health | Message Center |
|---|---|
| Active incidents | Upcoming changes |
| Service degradation | New features |
| Incident investigation | Feature retirements |
| Recovery updates | Administrative action requirements |

## 11. Microsoft Entra Conditional Access

Inspected Conditional Access policies through:

Security & Identity → Conditional Access

![Conditional Access policies](../Screenshots/02-Beginner-Labs/Module-07/18-Conditional-Access-Policies.png)

The simulator displayed eleven Conditional Access policies.

Examples included:

| Policy | Purpose |
|---|---|
| CA-Require-MFA-for-Admins | Require phishing-resistant MFA for targeted administrators |
| CA-Block-Legacy-Auth | Block legacy authentication |
| CA-Require-Compliant-Device | Require a compliant or hybrid Entra-joined device |
| CA-PAW-Required-for-Tier0 | Restrict privileged administrative access |

### Device Compliance Policy

The simulated CA-Require-Compliant-Device policy targeted employees accessing Office 365.

Its grant requirements were:

- Require an Intune-compliant device.

OR

- Require a hybrid Microsoft Entra-joined device.

This demonstrates how Conditional Access can use device-related information when evaluating access.

Intune evaluates device compliance, while Entra Conditional Access enforces configured access requirements.

No Conditional Access policies were created, modified or disabled.

## 12. IT Service Desk Troubleshooting Reference

| Reported issue | Primary service | Investigation |
|---|---|---|
| Cannot sign in | Entra ID | Account status, MFA and sign-in failures |
| Word displays Unlicensed Product | Microsoft 365 | Licence entitlement and activation |
| Email not received | Exchange Online | Mail flow and message trace |
| Cannot access departmental files | SharePoint | Group and resource permissions |
| Teams feature unavailable | Teams | Assigned policies and membership |
| Device non-compliant | Intune | Enrolment and compliance requirements |
| Suspicious email | Defender | Threat detection and quarantine |
| Confidential information disclosure | Purview | DLP and audit policies |
| Widespread service disruption | Service Health | Active incidents and advisories |

### General Troubleshooting Workflow

1. Identify the symptoms and affected users.
2. Check whether the issue is widespread.
3. Review relevant service health information.
4. Identify the responsible Microsoft 365 service.
5. Investigate account status, licensing, permissions and policies as appropriate.
6. Collect evidence and identify the likely cause.
7. Resolve or escalate within authorised permissions.
8. Verify the outcome and document the investigation.

## 13. Lab Limitations

| Feature | Observed limitation |
|---|---|
| Message trace | Alternate route worked; detailed message reports did not open |
| Teams management | Some team names were displayed as undefined |
| Intune | Dedicated portal unavailable |
| Defender | Dedicated portal unavailable; alternative protection interfaces accessible |
| Purview | Dedicated portal unavailable; audit interface accessible elsewhere |
| Audit search | New search did not return results |

These limitations were documented rather than presenting unavailable features as successfully tested.

## 14. Skills Demonstrated

- Microsoft 365 administrative navigation.
- Mailbox and mail flow investigation.
- Message trace result interpretation.
- SharePoint site administration awareness.
- Resource permission and sharing investigation.
- Teams membership and policy inspection.
- Email authentication awareness.
- Email quarantine investigation.
- Defender threat policy awareness.
- Audit search configuration.
- Message Center monitoring.
- Conditional Access policy interpretation.
- Least privilege and safe administrative practices.
- Identification of simulator limitations and alternative navigation routes.

## 15. Conclusion

This lab developed an understanding of how Microsoft 365 services work together to support enterprise communication, collaboration, identity management, device management and security.

Practical investigations demonstrated the importance of identifying the correct service, reviewing existing configurations and collecting evidence before making administrative changes.

All accessible introductory exercises were completed. Features that could not be tested were documented for future practical study.

**Module 07 — Completed within the available simulator capabilities.**

## 16. Official References

- [Exchange Online mail flow rule conditions and exceptions](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/conditions-and-exceptions)
- [Microsoft Teams guest access](https://learn.microsoft.com/en-us/microsoftteams/set-up-guests)
- [Managing chat in Teams meetings](https://learn.microsoft.com/en-us/microsoftteams/manage-meeting-chat)
- [Microsoft 365 Message center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center)
- [Searching the Microsoft Purview audit log](https://learn.microsoft.com/en-us/purview/audit-search)
- [Microsoft Entra Conditional Access grant controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant)

---

[Previous — Module 06](Module-06-Users-Groups-Roles.md) · [Project home](../README.md) · [Next — Module 08](../03-Intermediate-Labs/Module-08-Microsoft-Entra-ID.md)
