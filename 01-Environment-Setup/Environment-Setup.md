# Microsoft 365 Lab — Environment Setup

**Date:** 1 December 2026  
**Status:** Completed with limitations  
**Total cost:** £0

## 1. Host Environment

- Operating system: Windows 11
- Windows PowerShell: 5.1
- PowerShell: 7.7.0
- Microsoft Graph PowerShell SDK: 2.41.2
- Code editor: Visual Studio Code

## 2. Microsoft 365 Tenant Availability

The following options were investigated:

| Option | Result |
|---|---|
| Personal Microsoft account — Entra portal | Tenant access denied |
| Microsoft 365 Developer Program | Registration successful |
| Microsoft 365 E5 Developer Sandbox | Not eligible |
| University Microsoft 365 account | No longer available |

A licensed Microsoft 365 tenant is currently unavailable. Alternative free learning environments have therefore been adopted.

## 3. CloudLab Simulator

**Website:** https://ankitcloudlab.in/

CloudLab provides browser-based simulations of Microsoft administration portals.

### Validation Results

| Test | Result |
|---|---|
| Microsoft 365 Admin Center access | Passed |
| User creation | Passed |
| Product licence assignment | Passed |
| Administrative role assignment | Passed in individual user profile |
| User persistence after browser refresh | Passed |
| Group management | Blocked |

### CloudLab setup evidence

The dashboard records the starting inventory. The following wizard screens show the steps used to configure the fictional account.

![CloudLab dashboard before user creation](../Screenshots/01-Environment-Setup/01-CloudLab-Dashboard.png)

*Figure 1.* The initial dashboard showed 67 users and 100 of 530 licences assigned.

![CloudLab user creation form with the password redacted](../Screenshots/01-Environment-Setup/02-User-Creation.png)

*Figure 2.* The form shows the fictional James Wilson account during setup. The generated password is redacted.

![Product licence options in the user creation wizard](../Screenshots/01-Environment-Setup/03-License-Assignment.png)

*Figure 3.* **Licence configuration only.** The wizard lists available products. This capture does not establish a completed assignment. [Module 01, Section 7.3](../02-Beginner-Labs/Module-01-Fundamentals.md#73-licence-assignment-verification) later shows Microsoft 365 E3 selected in the simulated profile.

![Administrative role options with User selected](../Screenshots/01-Environment-Setup/04-Admin-Role.png)

*Figure 4.* **Role configuration only.** The wizard shows the default User option. This capture does not establish a completed administrative role assignment. [Module 01, Section 7.4](../02-Beginner-Labs/Module-01-Fundamentals.md#74-administrative-role-verification) later shows Helpdesk Administrator selected in the simulated profile. Permission enforcement was untested.

### Known Limitations

- Some existing usernames display as undefined.
- Administrative roles display inconsistently between interfaces.
- Active teams and groups page remains stuck loading.
- Actual permission enforcement has not been verified.
- Other CloudLab simulators have not yet been validated.

CloudLab is approved for supplementary simulated practice only.

## 4. PowerShell 7 Installation

Installation command:

```powershell
winget install --id Microsoft.PowerShell --source winget --exact
```

Verification:

```powershell
$PSVersionTable
```

Result: PowerShell 7.7.0, Core edition.

![PowerShell version table showing 7.7.0 and Core](../Screenshots/01-Environment-Setup/05-PowerShell-Version.png)

*Figure 5.* The local shell reported PowerShell 7.7.0, Core edition.

## 5. Microsoft Graph PowerShell SDK

Installation:

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser -Repository PSGallery
```

Verification:

```powershell
Get-InstalledModule Microsoft.Graph
```

Result: Version 2.41.2.

![Installed Microsoft.Graph module and version](../Screenshots/01-Environment-Setup/06-Graph-SDK-Version.png)

*Figure 6.* Get-InstalledModule returned Microsoft.Graph version 2.41.2.

Command availability test:

```powershell
Get-Command Connect-MgGraph, Get-MgUser, Get-MgGroup
```

All three commands were successfully identified.

![PowerShell command lookup for the three Graph commands](../Screenshots/01-Environment-Setup/07-Graph-Commands.png)

*Figure 7.* The local lookup found all three commands without connecting to a tenant.

Live tenant authentication and administration have not been tested.

## 6. Microsoft Graph Explorer

**Website:** https://developer.microsoft.com/en-us/graph/graph-explorer

Test configuration:

- Environment: Sample tenant
- HTTP method: GET
- API version: v1.0
- Endpoint: https://graph.microsoft.com/v1.0/me

Result: HTTP 200 OK.

![Graph Explorer sample request with HTTP 200 OK](../Screenshots/01-Environment-Setup/08-Graph-Explorer.png)

*Figure 8.* Graph Explorer returned HTTP 200 OK for the sample account’s GET request to `/v1.0/me`.

The sample environment is separate from CloudLab and does not provide access to its simulated users.

## 7. Security and Documentation Rules

- Use fictional identities in simulated environments.
- Never publish passwords, access tokens or personal information.
- Clearly distinguish simulated exercises from live operations.
- Verify technical concepts against official Microsoft documentation.
- Record failed tests and environment limitations.

## 8. Final Outcome

The free learning environment is ready for Microsoft 365 training using official documentation, simulated administration, local PowerShell exercises and Microsoft Graph sample data.

A live licensed tenant remains unavailable.

### Initial project structure

The project folders were created locally to separate the lab notes, scripts and supporting screenshots.

![PowerShell directory listing from initial setup](../Screenshots/01-Environment-Setup/09-Repository-Structure.png)

*Figure 9.* **Historical setup evidence.** This listing records the local project folders on 1 December 2026. It predates the completed lab documentation and does not establish Git status.

---

[Project home](../README.md) · [Next — Module 01](../02-Beginner-Labs/Module-01-Fundamentals.md)
