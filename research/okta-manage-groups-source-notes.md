# Okta Manage Groups: Documentation Reference Notes

**Source:** Okta Identity Engine online help  
**Reviewed:** November 28, 2026  
**Scope:** User management → Manage groups, all 17 directly listed topics, and the 17 child topics under group prioritization, group rules, Group Push, and Group Linking. Selected adjacent references are also included.  
**Format:** Original paraphrased study notes with direct links to Okta's documentation, not a verbatim copy of the documentation.

**Main navigation:** [User management](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-main.htm) → [Manage groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-groups-main.htm)

## 1. Key mental model

A group gathers users for shared treatment. An **app assignment group** determines who receives an application's assignment (and, with supported provisioning configured, who may get an account). A **Group Push group** manages a downstream group and its memberships. **Group Linking** takes control of a group that already exists in a supported downstream app. **Group Rules** calculate membership from profile data, group conditions, or both. **Group Prioritization** decides which group-provided app attributes win when multiple app assignments overlap.

The distinction between assignment and Group Push is essential: Okta does **not** support using the same Okta group for both functions for a given app. Users must be assigned and provisioned to an app before their memberships can be pushed to it.

### Concept flow

1. User is created or imported into Okta.
2. User becomes a member of one or more Okta-visible groups, manually, by rule, or by an upstream system.
3. Group-based app assignments make the app available and may initiate provisioning, depending on the integration's settings.
4. App sign-on policies evaluate access conditions and requirements separately from assignment.
5. If the app supports Group Push, a separate push group manages membership in an application-side group.
6. When the application group already exists, Group Linking may attach the Okta push group to that existing group.

## 2. Direct Manage Groups topics (17)

### 2.1 [Groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-groups.htm)

- Use groups to manage shared application/resource access instead of individual assignments. Examples: departments, teams, or employment categories.
- Regular Groups-page search matches **prefixes** of names. Searching `Sales` finds `Sales-Team`, but not `PreSales`.
- App sign-on policies can allow/deny access and require MFA based on groups. Being assigned to an app does not override applicable sign-on policy checks.
- Okta supports group use across connected directories and apps. Its default special group `Okta Administrators` is for admin-related sign-on policies, not ordinary app assignment; its member count is hidden.
- Some SAML integrations can use group information in the SAML assertion at sign-in time for just-in-time group management, if the target supports it. This is a different integration mechanism from Group Push.
- Examples: provision accounts for group members, select Salesforce roles/profiles during assignment, and push imported AD groups into Box for folder access.

### 2.2 [Okta group source types](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-types.htm)

- **Native Okta groups:** Created in the Okta org. `Everyone` contains all users; `Okta Administrators` includes administrators and has special restrictions.
- **Active Directory groups:** Imported via the AD agent. Understand cross-domain/cross-forest limitations; domain-local cross-domain memberships aren't universally supported, and universal security group scenarios have trust constraints.
- **LDAP groups:** Imported through the LDAP agent.
- **Application groups:** Imported from supported app integrations/APIs (examples listed by Okta include Box, Google Workspace, Jira, Microsoft 365, and Workday).
- Ask **where membership originates** before trying to edit a group. Imported application group memberships are managed at their source.

### 2.3 [Create a group](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-groups-create.htm)

- Admin Console → Directory → Groups → Add Group → provide name, optional description → Save.
- Lab: Create `LAB-Sales`, explain its purpose in the description, then verify it appears in search.

### 2.4 [About group duplication in Microsoft Office 365](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-duplication-365.htm)

- A group may reach Okta from multiple paths when different AD forests, Microsoft DirSync/Entra synchronization, and an Okta Microsoft 365 provisioning integration coexist.
- Lab/theory: Draw the data paths and identify the same underlying directory group being represented from separate import sources. Avoid assuming a duplicate name proves an identical group object.

### 2.5 [View group members](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-view-group-members.htm)

- Directory → Groups → select a group to inspect its members.
- Advanced Search supports filters such as Starts with, Equals and, for supported fields, Contains. For group search, Contains applies to `groupName` and `groupDescription` with at least three characters.
- Group-membership counts are refreshed periodically (the docs note two hours), so the displayed count can lag. Counts above one million may show `1M+` until an exact count is requested.
- Lab: Compare standard prefix search with Advanced Search → Contains.

### 2.6 [Manually assign people to a group](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-group-people.htm)

- Open the group → Assign people → find the user by name/email/login → Assign → Done.
- User advanced search has its own supported Contains attributes and a three-character minimum.
- In organizations using Govern Okta admin roles, a particular bundle-related administrative role change may occur when a user is assigned to a group carrying an already bundled admin role. Treat this as an advanced security caveat.

