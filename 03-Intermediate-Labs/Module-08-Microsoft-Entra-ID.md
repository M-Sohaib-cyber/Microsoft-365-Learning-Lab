# Module 08 — Microsoft Entra ID

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-I08 |
| Date | 30 December 2026 |
| Level | Intermediate |
| Environment | Ankit’s CloudLab and the existing Enterprise IT Lab |
| Lab type | Simulated directory administration and read-only Windows diagnostics |
| Additional cost | £0 |
| Status | Completed with documented limitations |

### Objectives

- Create a test identity, verify a saved attribute and reverse a security group membership change.
- Compare device identities with the join state reported by a Windows client.
- Distinguish application registration from tenant access and choose the right log for an incident.
- Remove the test objects and identify what the saved evidence establishes.

## 2. Environment and Prerequisites

Use a browser with access to Ankit’s CloudLab and its simulated Azure Portal. Start with the test names unused and keep the same simulator session through cleanup. All portal paths and numbered actions below refer to CloudLab. Check the action label and target before confirming, as the numbers depend on the selected object.

Exercise 8 alone used a real Windows installation in VirtualBox. Repeating it requires the existing domain-joined **Corp-CL01** guest and a standard **CORP** domain account. The VM was separate from CloudLab. No licensed or production tenant was administered.

## 3. Essential Concepts

A Microsoft Entra tenant is a directory boundary for identities and applications. A user principal name (UPN) identifies a sign-in account. Check it alongside the display name to distinguish people with similar names. An enabled account can still lack a licence, an application assignment or a required authentication method.

A security group collects identities for access assignments. **Assigned** membership means members are explicitly selected. A dynamic group evaluates a rule. Membership affects access only where a resource or policy uses the group.

Multi-factor authentication (MFA) registration indicates readiness to use an additional factor. A registration count cannot establish which sign-ins required MFA. Conditional Access evaluates signals such as network location and device compliance against policy requirements.

## 4. Practical Exercises

### Exercise 1 — Establish the directory baseline

1. Open **Ankit’s CloudLab → Azure Portal → Microsoft Entra ID → Overview**.
2. Check the tenant heading and domain before making any changes. They read **CloudLab Inc.** and **cloudlab.in**.
3. Read each overview tile and compare the enabled count with the total. All **72** users were enabled. **65** were registered for MFA, displayed as **90%**.
4. Record the remaining simulator values for context. The dashboard showed **27 groups**, **3 applications**, **3 Conditional Access policies** and **78% Secure Score**. No policy evaluation was run.

![CloudLab overview with the tenant name, domain and six baseline tiles.](../Screenshots/03-Intermediate-Labs/Module-08/01-Entra-ID-Overview.png)

*Figure 1 — CloudLab overview with the tenant name, domain and six baseline tiles.*

### Exercise 2 — Create and verify a test user

1. Open **Microsoft Entra ID → Users** and select **+ Add user** to create a disposable identity for the attribute test.
2. Enter **Oliver Bennett** as the display name and **oliver.bennett@cloudlab.in** as the UPN. Check the domain against exercise 1 and confirm creation.
3. Locate Oliver in **Active users** and match the full UPN. Read across the row to verify **Enabled**, **0** licences, MFA **No** and last sign-in **Never**. No sign-in test was performed.

![Active users view showing the Add user control and verification columns.](../Screenshots/03-Intermediate-Labs/Module-08/02-Entra-ID-Users.png)

*Figure 2 — Active users view showing the Add user control and verification columns.*

![Oliver Bennett’s row with the new UPN and initial account state.](../Screenshots/03-Intermediate-Labs/Module-08/03-Entra-ID-User-Created.png)

*Figure 3 — Oliver Bennett’s row with the new UPN and initial account state.*

### Exercise 3 — Check that a job title persists

1. Under **Microsoft Entra ID → Users**, select **Oliver Bennett** and enter action **4 (Edit job title)**.
2. Enter **IT Support Analyst** and select **OK**.
3. Reopen Oliver’s entry and enter **4** again. Before typing anything, compare the existing text with the saved value. It still read **IT Support Analyst**.
4. Select **Cancel** to leave the value unchanged. The interface exposed neither the full profile nor the Object ID or identity source.

