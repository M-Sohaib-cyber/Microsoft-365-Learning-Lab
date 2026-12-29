# Module 06 — Users, Groups and Administrative Roles

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B06 |
| Date | 29 December 2026 |
| Level | Beginner |
| Environment | Ankit's CloudLab and Microsoft Graph Explorer |
| Lab type | Simulated administration and read-only Graph sample queries |
| Cost | £0 |
| Status | Completed with documented limitations |

## 2. Objectives

- Inspect user group memberships.
- Understand administrative roles.
- Practise role assignment and removal.
- Apply the principle of least privilege.
- Retrieve group information using Microsoft Graph.
- Identify different Microsoft 365 group types.

## 3. Tools and Resources

- [CloudLab Simulator](https://ankitcloudlab.in/)
- [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)
- Visual Studio Code
- Web browser
- Local Git repository

## 4. Inspecting User Group Membership

The existing fictional Sarah Mitchell account was reused
from previous modules.

### Procedure

1. Open the Microsoft 365 Admin Center simulator.
2. Navigate to Users → Active users.
3. Select Sarah Mitchell.
4. Open the Members of tab.

![User Group Membership](../Screenshots/02-Beginner-Labs/Module-06/01-User-Group-Membership.png)

### Result

Sarah Mitchell was not a member of any group.

The Active teams and groups page failed to load after
more than 15 minutes.

The Members of tab worked, but no option to add
group membership was available.

CloudLab group management could not be completed.

## 5. Inspecting Administrative Roles

### Procedure

1. Open Sarah Mitchell's account.
2. Select the Roles tab.
3. Inspect existing and available roles.

![Administrative Roles](../Screenshots/02-Beginner-Labs/Module-06/02-Administrative-Roles.png)

### Result

Sarah Mitchell had only the normal User option selected.

Available administrative roles included:

- Global Administrator
- Global Reader
- User Administrator
- Helpdesk Administrator
- Exchange Administrator
- SharePoint Administrator
- Teams Administrator
- License Administrator
- Billing Administrator

No changes were made to Sarah's account.

## 6. Creating a Fictional Helpdesk Account

A separate test account was created for role
management exercises.

| Property | Value |
|---|---|
| Display name | Daniel Reed |
| Username | daniel.reed |
| Department | IT |
| Job title | IT Helpdesk Analyst |
| Usage location | United Kingdom |
| Product licence | Unlicensed |
| Initial role | User |

Only fictional information was used.

## 7. Assigning the Helpdesk Administrator Role

Helpdesk Administrator provides limited administrative
permissions for supported user assistance tasks.

### Procedure

1. Navigate to Users → Active users.
2. Open Daniel Reed's account.
3. Select the Roles tab.
4. Select Helpdesk Administrator.
5. Save the changes.
6. Reopen the account and verify the assignment.

![Helpdesk Role Assigned](../Screenshots/02-Beginner-Labs/Module-06/03-Helpdesk-Role-Assigned.png)

### Result

The Helpdesk Administrator role was successfully
assigned in the simulator.

Global Administrator was not assigned.

Actual administrative permission enforcement
was not tested.

## 8. Removing the Administrative Role

### Procedure

1. Open Daniel Reed's Roles tab.
2. Deselect Helpdesk Administrator.
3. Retain the normal User option.
4. Save the changes.
5. Reopen the account to verify removal.

![Helpdesk Role Removed](../Screenshots/02-Beginner-Labs/Module-06/04-Helpdesk-Role-Removed.png)

### Result

The temporary administrative role was successfully
removed in the simulator.

This demonstrated the principle of least privilege
and the role assignment lifecycle.

## 9. Role-Based Access Control

Navigation: Roles & admins → Admin roles

![Administrative Roles Overview](../Screenshots/02-Beginner-Labs/Module-06/05-Administrative-Roles-Overview.png)

### Observed Simulator Statistics

| Property | Value |
|---|---:|
| Total role assignments | 134 |
| Built-in roles in use | 18 |
| Custom roles | 2 |
| Tier-0 administrators with PIM eligibility | 12 |

These figures represent simulated data.

### Role Comparison

| Role | Responsibility |
|---|---|
| Helpdesk Administrator | Routine user support and permitted password resets |
| User Administrator | User and supported group management |
| Groups Administrator | Group administration |
| License Administrator | Product licence assignments |
| Exchange Administrator | Email and mailbox administration |
| Global Reader | Read-only administrative access |
| Global Administrator | Highly privileged tenant administration |

Individual role details and the PIM eligibility tab
did not open in CloudLab.

No privileged settings were modified.

## 10. Alternative Group Investigation

Because CloudLab group management was unavailable,
Microsoft Graph Explorer was used to inspect group
objects within Microsoft's sample tenant.

### Procedure

1. Open Microsoft Graph Explorer.
2. Continue using the sample tenant without signing in.
3. Select the GET request method.
4. Enter the following endpoint:

```text
https://graph.microsoft.com/v1.0/groups
```

5. Run the query.
6. Open and expand Response preview.

![Microsoft Graph Group Query](../Screenshots/02-Beginner-Labs/Module-06/06-Graph-Group-Query.png)

*The sample response shows `Unified` for Sales and Marketing. The HTTP status reported below is outside the capture.*

### Result

The request returned HTTP 200 OK.

The response included a group named Sales and Marketing
with the groupTypes property containing Unified.

This identifies it as a Microsoft 365 group.

## 11. Inspecting Microsoft 365 Group Properties

The All Company sample group was inspected to identify
email functionality and membership information.

![Graph Group Properties](../Screenshots/02-Beginner-Labs/Module-06/07-Graph-Group-Properties.png)

*This excerpt shows the `allcompany` mail nickname, `mailEnabled` and `membershipRule`.*

Further inspection showed its security and
visibility properties.

![Graph Group Security Properties](../Screenshots/02-Beginner-Labs/Module-06/08-Graph-Group-Security-Properties.png)

*The second excerpt shows `securityEnabled` and `visibility`. The two excerpts do not show a common object ID, so the association relies on the lab notes.*

### Observed Properties

| Property | Value |
|---|---|
| Mail nickname | allcompany |
| groupTypes | Unified |
| mailEnabled | true |
| securityEnabled | false |
| membershipRule | null |
| visibility | Public |
| onPremisesSyncEnabled | null |

### Interpretation

The object is a Microsoft 365 group with email
functionality and no dynamic membership rule shown.

Public group visibility does not automatically mean
its confidential documents are publicly accessible.

## 12. Identifying a Security Group

The returned group collection was searched for:

```json
"securityEnabled": true
```

A group called sg-Legal was identified.

![Graph response showing the boundary between two group objects](../Screenshots/02-Beginner-Labs/Module-06/09-Graph-Security-Group.png)

*The highlighted `securityEnabled: true` belongs to the preceding object. The next object shows the name `sg-Legal`, but its classification fields are outside the capture.*

### Properties Recorded in the Lab Notes

```json
{
    "displayName": "sg-Legal",
    "description": "All legal executives",
    "groupTypes": [],
    "mailEnabled": false,
    "securityEnabled": true,
    "membershipRule": null,
    "onPremisesSyncEnabled": null
}
```

### Interpretation

- securityEnabled is true.
- mailEnabled is false.
- groupTypes does not contain Unified or DynamicMembership.

Taken together, the recorded values indicate an assigned security group under [Microsoft Graph group classification](https://learn.microsoft.com/en-us/graph/api/resources/groups-overview). The screenshot alone cannot verify that classification for `sg-Legal`.

Actual group permissions and resource access
were not tested.

## 13. Comparing Group Types

| Group type | Primary purpose |
|---|---|
| Microsoft 365 Group | Collaboration and shared resources |
| Security Group | Resource permissions |
| Distribution Group | Email distribution |
| Mail-enabled Security Group | Permissions and email distribution |
| Shared Mailbox | Shared inbox for multiple authorised users |

### Microsoft Graph Identification

| Group type | groupTypes | mailEnabled | securityEnabled |
|---|---|---|---|
| Microsoft 365 Group | Unified | true | May vary |
| Assigned Security Group | Empty | false | true |
| Distribution Group | Empty | true | false |
| Mail-enabled Security Group | Empty | true | true |

Dynamic security groups contain DynamicMembership
in groupTypes.

A shared mailbox is a mailbox resource rather than
an ordinary group object.

## 14. Graph Explorer Troubleshooting

The following request attempted to select properties with `$select`. This limits the fields returned for each group. By contrast, `$filter` restricts which groups match a condition. See [Microsoft Graph query parameters](https://learn.microsoft.com/en-us/graph/query-parameters).

```text
https://graph.microsoft.com/v1.0/groups?$select=displayName,groupTypes,mailEnabled,securityEnabled
```

The response preview did not reliably update,
so the requested property selection could not be independently verified.

Refreshing Graph Explorer returned the default
sample user profile.

Selecting the predefined Groups query restored
the group collection response.

Group member-list retrieval was not verified.

No POST, PATCH or DELETE operations were performed.

## 15. Practical Results

| Exercise | Result |
|---|---|
| User membership inspection | Successful |
| CloudLab group creation | Unavailable |
| Group membership modification | Unavailable |
| Administrative role inspection | Successful |
| Helpdesk role assignment | Successful |
| Helpdesk role removal | Successful |
| Roles dashboard inspection | Successful |
| Individual role details | Unavailable |
| PIM eligibility inspection | Unavailable |
| Graph group query | Successful |
| Microsoft 365 group identification | Successful |
| Security group identification | Recorded for `sg-Legal`. Screenshot evidence is incomplete. |
| Graph property selection with `$select` | Not verified |

## 16. Lab Limitations

- CloudLab is a simulator, not a production tenant.
- Group creation and membership modification were unavailable.
- Real administrative permissions were not tested.
- PIM activation was not tested.
- Microsoft Graph Explorer used Microsoft's sample tenant.
- Actual group membership assignment was not tested.
- Live hybrid identity synchronisation was not performed.

## 17. Conclusion

This lab demonstrated administrative role management,
user membership inspection and API-based group
identification.

Microsoft Graph Explorer provided an alternative means
of inspecting group structures when the CloudLab
group management interface was unavailable.

The temporary Helpdesk Administrator assignment
was removed.

No real accounts or production environments were
modified, and no subscriptions were purchased.

## 18. Official References

- [Microsoft Entra Users and Groups](https://learn.microsoft.com/en-us/entra/identity/users/directory-overview-user-model)
- [Microsoft 365 Group Types](https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/compare-groups)
- [Microsoft 365 Administrator Roles](https://learn.microsoft.com/en-us/office365/admin/add-users/about-admin-roles)
- [Microsoft Graph Explorer](https://learn.microsoft.com/en-us/graph/graph-explorer/graph-explorer-overview)
- [Microsoft Entra Cloud Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)

---

[Previous — Module 05](Module-05-Admin-Center.md) · [Project home](../README.md) · [Next — Module 07](Module-07-Microsoft-365-Services.md)