### 2.7 [Remove people from a group](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-remove-group-people.htm)

- Locate the group and remove an individual member, or use the relevant administrative option to remove all group members.
- Verify what application assignments or policies depended on the membership. Removing membership doesn't guarantee loss of application access if another direct or group assignment remains.

### 2.8 [Enable group import from provisioning-enabled apps](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-import-groups-app-provisioning.htm)

- For supported provisioning-enabled apps, use Applications → app → Provisioning → Integration → Import Groups.
- The documentation says group import is normally enabled by default. Membership of an app-imported group cannot be directly edited from Okta.
- Import notifications can summarize users/groups that were discovered or changed.

### 2.9 [Review group imports](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-review-group-imports.htm)

- After provisioning/group import runs, inspect Directory → Groups to see what arrived.
- Learn to separate source-owned imported groups from native Okta-managed groups.

### 2.10 [View and edit Okta group attributes](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-view-edit-group-attributes.htm)

- Directory → Groups → select an Okta group → Profile → Edit its attributes.
- With the relevant Okta Identity Governance capabilities, additional group display attributes support access request/certification experiences.
- Lab: Change a test group's description and confirm it appears on the profile.

### 2.11 [Remove groups imported from provisioning-enabled apps](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-delete-groups-provisioning-apps.htm)

- In the app's Provisioning → Integration settings, disabling Import Groups causes imported application groups to be removed from Okta during a subsequent scheduled or manual import.
- Some dependencies, such as group policies, mappings, or app assignments, can block disabling import. Do not treat this as a harmless delete operation.

### 2.12 [Assign a single app to groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-app-group.htm)

- Applications → select app → Assignments → Assign to Groups → select group and any required app-specific fields.
- App assignment may also be governed by entitlement policies when Okta Identity Governance is enabled for that app.
- **Do not use the same group for app assignment and Group Push** to the same app.

### 2.13 [Assign multiple apps to a group](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-multiple-app-group.htm)

- Directory → Groups → choose group → Manage Apps → assign relevant apps.
- Contrast two workflows: starting from an app to assign multiple groups, and starting from a group to assign multiple apps.

### 2.14 [Manage group prioritization](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-prioritization-main.htm)

- See three child pages in Section 3. Priority matters when a person belongs to multiple groups assigned to the same app and those groups specify different app attribute values.

### 2.15 [Manage group rules](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-rules-main.htm)

- See six child pages in Section 4. Rules calculate group membership from user profile attributes and/or group conditions.

### 2.16 [Manage Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-main.htm)

- See six child pages in Section 5. Group Push creates/manages groups inside supported downstream apps and has specific provisioning prerequisites.

### 2.17 [Manage Group Linking](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-enhanced-group-push-main.htm)

- See two child pages in Section 6. Linking lets Okta manage the membership of an already-existing group in a supported app.

## 3. Group prioritization: all three child pages

### 3.1 [Prioritize application groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-prioritize-app-group.htm)

- Consider a user assigned Salesforce through two groups, each defining a Profile and Role. The group ordering can determine which values the user receives.
- In the app's Assignments → Groups view, admins can reorder priority.
- Lab: Assign conflicting test attributes through two groups and inspect the actual result before/after priority changes.

### 3.2 [Assign attribute group priority](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-app-group-priority.htm)

- Group-priority options are configured on eligible app profile attributes in Profile Editor.
- **Use Group Priority** favors the values from the preferred group; **Combine values across groups** merges values from multiple groups where supported.
- Okta documents restrictions on eligible array types (string/number/integer), user-personal scope, and unsupported object arrays.

### 3.3 [Group prioritization use case](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-combine-values-use.htm)

- An Office 365 licensing example contrasts taking licenses from the highest-priority group with combining licenses across multiple groups.
- Lab: Explain why a user who belongs to both Engineering and Sales may receive one set or a combined set depending on the attribute option.

## 4. Group rules: all six child pages

### 4.1 [Group rules](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-group-rules.htm)

- Rules automate group assignments based on attribute values, group membership, or combined conditions, allowing attribute-driven access management.
- Examples: assign everyone with `department=Sales` to an Okta Sales group; map multiple AD groups to an Okta group; choose groups based on Workday-sourced cost centers.
- Documented guardrails: max 2,000 group rules per org; can't rule-assign users to admin groups; basic rules accept string attributes; admin-privileged target groups are restricted; editing permissions are limited.

### 4.2 [Group rules best practices](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-rules-best.htm)

