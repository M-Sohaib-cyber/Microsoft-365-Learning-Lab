# Microsoft 365 Learning Lab

A technical learning portfolio for IT support and Microsoft 365 administration. The labs follow common support tasks from inspecting a user account to investigating a service disruption.

**Environment setup, all seven Beginner modules and Intermediate Modules 08 and 09 are complete with documented limitations.** No licensed Microsoft 365 tenant was available. No production tenant administration was performed.

**Started** 1 December 2026 · **Training budget** £0

## Completed work

Follow the links in order or open a lab to review its procedure, observations and limitations. Completion means the exercise was documented, including any steps that were blocked or remained unverified.

| Stage | Lab | Practical work and limitations |
|---|---|---|
| Day 0 | [Environment setup](./01-Environment-Setup/Environment-Setup.md) | Installed PowerShell and the Graph SDK locally. Checked command availability and ran a sample Graph request. Live tenant authentication was unavailable. |
| Beginner 01 | [Microsoft 365 fundamentals and architecture](./02-Beginner-Labs/Module-01-Fundamentals.md) | Inspected a simulated user, licence inventory, roles and service health. Permission enforcement was untested. |
| Beginner 02 | [Cloud computing](./02-Beginner-Labs/Module-02-Cloud-Computing.md) | Compared cloud service models and designed a hybrid identity architecture. No deployment was performed. |
| Beginner 03 | [Subscriptions and licensing](./02-Beginner-Labs/Module-03-Licensing.md) | Assigned, upgraded and removed a fictional user’s licence in CloudLab. Seat counts returned to baseline. |
| Beginner 04 | [Tenants, domains and DNS](./02-Beginner-Labs/Module-04-Tenants-Domains-DNS.md) | Queried public DNS and compared resolver responses. The microsoft.com root TXT query remained unresolved. Domain changes were conceptual. |
| Beginner 05 | [Microsoft 365 Admin Center](./02-Beginner-Labs/Module-05-Admin-Center.md) | Practised password reset and sign-in controls in CloudLab. Reviewed incidents and usage reports. Session revocation was unavailable. |
| Beginner 06 | [Users, groups and administrative roles](./02-Beginner-Labs/Module-06-Users-Groups-Roles.md) | Assigned and removed a simulated Helpdesk Administrator role. Inspected sample Graph groups. Membership changes were unavailable. |
| Beginner 07 | [Microsoft 365 services](./02-Beginner-Labs/Module-07-Microsoft-365-Services.md) | Inspected simulated mail flow, sharing, Teams policies and Conditional Access. A new audit search could not be verified. |
| Intermediate 08 | [Microsoft Entra ID](./03-Intermediate-Labs/Module-08-Microsoft-Entra-ID.md) | Completed with documented limitations. Managed simulated identities and checked a Windows VM’s domain join. The sign-in cause remained unknown. User deletion was reported without a final list view. |
| Intermediate 09 | [Authentication, MFA and SSPR](./03-Intermediate-Labs/Module-09-Authentication-MFA-SSPR.md) | Compared simulated authentication policies, investigated failures and restored baseline counts. Live MFA enforcement, SSPR and writeback were untested. |

## Practical skills and tools

- **Identity and access** — Compared user roles and group types, checked licence availability and practised least privilege using fictional accounts.
- **Troubleshooting** — Used `Resolve-DnsName` on Windows 11 to inspect mail routing and DNS records. Compared failed and successful queries without changing DNS settings.
- **Service desk investigation** — Interpreted simulated incident timelines, usage reports and message trace results. Identified when an issue needed escalation or further evidence.
- **PowerShell and Microsoft Graph** — Verified PowerShell 7.7.0 and Microsoft Graph PowerShell SDK 2.41.2 locally. Used Graph Explorer separately for read-only sample requests.

## Lab environment and evidence

The [screenshots](./Screenshots/) include fictional CloudLab accounts, Microsoft Graph sample data, local command output and public DNS records. The existing Enterprise IT Lab provided context for the conceptual hybrid design.

Ankit’s CloudLab is a third-party simulator. Its portal names, policy controls and datasets can differ between screens and from Microsoft 365. A saved simulator setting does not establish live enforcement, provisioning or billing.

Graph Explorer used Microsoft’s sample tenant, separate from CloudLab. Sample group identifiers and email addresses describe demonstration data. Public DNS responses reflect the time of each query.

## Planned work

The next planned lab is **Module 10 — Exchange Online administration**. The section links below outline the remaining work.

- [Intermediate labs](./03-Intermediate-Labs/README.md) — Explore service administration across Exchange Online, SharePoint and Teams through focused configuration and verification exercises.
- [Advanced labs](./04-Advanced-Labs/README.md) — Investigate identity security, access policies and compliance controls. Module 21 is planned to cover email authentication configuration.
- [PowerShell scripts](./05-PowerShell-Scripts/README.md) — Develop documented PowerShell and Microsoft Graph examples with prerequisites, required permissions and expected output.
- [Troubleshooting](./06-Troubleshooting/README.md) — Organise service desk cases by symptom, diagnostic steps, evidence and escalation criteria.
- [Final project](./07-Final-Project/README.md) — Combine identity, licensing, collaboration and security tasks in one scenario with a change plan and verification record.

## Learning Resources

- [Microsoft Learn](https://learn.microsoft.com/)
- [Microsoft 365 Documentation](https://learn.microsoft.com/en-us/microsoft-365/)
- [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)
- [Ankit's CloudLab](https://ankitcloudlab.in/)

## Ownership and Attribution

This repository documents an independent personal learning project.

Ankit's CloudLab, Microsoft Graph Explorer and Microsoft 365
are third-party learning platforms, services or products.

Their names, interfaces and associated materials belong
to their respective rights holders.

This project is not affiliated with or endorsed by Microsoft
or Ankit's CloudLab.

No open-source licence has been applied to this repository.
