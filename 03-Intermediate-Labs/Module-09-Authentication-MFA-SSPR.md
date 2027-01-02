# Module 09 — Authentication, MFA and SSPR

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-I09 |
| Date | 2 January 2027 |
| Level | Intermediate |
| Environment | Ankit’s CloudLab — Azure Portal and Microsoft 365 Admin Center |
| Lab type | Simulated identity administration and incident investigation |
| Additional cost | £0 |
| Status | Completed with documented limitations |

### Objectives

- Measure multi-factor authentication (MFA) registration and verify how a test account affects the dashboard.
- Compare authentication method targeting with self-service password reset (SSPR) requirements.
- Investigate a failed sign-in and a failed password reset without assuming a common cause.
- Practise an administrator-assisted reset, remove the test identity and verify the original counts.

## 2. Environment and Prerequisites

Use a browser with access to both CloudLab simulators. Open the Azure Portal first and keep the session available through cleanup. Check that **daniel.morgan@cloudlab.in** is unused before creating the fictional account. If it already exists, stop before changing it and choose a unique lab identity for the entire procedure.

All menu paths and numbered actions describe CloudLab. Check each action label before confirming. The two portals show different datasets. Use the Azure view for all before-and-after comparisons. No licensed tenant, production account or personal phone was required.

## 3. Essential Concepts

| Question | Evidence to look for |
|---|---|
| Is a method available? | The method policy enables it for a user, group or device in the relevant scenario. |
| Has the user registered it? | The user has set up the method. A dashboard total alone cannot identify the method registered by an individual. |
| Was MFA required and satisfied? | Review the sign-in requirement, applicable policies and authentication steps. A previous MFA claim can satisfy a requirement without a fresh prompt. |
| Who performed a reset? | In SSPR the user proves their identity through approved methods. In an assisted reset an authorised administrator acts after verifying the requester. |

MFA combines distinct factors, such as a password and possession of a registered device. SSPR counts the verification methods required for recovery. A two-method reset rule does not describe the sign-in policy.

## 4. Practical Exercises

### Exercise 1 — Establish the MFA baseline

1. Open **CloudLab → Azure Portal → Microsoft Entra ID → Overview**. Confirm **CloudLab Inc.** and **cloudlab.in**.
2. Read **Users** and its enabled count. Both showed **72**. Read **MFA registered** alongside its displayed coverage of **90%**.
3. Subtract **65 registered** from **72 total** to identify **7 users without registration**. The tile gives no evidence of MFA enforcement at sign-in.
4. Record the other tiles for comparison after cleanup. They showed **27 groups**, **3 applications**, **3 Conditional Access policies** and **78% Secure Score**.

![Azure overview showing 65 MFA registrations among 72 enabled users.](../Screenshots/03-Intermediate-Labs/Module-09/01-Entra-ID-MFA-Baseline.png)

*Figure 1 — Azure overview showing 65 MFA registrations among 72 enabled users.*

### Exercise 2 — Inspect authentication methods

1. Select **Microsoft Entra ID → Authentication methods**.
2. Read **Enabled** and **Target** together for each row. Group the methods by the scope displayed below.
3. Select **Microsoft Authenticator** to inspect its settings. The simulator did not open a detailed configuration page. Leave the policy unchanged.

| State | Target | Methods |
|---|---|---|
| Enabled | All users | Microsoft Authenticator, SMS, voice call, software OATH token |
| Enabled | All users | Temporary Access Pass, FIDO2 security key, Windows Hello for Business, email OTP |
| Disabled | No target shown | Hardware OATH token, certificate-based authentication |

These are the simulator’s availability labels. They cannot establish which methods a user enrolled, which are suitable for a particular flow or which a policy requires.

![Azure authentication methods with eight enabled rows and two disabled rows.](../Screenshots/03-Intermediate-Labs/Module-09/02-Entra-ID-Authentication-Methods.png)

*Figure 2 — Azure authentication methods with eight enabled rows and two disabled rows.*

