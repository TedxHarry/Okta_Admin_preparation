# Manage Users

Start here to learn what Okta stores about a user, how that person gets an active account, and what happens to their access when you suspend or deactivate them.

## Start with the story

A new employee joins, needs an Okta account, receives applications, may need sign-in recovery, and eventually changes roles or leaves. These are different operations on the same account, so learn them in sequence.

**Follow the logic:** Identify the correct person → create or import their Okta account → complete activation → read the profile and status → find the actual application-assignment path → recover access if it fails → suspend or deactivate when appropriate.

**What to prove:** The same account and its status under **Directory → People**, its groups and app assignments, the sign-in outcome, and any connected application's separate account state. An Okta record existing does not prove the user has completed setup, and an app tile does not prove provisioning.

Start with [Lesson 1](manage-users/01-read-an-okta-user-record.md), then work through the labs and explain each action before performing it.

## Theory

1. [Read an Okta user record](manage-users/01-read-an-okta-user-record.md)
2. [Create and activate a user](manage-users/02-create-and-activate-a-user.md)
3. [Bring users into Okta through imports or first sign-in](manage-users/03-import-users-and-first-sign-in.md)
4. [Understand who controls the user’s data](manage-users/04-understand-who-controls-user-data.md)
5. [Restore sign-in access](manage-users/05-restore-sign-in-access.md)
6. [Give, find, and remove app access](manage-users/06-give-find-and-remove-app-access.md)
7. [Pause access, end sessions, and offboard a user](manage-users/07-pause-access-end-sessions-and-offboard-a-user.md)

Open a lesson’s **Revision** tab for a cheat sheet and exam connections. Use **Quiz** for scored choices, troubleshooting scenarios, and interview questions.

## Hands-on labs

[Start the end-to-end Manage Users project](manage-users/user-lifecycle-project.md){ .md-button .md-button--primary }

Use the project after reading the theory. Onboard test users, work recovery tickets, and verify access from the initial grant through offboarding. The [seven guided labs](manage-users/hands-on-labs.md) are available when you want to practice an individual task.

## Related lessons and labs

| Start with | What you will practice |
| --- | --- |
| [Your Okta org](../week-01-foundations/lessons/01-your-okta-org.md) | Open the Admin Console and find an existing user under **Directory → People**. |
| [Users, profiles, and activation](../week-01-foundations/lessons/02-users-profiles-and-activation.md) | Create two test users and compare **Activate now** with **Activate later**. Find each user's profile and account status. |
| [Universal Directory and profile attributes](../week-02-directory-and-lifecycle/lessons/01-universal-directory-and-profile-attributes.md) | Add a practice profile field and save a different value for each test user. |
| [Suspend, deactivate, and restore a user](../week-02-directory-and-lifecycle/lessons/03-user-account-lifecycle.md) | Compare what happens to sign-in and app access. Restore the account and verify its access. |

Use an Okta lab org, an administrator account with the permissions listed in each lab, and a test email inbox you control. The account lifecycle lab uses the practice bookmark from [Application assignment and the End-User Dashboard](../week-01-foundations/lessons/04-application-assignment-and-dashboard.md). Follow that lesson's bookmark setup before you start the lifecycle lab.