![Job title prompt displaying IT Support Analyst during the read-back check.](../Screenshots/03-Intermediate-Labs/Module-08/04-Entra-ID-Job-Title-Updated.png)

*Figure 4 — Job title prompt displaying IT Support Analyst during the read-back check.*

### Exercise 4 — Create a security group

1. Go to **Microsoft Entra ID → Groups → + New group** to isolate the membership test from existing groups.
2. Enter **SG-Lab-IT-Support**, choose **Security** and confirm. CloudLab requested only the name and group type.
3. Check the creation message, then locate the group in the list. Verify **Security** under Type, **Assigned** under Membership type and **0** under Owners. The later membership screenshots also show these fields.

![Groups view showing New group and the membership and owner columns.](../Screenshots/03-Intermediate-Labs/Module-08/05-Entra-ID-Groups-Overview.png)

*Figure 5 — Groups view showing New group and the membership and owner columns.*

![Creation notification naming SG-Lab-IT-Support.](../Screenshots/03-Intermediate-Labs/Module-08/06-Entra-ID-Security-Group-Created.png)

*Figure 6 — Creation notification naming SG-Lab-IT-Support.*

### Exercise 5 — Add one verified member

1. Select **Microsoft Entra ID → Groups → SG-Lab-IT-Support** and enter **1 (Add member)** to test explicit membership.
2. Inspect the numbered list. It ended at **23** and omitted Oliver Bennett. No unseen number was guessed.
3. For this simulator test, verify that **23** names **Isha Khanna**, enter **23** and confirm. If the list differs on a repeat run, stop and recheck the identity before proceeding.
4. Return to **Groups** and read the test row. **Members** increased to **1**. The row shows the count only. No resource permissions were assigned and actual access was untested.

![SG-Lab-IT-Support with one member and zero owners.](../Screenshots/03-Intermediate-Labs/Module-08/07-Entra-ID-Group-Member-Added.png)

*Figure 7 — SG-Lab-IT-Support with one member and zero owners.*

### Exercise 6 — Reverse the membership change

1. Reopen **Microsoft Entra ID → Groups → SG-Lab-IT-Support** and enter **2 (Remove member)**.
2. Select **Isha Khanna** from the current members by name. Confirm removal.
3. Locate the same group again. Compare **Members** with exercise 5 to verify the count fell from **1** to **0** while the group remained present.

![The test group still exists with zero members and zero owners.](../Screenshots/03-Intermediate-Labs/Module-08/08-Entra-ID-Group-Member-Removed.png)

*Figure 8 — The test group still exists with zero members and zero owners.*

### Exercise 7 — Compare device identities

1. Open **Microsoft Entra ID → Devices** to check whether the join type predicts management or compliance.
2. Match each device name to its **Join type**, **MDM** and **Compliant** columns.

| Device | Join type | Mobile device management (MDM) | Compliance |
|---|---|---|---|
| LAPTOP-ANKIT | Microsoft Entra joined | Intune | Compliant |
| DESKTOP-JANE | Microsoft Entra registered | None | Non-compliant |
| IPHONE-MARIA | Microsoft Entra registered | Intune | Compliant |

3. Compare the two registered devices. Only the iPhone showed Intune management and compliance. No hybrid joined device appeared in the displayed list.

**Identity** describes the device’s relationship with the directory. Registration can associate a work account with a device that retains its existing sign-in. Joining allows organisational sign-in to Windows. **Management** identifies the service that configures the device. **Compliance** records whether assessed requirements are met. A managed device can still fail a requirement.

![Three simulated devices with independent join, management and compliance fields.](../Screenshots/03-Intermediate-Labs/Module-08/09-Entra-ID-Device-Overview.png)

*Figure 9 — Three simulated devices with independent join, management and compliance fields.*

### Exercise 8 — Diagnose the real Windows guest

1. In the existing Enterprise IT Lab, open **VirtualBox → Corp-CL01 → Start**. Sign in to the guest as ordinary domain user **Jhon Smith** (`jsmith`).
2. In the guest, open **Start → Command Prompt** without elevation so that the user fields describe the signed-in account.
3. Run the read-only command below.

```cmd
dsregcmd /status
```

4. Inspect **Device State** for the machine relationship, then **User State** for registration in this user context. The relevant output was as follows.

