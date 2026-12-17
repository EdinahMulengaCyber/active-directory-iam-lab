# Windows Server Active Directory IAM Lab

## Project Overview

I built a Windows Server 2022 home lab to practice identity and access management in Active Directory. I set up a domain controller, provisioned three test users, assigned security groups by job role, delegated password resets to the IT Helpdesk group, and simulated an employee departure.

## Lab Configuration

| Component | Configuration |
| --- | --- |
| Virtualization | Oracle VirtualBox |
| Domain controller | `DC01`, Windows Server 2022 |
| Active Directory domain | `iamlab.local` |
| Server roles | Active Directory Domain Services (AD DS) and DNS |
| Custom organizational units | `Users`, `Groups`, `Workstations`, and `Disabled Users` under `IAM-Lab` |
| VirtualBox snapshot | `IAM-Lab-Complete` |

## Implementation

1. Promoted `DC01` to a domain controller and checked the AD DS and DNS roles in Server Manager.
2. Created the organizational units in Active Directory Users and Computers and added three fictional employee accounts. I used global security groups to organize users by job role.
3. Used the Delegation of Control Wizard on `IAM-Lab/Users` and selected **Reset user passwords and force password change at next logon** for the IT Helpdesk group. The delegation was scoped to the lab's Users OU.
4. Disabled Casey Rivera's account and moved it to `IAM-Lab/Disabled Users`. I verified the account's location and disabled status in Active Directory Users and Computers.
5. Saved the completed VM state as the `IAM-Lab-Complete` snapshot.

| Test user | Role group at provisioning | Final account state |
| --- | --- | --- |
| Taylor Morgan | IT Helpdesk | Enabled |
| Jordan Blake | HR | Enabled |
| Casey Rivera | Finance | Disabled and moved to `Disabled Users` |

## Troubleshooting

The wizard returned **Name Not Found** when I typed the help-desk group name. I used **Advanced → Find Now** to select the existing group from Active Directory, confirmed it was the only selection, and checked the target OU in the summary before applying the change.

## Security Concepts Practiced

- **Group-based access.** Organize users into security groups based on their job roles.
- **Least privilege.** Give the help desk a specific password-reset permission within one OU.
- **Account lifecycle.** Disable a departing user's account to block new domain sign-ins while retaining the directory record.

## Evidence

The photos show the OU and user layout, the chosen delegation scope, and the final offboarding state. An end-to-end password reset from a standard help-desk account is a follow-up test.

| Evidence | What it shows |
| --- | --- |
| [Directory structure and users](directory-users.jpg) | The four child OUs and three test identities before offboarding. |
| [Delegation wizard summary](helpdesk-delegation.jpg) | The `IAM-Lab/Users` OU and the selected IT Helpdesk group. |

![Active Directory Users and Computers showing Casey Rivera's disabled account in IAM-Lab/Disabled Users](casey-rivera-offboarding.jpg)

## Resume Bullet

- Built a Windows Server 2022 Active Directory home lab, provisioned three test identities with role-based security groups, configured OU-scoped help-desk password-reset delegation, and demonstrated account offboarding.
