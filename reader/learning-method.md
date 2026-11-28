# How to study this Okta boot camp

This course teaches Okta the way you would learn beside an experienced administrator. Each lesson begins with a plain explanation, follows the logic in order, and then lets you check the result in a safe lab.

## The method

1. **What is it?** Learn the term in one or two ordinary sentences. Do not start by memorizing the menu path.
2. **Why does it exist?** Start with a small problem an administrator needs to solve.
3. **How does it work?** Follow the events and the data in the order they happen. At each stage, ask what changed and which system owns that change.
4. **What is different from a similar feature?** Compare related features before choosing a setting.
5. **How do I configure it?** Complete the hands-on steps in a disposable test environment.
6. **How do I prove it worked?** Use the current user, group, app or directory record and the appropriate System Log or target-app evidence.
7. **What happens if one step fails?** Find the first stage where the result differs from the prediction, then troubleshoot that stage.
8. **Can I explain it without notes?** Complete the quiz and lesson checklist only after predicting the outcomes yourself.

## Worked example: how a user gets an app

Suppose a company has a **Sales** group. An administrator assigns a CRM application to that group.

**What is a group?** A group is a collection of users. The group can be used to assign applications or scope policies.

**Why use it?** Every Sales employee needs the same CRM app. Managing one group avoids repeatedly assigning the app one employee at a time.

**Follow the flow:**

1. A Sales employee has an Okta user account. Verify the correct user under **Directory → People**.
2. The employee becomes a member of the Sales group. Verify the user on the group's **People** tab.
3. The Sales group is assigned the CRM integration. Verify the group and user under the app's **Assignments**.
4. If the integration supports and has enabled provisioning, Okta can create or update an account in the CRM. Check that account at the receiving application.
5. During sign-in, applicable Okta policies can challenge or deny the user. Inspect the event and rule that applied.
6. The CRM separately decides which roles and resources the account can access. Verify these permissions inside the CRM.

**Now change one thing.** Remove the employee from Sales. Does the CRM assignment disappear? It should lose the grant supplied by Sales, but it might remain through another group or a direct assignment. Check all surviving paths.

This is how to study any feature: learn the mechanism, predict a changed outcome, then find evidence.

## Read the lessons in order

| Start here | What you should understand and prove |
| --- | --- |
| [Manage Users](modules/manage-users.md) | Find an exact account, understand status and profile, and follow access from activation to offboarding |
| [Manage Groups](modules/manage-groups.md) | Trace membership, app assignment, group rules, imports, and Group Push |
| [Manage Profiles](modules/manage-profiles.md) | Trace values from source records through schemas, mappings, and app or SAML outputs |
| [Active Directory Integration](modules/active-directory.md) | Follow an AD record through the agent, import, matching, delegated authentication, and write-back |
| [Behavior Detection](modules/behavior-detection.md) | Explain how a sign-in signal and app policy produce a challenge, then verify the exact event |

The **Foundations**, **Universal Directory and lifecycle**, and **SAML** lessons reinforce these modules through additional exercises.

## Use the tabs

**Theory** explains the idea, why it exists, and the logical process. **Hands-on Lab** provides the setup, actions, inputs, and evidence. **Revision** summarizes important distinctions. **Quiz** tests whether you can reason through a new example.

Some older standalone lessons put the lab immediately after the Theory section. The learning method is the same even if the page has fewer tabs.

## Keep the test safe and the evidence accurate

Use a test org and disposable users, groups, rules, integrations, and directory objects. Follow the lab prerequisites before trying a feature that needs an agent, external app, paid entitlement, or different admin role. A Bookmark App can prove app assignment and a visible tile, but cannot prove provisioning to a separate service.

When you finish a lesson, you should be able to explain **what happened**, **why it happened**, **what would change if you adjusted one input**, and **where you would verify that result**.

[Begin with Module 1 · Manage Users](modules/manage-users.md){ .md-button .md-button--primary }