```text
Device State
    AzureAdJoined : NO
 EnterpriseJoined : NO
     DomainJoined : YES
       DomainName : CORP
      Device Name : Corp-CL01.corp.internal

User State
  WorkplaceJoined : NO
```

5. Compare both machine flags with the common join patterns below. These examples assume `EnterpriseJoined = NO`.

| Machine relationship | AzureAdJoined | DomainJoined |
|---|---|---|
| Traditional Active Directory (AD) domain join only | NO | YES |
| Microsoft Entra join only | YES | NO |
| Microsoft Entra hybrid join | YES | YES |

**Result.** Corp-CL01 matched the first row. It belonged to the CORP domain and had no Microsoft Entra join. Hybrid join requires both flags to be YES. `WorkplaceJoined = NO` indicated no Entra registration in the current user context. This field alone cannot classify the machine. No guest or host configuration changed.

![VirtualBox guest showing the jsmith prompt and both sections of dsregcmd output.](../Screenshots/03-Intermediate-Labs/Module-08/10-On-Premises-Device-Join-Verification.png)

*Figure 10 — VirtualBox guest showing the jsmith prompt and both sections of dsregcmd output.*

### Exercise 9 — Inspect enterprise applications

1. Return to **CloudLab → Azure Portal → Microsoft Entra ID → Enterprise applications** to check which application instances were enabled in this directory.
2. Match each name with its publisher and read **Enabled**. **Salesforce** (Salesforce) and **GitHub Enterprise** (GitHub) both showed **Enabled**.
3. Treat this as a check of the tenant’s service principals. A service principal represents an application in a particular tenant and holds local access settings. For an individual user, check any required assignment, applicable Conditional Access policies and application-side entitlements before concluding they can use it. No application sign-in was tested.

![Salesforce and GitHub Enterprise showing Enabled in CloudLab.](../Screenshots/03-Intermediate-Labs/Module-08/11-Entra-ID-Enterprise-Applications.png)

*Figure 11 — Salesforce and GitHub Enterprise showing Enabled in CloudLab.*

### Exercise 10 — Identify an application registration

1. Open **Microsoft Entra ID → App registrations** to compare the application definition with the tenant instances in exercise 9.
2. Locate **CloudLab Internal Dashboard** and read across to **Application (client) ID**. Verify the simulator value `11111111-2222-3333-4444-555555555555` on the same row.
3. Distinguish this identifier from a credential. The application object defines the app in its home tenant. The same application can have a separate service principal in each tenant where it is used. The views did not establish a link between this dashboard and either application in exercise 9.

No credentials, API consent grants or application permissions were created or modified.

![Dashboard registration and its simulated application identifier.](../Screenshots/03-Intermediate-Labs/Module-08/12-Entra-ID-App-Registrations.png)

*Figure 12 — Dashboard registration and its simulated application identifier.*

### Exercise 11 — Investigate a failed Salesforce sign-in

1. Open **Microsoft Entra ID → Monitor → Sign-in logs** to locate a failed authentication attempt.
2. Find **Rohit Verma** and match **Salesforce** with **30 December 2026, 10:46:24**. The view did not specify a time zone.
3. Read **Status** and **Conditional Access** on that row. They showed **Failure** and **Untrusted IP** respectively.
4. Attempt to open the event to check the failure reason and policy outcome. CloudLab provided no detailed view. **Untrusted IP** was a clue only. The cause and resolution remain unverified.

![Failed Salesforce sign-in with Untrusted IP in the Conditional Access column.](../Screenshots/03-Intermediate-Labs/Module-08/13-Entra-ID-Sign-In-Logs.png)

*Figure 13 — Failed Salesforce sign-in with Untrusted IP in the Conditional Access column.*

### Exercise 12 — Investigate directory changes

1. Open **Microsoft Entra ID → Monitor → Audit logs** to identify administrative operations. Sign-in logs describe authentication attempts, whereas audit logs record changes to directory objects.
2. Compare **Date**, **Operation**, **Initiated by** and **Status**. Locate **Update user**, **Enable account**, **Add role assignment**, **Delete user**, **Add member to group** and **Reset password**.
3. Check whether the rows identify the affected objects. For example, **Add member to group** at **06:04:46** on **30 December 2026** showed **Sunita Joshi** and **Success**. The visible fields did not identify the member and group. None of the displayed events could reliably be attributed to this lab.

