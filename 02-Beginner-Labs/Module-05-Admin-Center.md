# Module 05 — Microsoft 365 Admin Center

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B05 |
| Date | 29 December 2026 |
| Level | Beginner |
| Environment | Ankit's CloudLab |
| Lab type | Simulated administration |
| Cost | £0 |
| Status | Completed with documented limitations |

## 2. Objectives

Develop practical Microsoft 365 administration skills
relevant to IT Service Desk and IT Support roles.

This lab covers:

- Password reset.
- Blocking and restoring user sign-in.
- Session revocation options.
- Service health monitoring.
- Incident investigation.
- Usage reporting.
- Organisation settings.
- Security and privacy configuration.

## 3. Tools and Resources

- [CloudLab Simulator](https://ankitcloudlab.in/)
- Web browser
- Visual Studio Code
- Local Git repository
- Microsoft Learn documentation

All administrative operations were performed in a
simulated environment using fictional user information.

## 4. Inspecting the Test Account

The existing Sarah Mitchell account created during
Module 03 was reused for this exercise.

### Account Details

| Property | Value |
|---|---|
| Display name | Sarah Mitchell |
| Job title | HR Assistant |
| Department | HR |
| Usage location | United Kingdom |
| Licence | Unlicensed |
| Initial sign-in status | Allowed |

### Navigation

1. Open the Microsoft 365 Admin Center simulator.
2. Navigate to Users → Active users.
3. Search for Sarah Mitchell.
4. Open the Account tab.
5. Scroll down to the account management settings.

![Account Baseline](../Screenshots/02-Beginner-Labs/Module-05/01-Account-Baseline.png)

### Result

The fictional account was successfully located.
Password reset and account status controls were available.

## 5. Resetting a User Password

Password resets allow authorised administrators to
replace a user's existing password.

### Procedure

1. Open Sarah Mitchell's account.
2. Select Reset password.
3. Enable Auto-generate password.
4. Enable the requirement to change the password
   at first sign-in.
5. Leave the email password option disabled.
6. Select Reset password to confirm.

![Password Reset Settings](../Screenshots/02-Beginner-Labs/Module-05/02-Password-Reset-Settings.png)

### Result

The screenshot shows the reset settings before submission. The simulator subsequently reported a successful password reset, but the confirmation was not captured.

Temporary credentials were redacted from screenshot
evidence and were not included in documentation.

Actual password authentication was not tested.

### Security Considerations

- Verify the user's identity before resetting credentials.
- Never request their existing password.
- Communicate temporary credentials securely.
- Require a password change at first sign-in.
- Never store passwords in service desk tickets.

The simulator includes a legacy option to email passwords,
which is no longer available in the real Admin Center.

## 6. Blocking User Sign-In

Blocking sign-in prevents new authentication attempts
when enforced by the identity service.

Typical use cases include compromised accounts,
temporary access restrictions and employee offboarding.

### Procedure

1. Open Sarah Mitchell's Account tab.
2. Locate Account enabled (sign-in allowed).
3. Untick the checkbox.
4. Save the changes.
5. Close and reopen the account.
6. Verify that the setting remains disabled.

![Sign-In Blocked](../Screenshots/02-Beginner-Labs/Module-05/03-Sign-In-Blocked.png)

### Result

The account's disabled state was successfully saved
and persisted when reopened.

### Troubleshooting Observation

Initially, closing the account without saving caused
the original setting to return.

The issue was resolved by selecting Save before
closing the account panel.

Actual sign-in denial was not tested.

## 7. Restoring User Sign-In

After testing the sign-in restriction, the original
account state was restored.

### Procedure

1. Open Sarah Mitchell's Account tab.
2. Tick Account enabled (sign-in allowed).
3. Save the changes.
4. Reopen the account.
5. Verify the restored status.

![Sign-In Restored](../Screenshots/02-Beginner-Labs/Module-05/04-Sign-In-Restored.png)

### Result

The simulator confirmed Sign-in allowed.
Sarah Mitchell remained unlicensed.

## 8. Session Revocation

The following options were investigated:

- Sign out of all sessions.
- Revoke sessions.
- Revoke sign-in sessions.

The Account tab and More actions menu were inspected.

No session revocation control was found.

### Result

Session revocation could not be tested in the simulator.

### Technical Distinction

| Action | Purpose |
|---|---|
| Reset password | Replace the password |
| Block sign-in | Prevent new authentication |
| Revoke sessions | Invalidate the user's refresh tokens and browser session cookies |

Existing access tokens may remain valid temporarily. See [Microsoft Graph session revocation](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0).
Revoking sessions does not guarantee an immediate
sign-out from every application.

## 9. Service Health Monitoring

Service Health provides information about service
availability, incidents and advisories.

### Navigation

1. Open Health from the navigation menu.
2. Inspect the Service health overview.
3. Review individual service statuses.

![Service Health Overview](../Screenshots/02-Beginner-Labs/Module-05/05-Service-Health-Overview.png)

### Observed Service Status

| Service | Status |
|---|---|
| Exchange Online | Healthy |
| SharePoint Online | Healthy |
| OneDrive for Business | Service degradation |
| Microsoft Teams | Healthy |
| Microsoft Entra ID | Healthy |
| Microsoft Intune | Healthy |
| Microsoft Purview | Advisory |

The simulator displayed:

- 10 healthy services.
- 2 active issues.
- 4 advisories.

These figures represent fictional simulator data.

## 10. Investigating Active Incidents

### Procedure

1. Open the All issues tab.
2. Review the affected services.
3. Identify incident IDs, severity and current status.

![Active Service Issues](../Screenshots/02-Beginner-Labs/Module-05/06-Service-Health-Active-Issues.png)

### Observed Issues

| Incident ID | Service | Severity | Status |
|---|---|---|---|
| OD980412 | OneDrive for Business | Sev2 | Investigating |
| PV912881 | Microsoft Purview | Sev3 Advisory | Mitigating |

Investigating indicates that engineers are assessing
the issue and identifying its scope or cause.

Mitigating indicates that actions are being taken
to reduce or resolve the impact.

## 11. Detailed OneDrive Incident Investigation

The OneDrive incident OD980412 was opened to inspect
its detailed information and update timeline.

![OneDrive Incident Details](../Screenshots/02-Beginner-Labs/Module-05/07-OneDrive-Incident-Details.png)

### Incident Findings

| Property | Details |
|---|---|
| Incident ID | OD980412 |
| Service | OneDrive for Business |
| Severity | Sev2 |
| Affected platform | Windows 11 |
| Issue | OneDrive synchronisation problems |
| Reported cause | Interaction between May Windows update and OneDrive v25.080 |
| Suggested workaround | Pause sync or approved rollback to v25.070 |

### Example Service Desk Response

1. Establish how many users are affected.
2. Check the affected devices and OneDrive versions.
3. Compare the symptoms with the reported incident.
4. Communicate the known issue to affected users.
5. Apply an approved workaround where appropriate.
6. Monitor incident updates.
7. Confirm synchronisation works before closure.

### Result

The incident details and timeline were successfully
inspected.

The summary status and timeline were not fully
consistent. Incident resolution was not verified.

No actual Windows updates or OneDrive installations
were modified.

## 12. Message Center

Message Center is used to review upcoming Microsoft 365
changes, feature retirements and required actions.

It was not visible in the inspected simulator navigation.

### Key Distinction

| Tool | Purpose |
|---|---|
| Service Health | Service disruptions and incidents |
| Message Center | Upcoming service changes |
| Message Trace | Individual email delivery tracking |

### Result

Message Center was covered conceptually in this exercise because it could not be located at the time.

In [Module 07, Section 10](./Module-07-Microsoft-365-Services.md#10-microsoft-365-message-center), the simulated announcements were subsequently inspected through **Security & Identity → Message Center**. The [Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center) uses **Health → Message center**.

## 13. Microsoft 365 Usage Reports

Usage reports help administrators understand service
adoption, activity and resource utilisation.

### Navigation

1. Open Reports.
2. Inspect the available report categories.

![Reports Overview](../Screenshots/02-Beginner-Labs/Module-05/08-Reports-Overview.png)

Available categories included:

- Microsoft 365 usage.
- Email activity.
- OneDrive usage.
- SharePoint activity.
- Teams user activity.

## 14. Inspecting the Usage Dashboard

The Microsoft 365 usage category was opened to
inspect detailed usage statistics.

The initial reporting period was Last 30 days.

![30-Day Usage Dashboard](../Screenshots/02-Beginner-Labs/Module-05/09-Usage-Reports-Dashboard.png)

### Available Reporting Periods

- Last 7 days.
- Last 30 days.
- Last 90 days.
- Last 180 days.

The reporting period was changed to Last 90 days.

![90-Day Usage Dashboard](../Screenshots/02-Beginner-Labs/Module-05/10-Usage-Reports-90-Days.png)

### Observed Results

| Metric | Last 30 Days | Last 90 Days |
|---|---:|---:|
| Daily active apps users | 13 | 12 |
| Emails sent | 4,794 | 12,964 |
| Teams chat messages | 6,846 | 18,507 |
| OneDrive files uploaded | 1,549 | 4,771 |
| Mailboxes tracked | 67 | 67 |

### Result

The reporting filter successfully recalculated
the displayed statistics.

Cumulative activity and daily activity rates
must be interpreted differently.

Low usage alone does not prove that an employee
no longer requires a licence.

## 15. Additional Reporting and Diagnostic Tools

Further report categories were discovered by
scrolling down the reporting dashboard.

![Reporting Diagnostic Tools](../Screenshots/02-Beginner-Labs/Module-05/11-Reports-Diagnostic-Tools.png)

| Tool | Purpose |
|---|---|
| Browser usage | Browser adoption statistics |
| Defender for Cloud Apps | Cloud application security information |
| Information Protection | Data protection policy activity |
| Adoption Score | Technology adoption insights |
| Network connectivity | Connectivity and performance diagnostics |
| Defender / Audit | Security and sign-in information |
| Message trace | Email delivery investigation |
| Reports settings | Reporting privacy and configuration |

These tools were identified but their individual
diagnostic functionality was not tested.

## 16. Organisation Settings

Organisation settings contain tenant-wide service
preferences and administrative configurations.

### Navigation

1. Open Org settings.
2. Inspect the available categories.

![Organisation Settings](../Screenshots/02-Beginner-Labs/Module-05/12-Organisation-Settings.png)

### Available Categories

| Category | Purpose |
|---|---|
| Services | Service-wide preferences |
| Security and privacy | Security-related settings |
| Organisation profile | Company information |
| Copilot | AI-related settings |
| Microsoft 365 apps | Application preferences |

No tenant-wide configurations were modified.

## 17. Security and Privacy Settings

The Security and privacy tab was inspected to
identify available security-related preferences.

![Security and Privacy Settings](../Screenshots/02-Beginner-Labs/Module-05/13-Security-Privacy-Settings.png)

### Observed Configuration

| Setting | Status | Purpose |
|---|---|---|
| Self-service password reset | On | Allows eligible users to reset passwords |
| Password expiration | Off | Disables routine password expiration |
| Modern authentication | On | Supports token-based authentication |
| Customer Lockbox | On | Customer approval for certain support access requests |

These are simulated configuration values.
Actual policy enforcement was not verified.

### Result

Security and privacy settings were successfully
inspected without making changes.

## 18. Practical Results

| Exercise | Result |
|---|---|
| Test account inspection | Successful |
| Simulated password reset | Simulator reported success. Only the settings were captured. |
| Block sign-in | Successful |
| Restore sign-in | Successful |
| Session revocation | Unavailable |
| Service Health inspection | Successful |
| Incident investigation | Successful |
| Message Center | Not located in Module 05. Inspected later in Module 07. |
| Usage reporting | Successful |
| Report period filtering | Successful |
| Organisation settings | Successful |
| Security and privacy inspection | Successful |

## 19. Lab Limitations

- No live Microsoft 365 tenant was used.
- Actual password authentication was not verified.
- Actual sign-in enforcement was not tested.
- Session revocation could not be located.
- Message Center could not be located during Module 05. See Section 12 for the later discovery.
- Service incidents and usage figures were simulated.
- Actual licensing and security policy enforcement
  were not verified.

## 20. Conclusion

This lab demonstrated routine Microsoft 365
administration procedures and practical service desk
investigation techniques.

The fictional test account was successfully used for
password reset, sign-in restriction and restoration.

Service health, incident details, usage reports and
organisation-wide settings were inspected.

All exercises were completed within the available
simulator capabilities.

No production systems were modified, no subscriptions
were purchased and no credentials were included in
the documentation.

## 21. Official References

- [Microsoft 365 Admin Center Overview](https://learn.microsoft.com/en-us/microsoft-365/admin/admin-overview/admin-center-overview)
- [Microsoft 365 Password Resets](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/reset-passwords)
- [Prevent User Sign-In](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/remove-former-employee-step-1)
- [Microsoft 365 Service Health](https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health)
- [Microsoft 365 Usage Reports](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports)
- [Microsoft 365 Message Center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center)

---

[Previous — Module 04](Module-04-Tenants-Domains-DNS.md) · [Project home](../README.md) · [Next — Module 06](Module-06-Users-Groups-Roles.md)