### Exercise 3 — Create a fictional MFA test user

1. Open **Microsoft Entra ID → Users** and select **+ Add user**.
2. Enter **Daniel Morgan** as the display name and **daniel.morgan@cloudlab.in** as the user principal name (UPN). Check the domain and confirm creation.
3. Locate Daniel in **Active users**. Match the full UPN and read across the row. The account was **Enabled** with **0 licences**, MFA **No** and last sign-in **Never**.

![Daniel Morgan’s initial account state beneath Partner Auditor.](../Screenshots/03-Intermediate-Labs/Module-09/03-MFA-Test-User-Baseline.png)

*Figure 3 — Daniel Morgan’s initial account state beneath Partner Auditor.*

### Exercise 4 — Toggle the MFA indicator

1. Select Daniel’s verified row in **Users**.
2. Enter **3 (Toggle MFA)** and confirm the action.
3. Read the MFA column again. It changed from **No** to **Yes** while last sign-in remained **Never**. No Authenticator registration, challenge or enforcement test took place.

![Daniel’s MFA indicator set to Yes with no recorded sign-in.](../Screenshots/03-Intermediate-Labs/Module-09/04-MFA-Test-User-Enabled.png)

*Figure 4 — Daniel’s MFA indicator set to Yes with no recorded sign-in.*

### Exercise 5 — Verify the updated tenant counters

1. Return to **Microsoft Entra ID → Overview** and confirm the tenant heading.
2. Compare the two user tiles with figure 1. Check both the counts and the percentage.

| Azure metric | Baseline | After creation and toggle |
|---|---:|---:|
| Total users | 72 | 73 |
| Enabled users | 72 | 73 |
| MFA registered | 65 | 66 |
| Displayed coverage | 90% | 90% |

3. Calculate the ratios to check the unchanged display. **65 ÷ 72 ≈ 90.28%** and **66 ÷ 73 ≈ 90.41%** both round to 90% at whole-percentage precision. The counters reflected the simulated changes.

![Azure overview showing 73 enabled users and 66 registrations.](../Screenshots/03-Intermediate-Labs/Module-09/05-Entra-ID-MFA-Coverage-Updated.png)

*Figure 5 — Azure overview showing 73 enabled users and 66 registrations.*

### Exercise 6 — Restore the test user’s MFA indicator

1. Return to **Users**, match Daniel’s UPN and check that MFA still reads **Yes** before toggling again.
2. Select the account, enter **3 (Toggle MFA)** and confirm.
3. Verify **No** in Daniel’s row. The learner confirmed restoration and retained the account for exercise 12.

![Restored MFA indicator with Daniel still enabled.](../Screenshots/03-Intermediate-Labs/Module-09/06-MFA-Test-User-Status-Restored.png)

*Figure 6 — Restored MFA indicator with Daniel still enabled.*

### Exercise 7 — Investigate SSPR configuration

1. Inspect the Azure simulator’s Entra navigation. It offered no SSPR entry.
2. Select **Back to CloudLab → Microsoft 365 Admin Center → Security & Identity → SSPR**.
3. Read **Self-service password reset** from top to bottom. Compare the scope and minimum requirement before assessing whether an employee could recover access.

| Setting | Displayed value | Operational implication |
|---|---|---|
| Status | Enabled | Self-service recovery is offered to eligible accounts. |
| Target | All users excluding service accounts | Service accounts need a separate authorised recovery process. |
| Methods required | 2 of 4 | A user must satisfy two eligible methods. A mobile phone alone is insufficient. |
| Available methods | Email, mobile phone, office phone, security questions (5 questions) | Check which options the employee has registered and can still access. The questions form one method. |
| Password writeback | Enabled via Entra Connect | For supported hybrid accounts the new password should reach on-premises Active Directory. Connector health, permissions and local password rules affect success. |
| Notifications | Notify user and administrators on reset | Recipients can flag an unexpected reset for investigation. Delivery was untested. |

