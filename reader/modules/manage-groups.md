# Module 2 · Manage Groups

Learn Okta groups from first principles, then practice every stage of their lifecycle: creating groups, managing membership, writing rules, assigning applications, importing groups, pushing memberships, and investigating access.

[Start the boot camp primer](manage-groups/00-understand-groups-and-access-flow.md){ .md-button .md-button--primary }

[Open all nine hands-on labs](manage-groups/hands-on-labs.md){ .md-button }

## How to study these lessons

Start with a user who needs an application. Follow **user → group membership → group-based app assignment → optional provisioning → sign-in → target application permissions**. After you understand the first flow, compare what happens when the user belongs to two groups or when membership comes from AD instead of Okta.

Every lab should let you predict a change and verify the exact records afterward. The [boot camp primer](manage-groups/00-understand-groups-and-access-flow.md) teaches this from first principles before the nine deeper lessons.

## What you will be able to do

By the end of this module, you should be able to take a group-related access request and answer four questions with evidence: **Who is the user? Which group and membership path applies? What access does the group assign? What changed in the target app or sign-in policy?**

A group, an application assignment, a provisioned account, and an application role are distinct things. Treat them as separate records you can inspect rather than one automatic chain of success.

## Your boot camp route

Work in order if you are new to Okta administration. If you already know the basics, use the lesson links as a targeted reference.

| Stage | What you learn | What you prove |
| --- | --- | --- |
| **Start here** | [Groups and access flow](manage-groups/00-understand-groups-and-access-flow.md) | Create two test groups, assign a test app, and predict what survives when group membership changes |
| **Know the group** | [Lesson 1](manage-groups/01-identify-the-group-and-its-owner.md) and [Lesson 2](manage-groups/02-create-a-group-and-manage-membership.md) | Find exact group ID/source, create groups, and verify member changes in the System Log |
| **Automate membership** | [Lessons 3–5](manage-groups/03-build-and-test-a-basic-group-rule.md) | Build, preview, activate, edit, and troubleshoot basic and advanced group rules |
| **Manage access** | [Lesson 6](manage-groups/06-assign-apps-and-resolve-group-priority.md) | Explain overlapping app assignments and investigate group priority |
| **Connect directories and apps** | [Lesson 7](manage-groups/07-import-groups-and-trace-source-ownership.md) and [Lesson 8](manage-groups/08-push-groups-and-link-an-existing-target-group.md) | Trace authoritative imported membership and verify Group Push or Group Linking with a supported connector |
| **Operate and diagnose** | [Lesson 9](manage-groups/09-verify-groups-across-apps-policies-and-governance.md) | Separate app assignment, provisioning, sign-in policy, and downstream authorization issues |

### What you need to practice

**Core labs (primer and Lessons 1–6):** A disposable Okta Identity Engine org; an administrator with group, rule, and app-assignment permissions; non-admin test users; and a safe Bookmark App. A Bookmark App is useful for proving assignment and dashboard behavior, but it does **not** prove downstream provisioning.

**Integration labs (Lessons 7–9):** An appropriately configured external directory, provisioning-enabled application, or sign-in test app depending on the lab. Each lesson states its specific requirements. If your org lacks a connector or a licensed feature, use the documented observation/decision exercise and do not claim the live integration test was completed.

Use test groups and users; do not change Everyone, administrator groups, production rules, or production app assignments while practicing.

## Lessons

1. [Identify the group and its owner](manage-groups/01-identify-the-group-and-its-owner.md)
2. [Create a group and manage membership](manage-groups/02-create-a-group-and-manage-membership.md)
3. [Build and test a basic group rule](manage-groups/03-build-and-test-a-basic-group-rule.md)
4. [Write an advanced group rule](manage-groups/04-write-an-advanced-group-rule.md)
5. [Change, verify, and troubleshoot rules](manage-groups/05-change-verify-and-troubleshoot-rules.md)
6. [Assign apps and resolve group priority](manage-groups/06-assign-apps-and-resolve-group-priority.md)
7. [Import groups and trace source ownership](manage-groups/07-import-groups-and-trace-source-ownership.md)
8. [Push groups and link an existing target group](manage-groups/08-push-groups-and-link-an-existing-target-group.md)
9. [Verify groups across apps, policies, and governance](manage-groups/09-verify-groups-across-apps-policies-and-governance.md)

Each lesson retains **Theory**, **Hands-on Lab**, **Revision**, and **Quiz** sections. Start with the theory to understand the behavior, complete the lab, check the revision points, then answer the questions without opening the solution.

## Final project and self-assessment

After the guided labs, complete the [Manage Groups end-to-end project](manage-groups/group-access-project.md) and the [independent joiner, mover, and access-review capstone](manage-groups/hands-on-labs.md#capstone).

Do not mark this module complete solely because you read every page. You should be able to **predict** a membership change, **configure** it safely, **verify** the outcome in the correct system, and **explain** a failed result.

## Official reading

[Okta · Manage groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-groups-main.htm) · [Okta · Group source types](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-types.htm) · [Okta · App assignments and Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm) · [Administrator Performance Exam Study Guide](https://certification.okta.com/page/administrator-performance-exam-study-guide)

If group management is new to you, review [Module 1 · Manage Users](manage-users.md) to practice finding the exact user record first.