- Avoid duplicative rules that evaluate the same condition and create unintended memberships.
- Avoid cascading rules, where a second rule depends on a group populated by a first rule, as this causes performance and evaluation issues.
- Preview rules on test users before activation. Rules take effect org-wide when activated.
- Review import safeguards and whether a rule change could cause unexpected loss of app assignment without triggering an import safeguard.

### 4.3 [Manual group user management](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-users-manually.htm)

- A manually added member can become rule-managed when the user later matches a rule targeting that group.
- If an admin manually removes a user whom a rule manages, Okta adds the user to that rule's exception list rather than continually re-adding the user.
- Bulk membership changes may run asynchronously and temporarily disable controls while processing.

### 4.4 [Create group rules](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-create-group-rules.htm)

- Directory → Groups → Rules → Add Rule. Supply a name, conditions, destination group(s), and optional exclusions.
- Basic conditions cover easier string-based cases. Okta Expression Language (OEL) handles more complex Boolean conditions with allowed attributes/functions.
- Upstream AD/Workday attributes must first be mapped into the Okta user profile if a rule will test them.
- Rules start **Inactive** after creation. Activate only after testing. A rule can target at most 100 groups and exclude at most 100 users, per the reviewed documentation.
- By default, group rules evaluate active users rather than moving pending/inactive users. See the source for status-specific expression behavior.
- Example lab: `user.department == "Sales"` → `LAB-Sales`. Change the department, verify the membership outcome, then test an exclusion.

### 4.5 [Verify group membership changes](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-verify-group-membership.htm)

- Inspect the group's People count and the member list, and confirm whether each user was added by a rule or manually.
- Counts can lag, and counts resulting from rule changes may not be available until processing completes.

### 4.6 [Edit group rules](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-edit-group-rules.htm)

- **Only inactive rules can be edited.** Deactivate the rule, edit its conditions/exclusions/target groups, save, and reactivate.
- Lab: Activate a rule, try to edit, then deactivate and make a controlled change.

## 5. Group Push: all six child pages

### 5.1 [Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-group-push.htm)

- Pushes Okta groups and memberships to supported apps. It does not create the source group in Okta.
- Okta is the membership authority for a pushed group. Direct target-side membership changes can cause mismatch/sync problems.
- Two selection methods: **by name** (choose particular groups) and **by rule** (match group names/descriptions). Group Push by rule is not supported for AD integrations.
- Special AD import/reconciliation behavior is discussed in the source; do not assume it works identically to SaaS group push.

### 5.2 [Group Push prerequisites](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-prerequisites.htm)

- Confirm the app supports Group Push, provisioning is enabled, API access is enabled, and users have been assigned and **provisioned** into the target app.
- An identical existing target-side group name generally blocks creation unless Group Linking is supported.
- AD group creation requires the proper service-account permissions. Inactive Okta users are not pushed; the documented remediation involves reactivation and repushing.

### 5.3 [Enable Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-enable-group-push.htm)

- Applications → select app → Push Groups → choose groups by name or matching rule → configure whether to push memberships immediately.
- Review what **Deactivate group push**, **Unlink pushed group**, and **Push Now** mean before using them. Unlinking may leave or delete a target group depending on the selected action.
- `Push Now` generally resynchronizes memberships, but the documentation calls out different Active Directory behavior.

### 5.4 [Group Push operations](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-operations.htm)

- Know four operations: create a new downstream group; link an existing downstream group; unlink/delete a target group; unlink while leaving a target group in place.
- Lab: For each operation, predict which group survives in Okta and the connected app. Verify in a disposable test setup before deletion.

### 5.5 [App assignments and Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm)

- **App assignment group:** gives users the application (and triggers provisioning when configured).
- **Push group:** controls membership of a group inside the target application.
- Use **two different Okta groups** for the same target app: one for assignment, one for push.
- For orderly offboarding, remove a user from the push group and allow target membership to update before removing the user from the app-assignment group. Reversing the order can leave orphaned group membership in the target.

### 5.6 [Troubleshooting Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-troubleshoot.htm)

- Inspect Push Groups → Errors and the status detail; correct prerequisites and retry failed group pushes.
- If the target group exists but members are missing, check application assignments, target account existence, inactive status, and whether separate assignment/push groups are configured.
- Handles cases such as a target group deleted outside Okta, duplicate group-name conflicts, and mistakes from using one group for app assignment and Group Push.

## 6. Group Linking: both child pages

### 6.1 [Configure Group Linking](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-configure-enhanced-group-push.htm)