4. Apply the displayed rule to an employee who forgot their password and registered only a mobile phone. They lack the second method. Follow the assisted recovery workflow in section 5. No SSPR recovery or writeback was attempted.

![Microsoft 365 SSPR view showing the two-method requirement and writeback setting.](../Screenshots/03-Intermediate-Labs/Module-09/07-SSPR-Policy-Configuration.png)

*Figure 7 — Microsoft 365 SSPR view showing the two-method requirement and writeback setting.*

### Exercise 8 — Inspect Microsoft 365 MFA enrolment statistics

1. In **Microsoft 365 Admin Center → Security & Identity**, switch from **SSPR** to **MFA methods**.
2. Read the four enrolment tiles. They showed **247 total users**, **243/247 MFA enabled**, **87 passwordless** and **12 FIDO2 keys**.
3. Calculate **243 ÷ 247 × 100 ≈ 98.4%**. Keep this calculation separate from Azure’s **MFA registered** percentage. The labels and populations differ, so the figures cannot show an improvement in one synchronised tenant.

![Microsoft 365 enrolment tiles with 243 of 247 users marked MFA enabled.](../Screenshots/03-Intermediate-Labs/Module-09/08-M365-MFA-Enrollment-Overview.png)

*Figure 8 — Microsoft 365 enrolment tiles with 243 of 247 users marked MFA enabled.*

### Exercise 9 — Investigate authentication policy targeting

1. Scroll down on **MFA methods** to **Authentication methods**. Read the **State** and **Target** columns for each method.
2. Compare the two Authenticator entries and identify which groups or devices qualify for each remaining method.

| Method | State | Target |
|---|---|---|
| Microsoft Authenticator push | Enabled | All users |
| Microsoft Authenticator passwordless | Enabled | Pilot group |
| FIDO2 security key | Enabled | IT admins |
| Windows Hello for Business | Enabled | All managed devices |
| SMS | Disabled (low security) | — |
| Voice call | Disabled | — |
| OATH hardware token | Enabled | Executives |
| OATH software token (TOTP) | Enabled | Where Authenticator is unavailable |
| Email OTP | Enabled | B2B guests only |

3. Compare SMS and voice with the mobile and office phone options in exercise 7. The simplified views cannot establish the effective combined authentication and SSPR policy. No tenant-wide policies were changed.

Group targeting limits eligibility. A pilot lets administrators test registration, support and recovery with a smaller group before wider deployment. Allowing IT administrators to register a security key does not require them to use one. In Entra, Conditional Access can require a specific authentication strength.

**Phishing resistance** comes from binding authentication to the legitimate service, as with FIDO2 security keys and Windows Hello for Business. **Number matching** asks the user to enter the sign-in screen’s number in Authenticator. It reduces accidental push approvals, but an attacker can still trick someone into entering a relayed number. The push row alone does not verify number matching.

![Microsoft 365 method policies showing group restrictions and disabled phone methods.](../Screenshots/03-Intermediate-Labs/Module-09/09-M365-Authentication-Method-Policies.png)

*Figure 9 — Microsoft 365 method policies showing group restrictions and disabled phone methods.*

### Exercise 10 — Investigate authentication failures

1. Return to **CloudLab → Azure Portal → Microsoft Entra ID → Sign-in logs** under **Monitor**.
2. Scan the status column for **Failure** and match each row to its user and application. Four failures were visible on **2 January 2027**.

| Time shown | User | Application |
|---|---|---|
| 10:55:08 | Vivek Iyer | GitHub Enterprise |
| 10:44:52 | Priya Singh | SharePoint Online |
| 10:06:09 | Naveen Reddy | Outlook on the web |
| 09:46:10 | Rakesh Khanna | Outlook on the web |

