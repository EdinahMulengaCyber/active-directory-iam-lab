# Windows Server Active Directory IAM Lab

## About This Lab

I created this lab to practice identity and access tasks that are common in IT support and IAM work. I used Windows Server 2022 in VirtualBox and built a small Active Directory environment with three sample employees.

This gave me practice with creating users, organizing accounts, using security groups, giving limited permissions to a help desk group, and disabling an account when someone leaves an organization.

## Lab Setup

| Item | My setup |
| --- | --- |
| Virtual machine | Oracle VirtualBox |
| Server | `DC01` running Windows Server 2022 |
| Domain | `iamlab.local` |
| Server roles | Active Directory Domain Services and DNS |
| Main OU | `IAM-Lab` |
| OUs | `Users`, `Groups`, `Workstations`, and `Disabled Users` |
| Snapshot | `IAM-Lab-Complete` |

## What I Did

1. Set up `DC01` as the domain controller and confirmed that Active Directory Domain Services and DNS were running.
2. Created the `IAM-Lab` structure in Active Directory Users and Computers.
3. Added three fictional employee accounts and placed them in the Users OU.
4. Assigned each user to a security group based on the employee role.
5. Used the Delegation of Control Wizard on `IAM-Lab/Users` to allow the IT Helpdesk group to reset passwords and require a password change at the next sign in.
6. Disabled Casey Rivera's account and moved it to the `Disabled Users` OU to practice the offboarding process.
7. Saved the finished virtual machine as the `IAM-Lab-Complete` snapshot.

## Test Accounts

| User | Group | Final status |
| --- | --- | --- |
| Taylor Morgan | IT Helpdesk | Enabled |
| Jordan Blake | HR | Enabled |
| Casey Rivera | Finance | Disabled and moved to `Disabled Users` |

## A Problem I Solved

When I first typed `GG-IT-Helpdesk` into the Delegation of Control Wizard, Active Directory could not find it and showed **Name Not Found**. I clicked **Advanced**, then **Find Now**, selected the existing group, and checked that only one group was listed. This allowed me to finish the delegation.

## What I Learned

* Security groups make it easier to manage access by job role instead of changing permissions for each person.
* Least privilege means giving the help desk only the access it needs for its work.
* Disabling and moving a former employee's account blocks new sign ins while keeping the account record available.

## Screenshots

These screenshots show the directory structure, the delegation setup, and the final disabled account.

* [Directory structure and users](directory-users.jpg)
* [Delegation wizard summary](helpdesk-delegation.jpg)

![Active Directory Users and Computers showing Casey Rivera's disabled account in the Disabled Users OU](casey-rivera-offboarding.jpg)

The password reset delegation is configured. I have not yet signed in with a separate help desk account to test the full reset process. That is the next step I plan to add.

## Resume Summary

> Built a Windows Server 2022 Active Directory home lab in VirtualBox, created test users and role based security groups, delegated password reset access to a help desk group, and practiced account offboarding.
