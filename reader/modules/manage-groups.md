# Module 2 · Manage Groups

Okta groups organize users by department, team, responsibility, or shared access. Membership can determine application assignments, rule scope, and policy requirements. A group's source determines where its members are managed.

## How group-based access works

An employee can receive an application through this sequence:

**Okta user → Group membership → Application assignment → Optional account provisioning → Sign-in policy → Application permissions**

Each stage has separate evidence. An app assignment does not prove that an account exists in the receiving application, and a successful sign-in does not prove that the application granted the intended role.

Removing one group membership ends the assignment supplied by that group. Access can remain through another assigned group or a direct assignment.

## Topics

[Groups and application access](manage-groups/00-understand-groups-and-access-flow.md)

1. [Identify the group and its owner](manage-groups/01-identify-the-group-and-its-owner.md)
2. [Create a group and manage membership](manage-groups/02-create-a-group-and-manage-membership.md)
3. [Build and test a basic group rule](manage-groups/03-build-and-test-a-basic-group-rule.md)
4. [Write an advanced group rule](manage-groups/04-write-an-advanced-group-rule.md)
5. [Change, verify, and troubleshoot rules](manage-groups/05-change-verify-and-troubleshoot-rules.md)
6. [Assign apps and resolve group priority](manage-groups/06-assign-apps-and-resolve-group-priority.md)
7. [Import groups and trace source ownership](manage-groups/07-import-groups-and-trace-source-ownership.md)
8. [Push groups and link an existing target group](manage-groups/08-push-groups-and-link-an-existing-target-group.md)
9. [Verify groups across apps, policies, and governance](manage-groups/09-verify-groups-across-apps-policies-and-governance.md)

## Labs

**Native group and assignment labs:** An Okta Identity Engine test org, an administrator with the relevant permissions, non-admin test users, and a disposable Bookmark App. Bookmark Apps do not provision downstream accounts.

**Integration labs:** An appropriately configured directory, provisioning-enabled application, or sign-in test application, depending on the exercise. Group import and Group Push require supported integrations and permissions. Sample records are available for exercises without a live connection.

Use disposable accounts and groups. Do not modify production assignments, administrator groups, or the Everyone group.

[Hands-on labs](manage-groups/hands-on-labs.md) · [Group access project](manage-groups/group-access-project.md)

## Official documentation

[Okta · Manage groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-groups-main.htm) · [Okta · Group source types](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-types.htm) · [Okta · App assignments and Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm) · [Administrator Performance Exam Study Guide](https://certification.okta.com/page/administrator-performance-exam-study-guide)