3. Follow Naveen’s **10:06:09** row to the **Conditional Access** column. It read **Compliant device** alongside **Failure**. Device compliance is one access signal. It cannot validate credentials, prove MFA succeeded or confirm that every applicable policy passed.
4. Record the investigation boundary. Previous simulator testing could not open detailed sign-in records. No MFA-related cause or resolution was established.

**In a live investigation**, locate the event by user, application and timestamp, checking the time zone. Record the error code, failure reason and correlation ID. Inspect **Authentication Details** for the sequence of steps, MFA method and result. Review each applicable **Conditional Access** policy and grant control. Include the correlation ID when escalating.

![Four visible failures including Naveen’s Outlook attempt marked Compliant device.](../Screenshots/03-Intermediate-Labs/Module-09/10-Entra-ID-Authentication-Failure-Logs.png)

*Figure 10 — Four visible failures including Naveen’s Outlook attempt marked Compliant device.*

### Exercise 11 — Investigate authentication-related audit logs

1. Switch to **Microsoft Entra ID → Audit logs**. Compare **Date**, **Operation**, **Initiated by** and **Status** for **2 January 2027**.
2. Locate **Update user** at **05:19:21**, initiated by **Naveen Reddy**, and **Reset password** at **00:24:16**, initiated by **Vikash Bansal**. Both showed **Success**.
3. Check whether the affected account and changed properties are visible. The initiator may have acted on another account. The earlier update cannot be linked conclusively to Naveen’s later Outlook failure.

![Successful user update and password reset with initiators and timestamps.](../Screenshots/03-Intermediate-Labs/Module-09/11-Entra-ID-Authentication-Audit-Logs.png)

*Figure 11 — Successful user update and password reset with initiators and timestamps.*

4. Scroll to **10:19:35** and compare the **Reset password** row initiated by **Rohit Verma** with the earlier reset. This one showed **Failure**. The target account, reset mechanism and failure reason were unavailable.
5. Keep the following explanations as hypotheses pending evidence. In a live investigation, first obtain the target, reset channel and detailed result.

| Possible explanation | Check before drawing a conclusion |
|---|---|
| Insufficient permissions | For an assisted reset, verify the administrator’s role and scope over the target. |
| Insufficient verification | For SSPR, compare successful verification steps with the required methods. |
| Password policy restriction | Check the rejection reason against applicable cloud and local password policies. |
| Hybrid writeback failure | For a synchronised target using writeback, inspect connector health and matching writeback events. |

![Failed reset initiated by Rohit Verma with no target or error reason shown.](../Screenshots/03-Intermediate-Labs/Module-09/12-Entra-ID-Failed-Password-Reset.png)

*Figure 12 — Failed reset initiated by Rohit Verma with no target or error reason shown.*

### Exercise 12 — Practise an administrator-assisted password reset

1. Open **Microsoft Entra ID → Users**. Match **Daniel Morgan** to **daniel.morgan@cloudlab.in** and select his account.
2. Enter **1 (Reset password)**. The simulator displayed a generated password in a pop-up.
3. Dismiss the pop-up. The learner reported completion. No screenshot was taken to avoid recording the credential.

This was an administrator action. Daniel did not complete SSPR verification. Password validity, successful sign-in and a forced password change at next sign-in were unverified. Figure 12 concerns a separate audit event.

## 5. Troubleshooting Scenarios

These are **conceptual Service Desk workflows**. None was performed against a live account.