- The application must support Group Linking and have provisioning enabled. Check the app's integration capabilities.
- Applications → select app → Push Groups → Refresh App Groups → Push Groups → locate Okta group → choose **Link Group** to an existing app group.
- A linked, formerly imported app-side group is hidden from the ordinary Directory → Groups listing while linked and can reappear after unlinking.
- The UI also supports **Create Group** when a new downstream group is wanted.

### 6.2 [Configure Group Linking to delete application groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-enhanced-group-push-delete.htm)

- An advanced, destructive workflow: create an Okta group, link it to an existing downstream group, then delete the appropriate linked group to trigger downstream group removal.
- Teach as a safety/troubleshooting topic; run only in a disposable lab because it can delete a real application group.

## 7. Selected adjacent references (outside the 34-topic hierarchy)

- [Update group profile attributes for Okta Identity Governance](https://help.okta.com/oie/en-us/content/topics/identity-governance/update-default-group-profile-ar.htm): group names/descriptions shown to access requesters, approvers, and certifiers, with feature-specific restrictions.
- [Import safeguards](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-import-safeguard.htm): import-stop thresholds can protect against large unexpected unassignments, but group-rule-induced membership changes are a special case that may not trigger safeguards.
- [Okta service account permissions](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-about-service-account.htm): an AD push needs appropriate rights for its operation; avoid granting excessive privileges when narrower rights suffice.
- [Govern Okta admin roles](https://help.okta.com/oie/en-us/content/topics/security/governance-admin-roles/govern-admin-roles.htm): relevant to the group-assignment warning about admin role bundles.
- [Okta Expression Language developer docs](https://developer.okta.com/docs/reference/okta-expression-language/): use for exact expression syntax and supported functions when building advanced rules.

## 8. Suggested boot camp lesson sequence

| Lesson | Topic | Practical lab | Proficiency check |
|---|---|---|---|
| 1 | Why groups exist and group source types | Create groups, inspect `Everyone`, classify sources | Explain which system owns membership |
| 2 | Find, inspect, edit, and manually manage groups | Search, add/remove test users, change description | Prefix search versus advanced Contains |
| 3 | Group-based app access | Assign test app to a group | Explain assignment vs authentication vs provisioning |
| 4 | Nested groups and imported groups | Explore AD import data (if lab available) | Predict flattened memberships |
| 5 | Group import and duplicate sources | Enable/review safe imports | Diagnose duplicate source paths and imported-group ownership |
| 6 | Group rules (basics) | Create basic department-driven rule | Predict who joins/leaves after profile change |
| 7 | Group rules (advanced) | OEL conditions, exceptions, activate/deactivate/edit | Explain why rule may not evaluate as expected |
| 8 | Group prioritization | Assign conflicting profiles/licenses | Use Group Priority versus Combine values |
| 9 | App assignment versus Group Push | Separate assignment/push groups | Explain why both groups are needed |
| 10 | Group Push operations | Create downstream group, push members | Diagnose missing members and errors |
| 11 | Group Linking | Link to disposable existing downstream group | Explain link vs create, and ownership |
| 12 | Security and advanced caveats | Sign-on policy examples, admin group, JIT group claims | Separate app eligibility, sign-on enforcement, and downstream authorization |
| 13 | End-to-end capstone | User → group rule → app assignment → provisioning → push | Troubleshoot each stage independently |

## 9. High-priority certification and operations distinctions

1. **App assignment vs Group Push:** two different functions; separate groups for the same target app.
2. **Group Linking vs pushing new group:** link existing app groups only if the integration supports it.
3. **Imported group vs native Okta group:** check who owns membership before editing.
4. **Nested AD group vs native Okta group:** Okta flattens imported nested memberships rather than storing groups inside other groups.
5. **Group rule vs Group Push by rule:** former chooses *users for Okta groups*, latter chooses *Okta groups to push* by a name/description matching rule.
6. **Basic group-rule condition vs OEL:** string-focused basics versus more complex Boolean expressions.
7. **Priority vs combined attributes:** single preferred group versus merging supported attribute values.
8. **Group membership vs app sign-on policy:** having an assignment does not guarantee a sign-in is permitted.
9. **Unassigning app vs removing pushed-group membership:** sequence matters when a user leaves an application.
10. **Standard search vs Advanced Search:** prefix matching in standard search; supported Contains filters in advanced search.

## 10. Scope and verification note

This digest covers the **17 top-level Manage Groups links** and all **17 child-topic links** published under the four expandable sections at the time of review. It also includes the parent Manage Groups page, the User management parent, and a few relevant cross-references. It does **not** recursively capture every external link throughout all of Okta documentation or every application's integration-specific provisioning guide. Capabilities vary by integration, product subscription, org settings, and rollout state; verify in the target tenant before doing a production lab.