![Audit entries showing operations, initiators and outcomes without target details.](../Screenshots/03-Intermediate-Labs/Module-08/14-Entra-ID-Audit-Logs.png)

*Figure 14 — Audit entries showing operations, initiators and outcomes without target details.*

## 5. Troubleshooting Scenarios

These are proposed Service Desk procedures. The simulator did not support completing either investigation.

### Salesforce access fails

1. Collect the exact error and code, affected UPN, application, timestamp with time zone and any correlation ID. Ask whether other applications or users are affected.
2. Establish the device used, its join and compliance state, network location and whether an approved VPN was connected. Compare the expected network exit address with the sign-in record.
3. Match the event by user, time and application. Inspect the detailed failure reason, authentication steps and each Conditional Access policy result. Check whether a location condition actually blocked access.
4. Avoid a password reset unless the evidence indicates a credential issue. Escalate policy questions with the event details to the authorised security team. Any policy change requires approval. Verify a subsequent sign-in and user access before closing the case.

### An employee unexpectedly loses group membership

1. Confirm the employee’s UPN, exact security group, affected resource and last known access. Check current membership and whether it is assigned, dynamic or managed by a synchronised source.
2. Search the audit logs around the loss for **Remove member from group**. Confirm the actor (person or service), affected user, target group, operation, result and timestamp against the change request.
3. Check authorisation with the group owner. Escalate unexplained removals or missing evidence before restoring access. For dynamic or synchronised membership, investigate the rule or source record.
4. Only after approval, restore membership through the appropriate source. Recheck the membership, audit trail and employee’s resource access. Record the outcome in the ticket.

## 6. Lab Cleanup — Exercise 13

Remove only the two simulated objects created in this session.

1. Open **Microsoft Entra ID → Groups**, select **SG-Lab-IT-Support** and check that the member count is zero.
2. Enter **4 (Delete)** and confirm the group name. Return to the list and compare its end with exercise 6. The test row previously below **Confluence-SAML-Readers** was gone.

![End of the groups list after deletion, with Confluence-SAML-Readers now last.](../Screenshots/03-Intermediate-Labs/Module-08/15-Entra-ID-Test-Group-Deleted.png)

*Figure 15 — End of the groups list after deletion, with Confluence-SAML-Readers now last.*

3. Open **Microsoft Entra ID → Users**, match **Oliver Bennett** to **oliver.bennett@cloudlab.in** and select the account.
4. Enter **5 (Delete)**, check the prompt names Oliver Bennett and select **OK**. Return to **Active users** and check that the UPN no longer appears.
5. User deletion was reported complete. The saved image shows the confirmation prompt with Oliver still listed behind it. A post-deletion list was not captured, so absence cannot be independently verified.

![Delete user Oliver Bennett? prompt awaiting OK or Cancel.](../Screenshots/03-Intermediate-Labs/Module-08/16-Entra-ID-Test-User-Deleted.png)

*Figure 16 — Delete user Oliver Bennett? prompt awaiting OK or Cancel.*

## 7. Simulator Limitations

- CloudLab supplied the tenant statistics, numbered menus and sample records. The profile and member picker were incomplete.
- Membership counts establish the change in group size only. No live permissions, application access or policy enforcement were verified.
- The logs lacked the details needed for root cause analysis or attribution. The Windows guest check established only the local join and current user state.

## 8. Skills Demonstrated

- Verified user attributes by reopening the record and checked reversible membership changes against a baseline.
- Interpreted Windows join flags independently of management and compliance.
- Distinguished application definitions from tenant instances and selected the appropriate log for each support question.

## 9. Official Microsoft Learn References

- [Interpret dsregcmd device and user state](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
- [Application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals?tabs=browser)
- [Microsoft Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
- [Microsoft Entra audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)

---

[Previous — Module 07](../02-Beginner-Labs/Module-07-Microsoft-365-Services.md) · [Intermediate labs](README.md) · [Project home](../README.md)

[Next — Module 09 — Authentication, MFA and SSPR](Module-09-Authentication-MFA-SSPR.md)