| Scenario | Response and verification |
|---|---|
| Lost or replaced Authenticator device | Verify identity through an approved independent channel. For a planned replacement, register and test the new device before removing the old method. If the old device is lost, report it promptly, remove its registration and use an approved recovery route. |
| Stolen mobile phone | Escalate immediately to security. Follow incident procedures to revoke sessions, restrict access and remove the compromised method. Request authorised lock or wipe for a managed device. Review recent sign-ins and verify the replacement method before restoring access. |
| Missing Authenticator notifications | Confirm the user initiated the request and selected the correct account. Check connectivity, app notifications and battery restrictions. Open Authenticator and retry once. Use an approved alternative if available, then inspect sign-in details before re-registering. |
| MFA fatigue attack | Deny unsolicited prompts, report suspicious activity and stop retrying. Record times and alert security. Investigate sign-ins, revoke sessions and reset potentially exposed credentials under the incident procedure. |
| Forgotten password with only a mobile phone registered | The employee cannot meet two checks. Verify identity under the organisation’s recovery procedure. If verification fails, escalate without resetting. An authorised administrator should check the target UPN and source of authority, perform the reset in the appropriate directory and deliver any temporary credential securely. Have the employee change it as required, register another approved method in **Security info** and verify both methods are usable. |
| Temporary Access Pass (TAP) for onboarding or recovery | Verify identity and policy eligibility. An authorised administrator can issue a short-lived pass, single-use where appropriate, and deliver it securely. Use it to register a permanent method, test that method and remove any remaining valid pass. |

### Security considerations

Use the least privileged role authorised for the target. Never ask for passwords, approval codes or TAP values in a ticket. Record the verification outcome and action taken without storing secrets. Keep tenant-wide controls intact during individual recovery. Treat an unexpected reset notification as a potential incident.

## 6. Lab Cleanup — Exercise 13

1. Open **Microsoft Entra ID → Users**. Check Daniel’s full UPN against exercise 3 before selecting the account.
2. Enter **5 (Delete)**, verify the confirmation names **Daniel Morgan** and confirm deletion.
3. Return to **Active users** and check the previous position below **Partner Auditor (Deloitte)**. The learner confirmed Daniel no longer appeared. Figure 13 shows the list ending at Partner Auditor, consistent with removal. It covers only the visible rows.

![End of the user list after deletion, with Daniel’s former row absent below Partner Auditor.](../Screenshots/03-Intermediate-Labs/Module-09/13-MFA-Test-User-Deleted.png)

*Figure 13 — End of the user list after deletion, with Daniel’s former row absent below Partner Auditor.*

4. Return to **Microsoft Entra ID → Overview**. Compare the tenant heading and all six tiles with figure 1.
5. The learner confirmed restoration. Figure 14 independently shows **72 users**, **72 enabled**, **65 MFA registered**, **90% coverage** and **27 groups**. Applications **3**, Conditional Access policies **3** and Secure Score **78%** also match the baseline.

![Restored Azure overview with the original user, registration and group counts.](../Screenshots/03-Intermediate-Labs/Module-09/14-Entra-ID-MFA-Baseline-Restored.png)

*Figure 14 — Restored Azure overview with the original user, registration and group counts.*

## 7. Simulator Limitations

- The Azure and Microsoft 365 datasets differ. Neither establishes effective policy across both views.
- The toggle changed a flag and counters. Authenticator settings were inaccessible and no real enrolment, MFA challenge or enforcement was verified.
- SSPR, notification delivery and on-premises writeback were untested. The administrator reset produced no sign-in evidence.
- Summary logs lacked the detail needed to diagnose the failures. Restored totals verify dashboard state only.

## 8. Skills Demonstrated

- Calculated registration gaps and reconciled rounded dashboard percentages.
- Compared method eligibility, pilot scope and recovery requirements.
- Distinguished sign-in outcomes from directory operations and identified evidence needed for escalation.
- Practised simulated account recovery, protected credentials and verified cleanup.

## 9. Official Microsoft Learn References

- [Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication)
- [Conditional Access authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
- [Number matching in Microsoft Authenticator](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-number-match)
- [Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [How self-service password reset works](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [On-premises password writeback](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-writeback)
- [Reset a user’s password](https://learn.microsoft.com/en-us/entra/fundamentals/users-reset-password-azure-portal)
- [Revoke access in an emergency](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins) and [audit logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)

---

[Previous — Module 08](Module-08-Microsoft-Entra-ID.md) · [Intermediate labs](README.md) · [Project home](../README.md)

Next planned module — **Module 10 — Exchange Online administration**
