# Microsoft 365 Administration Project

Identity, access, licensing and service monitoring in a Microsoft 365 tenant for a fictional company, **Techcorp**.

> **Disclaimer:** A personal practical project, not a production enterprise deployment.

## Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Environment](#environment)
- [Implementation](#implementation)
  - [User lifecycle](#user-lifecycle)
  - [Groups and Teams](#groups-and-teams)
  - [License management](#license-management)
  - [Roles and access control](#roles-and-access-control)
  - [Service monitoring](#service-monitoring)
- [Skills demonstrated](#skills-demonstrated)
- [Outcomes and limitations](#outcomes-and-limitations)

## Overview

I used the Microsoft 365 admin center to manage accounts through their lifecycle, organise users into groups and a team, manage licenses, delegate helpdesk administration and check what that delegated account could do.

<p align="center">
  <img src="assets/screenshots/01-environment/admin-center-dashboard.png" alt="Admin center home with the tenant’s user list and license state" width="850"><br>
  <em>Admin center home with the tenant’s user list and license state</em>
</p>

## Objectives

- Manage the user account lifecycle, from creation to recovery.
- Organise access with a security group and a private team.
- Assign and remove product licenses.
- Delegate support tasks with a limited admin role.
- Follow service health and planned changes.

## Environment

| Item | Detail |
|---|---|
| Portal | Microsoft 365 admin center |
| Subscription | Microsoft 365 Business Standard with Copilot (25 licenses) |
| Services involved | Identity and user management, groups, Microsoft Teams, licensing, service health, message center |

## Implementation

### User lifecycle

These tasks are the core of onboarding, offboarding and incident response.

#### Account creation

Created `omar.ali` with an auto-generated password that must be changed at first sign-in. The account was created without a product license.

<p align="center">
  <img src="assets/screenshots/02-user-management/user-creation-basics.png" alt="New account: name, sign-in name and forced password change" width="850"><br>
  <em>New account: name, sign-in name and forced password change</em>
</p>

<p align="center">
  <img src="assets/screenshots/02-user-management/user-created.png" alt="Account added to active users" width="850"><br>
  <em>Account added to active users</em>
</p>

#### Password reset

Reset the password with a forced change at next sign-in, so the administrator-issued value is temporary.

<p align="center">
  <img src="assets/screenshots/02-user-management/password-reset.png" alt="Password reset completed" width="850"><br>
  <em>Password reset completed</em>
</p>

#### Containing an account

Blocked sign-in and initiated sign-out of all sessions. Blocking does not delete data or stop incoming mail. Sign-out can take time to reach every device.

<p align="center">
  <img src="assets/screenshots/02-user-management/sign-in-blocked.png" alt="Sign-in blocked for the account" width="850"><br>
  <em>Sign-in blocked for the account</em>
</p>

<p align="center">
  <img src="assets/screenshots/02-user-management/sessions-sign-out.png" alt="Sign-out of all sessions initiated" width="850"><br>
  <em>Sign-out of all sessions initiated</em>
</p>

#### Deletion and recovery

Deleted the account and restored it from **Deleted users** within the 30-day window. The portal notes that previous licenses must be reassigned after a restore.

<p align="center">
  <img src="assets/screenshots/02-user-management/user-deleted.png" alt="Account deleted, recoverable for 30 days" width="850"><br>
  <em>Account deleted, recoverable for 30 days</em>
</p>

<p align="center">
  <img src="assets/screenshots/02-user-management/user-restored.png" alt="Deleted account restored (password redacted)" width="850"><br>
  <em>Deleted account restored (password redacted)</em>
</p>

### Groups and Teams

Groups and teams let access be managed collectively.

#### Security group

Created the security group `IT-Departmen` (description: *IT Department Users*) and added `user01` and `user02`. Security groups grant access to resources collectively.

<p align="center">
  <img src="assets/screenshots/03-groups-and-teams/security-group-members.png" alt="Two members added to the security group" width="850"><br>
  <em>Two members added to the security group</em>
</p>

#### Organisation-wide group

The `All-Employees` security group holds seven accounts, including the helpdesk account.

<p align="center">
  <img src="assets/screenshots/03-groups-and-teams/all-employees-members.png" alt="All-Employees security group with seven members" width="850"><br>
  <em>All-Employees security group with seven members</em>
</p>

#### Private team

Created `Helpdesk-Team` with one owner and the address `IT@`. A private team can only be joined when an owner adds the person. Microsoft recommends at least two owners.

<p align="center">
  <img src="assets/screenshots/03-groups-and-teams/team-privacy-settings.png" alt="Team email address and Private visibility" width="850"><br>
  <em>Team email address and Private visibility</em>
</p>

<p align="center">
  <img src="assets/screenshots/03-groups-and-teams/team-created.png" alt="Helpdesk-Team created" width="850"><br>
  <em>Helpdesk-Team created</em>
</p>

### License management

Group-based licensing avoids managing licenses one account at a time.

#### Direct assignment and removal

Assigned Microsoft 365 Business Standard with Copilot to `it.helpdesk`, then cleared the license from the account’s **Licenses and apps** tab. Removing unused licenses frees them for other users.

<p align="center">
  <img src="assets/screenshots/04-license-management/license-assigned-to-user.png" alt="License assigned to the helpdesk account (2 of 25)" width="850"><br>
  <em>License assigned to the helpdesk account (2 of 25)</em>
</p>

<p align="center">
  <img src="assets/screenshots/04-license-management/license-removal.png" alt="License cleared from the account, ready to save" width="850"><br>
  <em>License cleared from the account, ready to save</em>
</p>

#### Group assignment

Selected `IT-Departmen` (2 members) for license assignment. The group then appeared on the license page, and `user01` shows the license as inherited from group-based licensing.

<p align="center">
  <img src="assets/screenshots/04-license-management/group-license-assignment.png" alt="Selecting the security group for license assignment" width="850"><br>
  <em>Selecting the security group for license assignment</em>
</p>

<p align="center">
  <img src="assets/screenshots/04-license-management/group-listed-on-license.png" alt="The group listed on the license page" width="850"><br>
  <em>The group listed on the license page</em>
</p>

<p align="center">
  <img src="assets/screenshots/04-license-management/license-inherited-from-group.png" alt="user01 holds the license inherited from the security group" width="850"><br>
  <em>user01 holds the license inherited from the security group</em>
</p>

### Roles and access control

A limited role follows least privilege: support staff get only what they need.

#### Role assignment

Gave `it.helpdesk` the **Helpdesk Administrator** role, which covers password resets for non-admins and some admin roles, service requests and service health.

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/helpdesk-role-selection.png" alt="Selecting the Helpdesk Administrator role" width="850"><br>
  <em>Selecting the Helpdesk Administrator role</em>
</p>

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/helpdesk-role-assigned.png" alt="Role shown on the account" width="850"><br>
  <em>Role shown on the account</em>
</p>

#### Verification from the helpdesk account

After the first-sign-in password change, worked as `it.helpdesk`. Reset the password of a standard user successfully. Changing admin roles was refused.

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/first-sign-in-password-change.png" alt="First sign-in requires a new password" width="850"><br>
  <em>First sign-in requires a new password</em>
</p>

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/helpdesk-reset-password-option.png" alt="Signed in as helpdesk: Reset password is available for a standard user" width="850"><br>
  <em>Signed in as helpdesk: Reset password is available for a standard user</em>
</p>

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/helpdesk-password-reset-success.png" alt="Signed in as helpdesk: password reset for a standard user succeeded" width="850"><br>
  <em>Signed in as helpdesk: password reset for a standard user succeeded</em>
</p>

<p align="center">
  <img src="assets/screenshots/05-roles-and-access/helpdesk-role-change-denied.png" alt="Signed in as helpdesk: saving role changes is denied" width="850"><br>
  <em>Signed in as helpdesk: saving role changes is denied</em>
</p>

### Service monitoring

Checking service health first helps separate a Microsoft-side fault from a local one.

#### Service health

Reviewed workload status, an incident about repeated sign-in prompts in Office apps (MO1588495) and an advisory about missing organisation information (MO1557494). These are Microsoft-reported issues that I reviewed, not faults I resolved.

<p align="center">
  <img src="assets/screenshots/07-monitoring/service-health-overview.png" alt="Service status across Microsoft 365 workloads" width="850"><br>
  <em>Service status across Microsoft 365 workloads</em>
</p>

<p align="center">
  <img src="assets/screenshots/07-monitoring/incident-details.png" alt="Incident record: impact, scope and preliminary root cause" width="850"><br>
  <em>Incident record: impact, scope and preliminary root cause</em>
</p>

<p align="center">
  <img src="assets/screenshots/07-monitoring/advisory-details.png" alt="Advisory record: affected services and root cause" width="850"><br>
  <em>Advisory record: affected services and root cause</em>
</p>

#### Message center

Reviewed planned changes, including a Current Channel update for Microsoft 365 Apps (MC1604874).

<p align="center">
  <img src="assets/screenshots/07-monitoring/message-center-update.png" alt="Message center notice for a Microsoft 365 Apps update" width="850"><br>
  <em>Message center notice for a Microsoft 365 Apps update</em>
</p>

## Skills demonstrated

- Microsoft 365 user and account administration
- Role-based access control and permission testing
- Security group and Microsoft Teams provisioning
- License management
- Service health and change monitoring
- Technical documentation

## Outcomes and limitations

- The account lifecycle was completed end to end, including recovery of a deleted user.
- The limited role was verified from the delegated account’s own session.
- Group-based license inheritance was verified on a member account (`user01`).
- Usage reports had no data at the time of review.
- Multi-factor authentication and Conditional Access were not configured.

Passwords, object identifiers and the tenant domain are redacted in the screenshots.
