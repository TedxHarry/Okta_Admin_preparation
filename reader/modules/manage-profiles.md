# Module 3 · Manage Profiles

Read the profiles Okta stores, define the attributes each user type needs, and trace a field from its source to an app account or sign-in claim.

[Start the end-to-end Manage Profiles project](manage-profiles/profile-data-project.md){ .md-button .md-button--primary }

[Standalone hands-on labs](manage-profiles/hands-on-labs.md) · [Source and lab plan](manage-profiles/source-and-lab-plan.md)

## Start with one field

Suppose an employee's Department is Finance in HR but Sales in Okta. Before making any change, find where each value lives and who is allowed to supply it.

**Follow the logic:** Source record → imported or linked account → source priority → inbound mapping → saved Okta user profile → outbound mapping → app user profile → optional target provisioning or sign-in claim.

**What to prove:** The identity link and the value at every stage. A mapping preview tells you what an expression produces; it does not, by itself, prove the receiving application was updated.

Begin with [Lesson 1](manage-profiles/01-read-the-three-profile-types.md), then practice one attribute through multiple stages instead of memorizing schema options.

## Lessons

1. [Read the three profile types](manage-profiles/01-read-the-three-profile-types.md)
2. [Design and validate user attributes](manage-profiles/02-design-and-validate-user-attributes.md)
3. [Manage Universal Directory user types](manage-profiles/03-manage-universal-directory-user-types.md)
4. [Manage group and integration schemas](manage-profiles/04-manage-group-and-integration-schemas.md)
5. [Build and verify inbound and outbound mappings](manage-profiles/05-build-and-verify-inbound-and-outbound-mappings.md)
6. [Transform values and manage usernames](manage-profiles/06-transform-values-and-manage-usernames.md)
7. [Configure profile sources and attribute priority](manage-profiles/07-configure-profile-sources-and-attribute-priority.md)
8. [Send and verify SAML attributes and WS-Federation claims](manage-profiles/08-send-and-verify-saml-attributes-and-ws-federation-claims.md)
9. [Troubleshoot profile changes end to end](manage-profiles/09-troubleshoot-profile-changes-end-to-end.md)
10. [Follow HR sourcing through app access](manage-profiles/10-follow-hr-sourcing-through-app-access.md)

## Capstone

[Verify profile changes from schema to app](manage-profiles/hands-on-labs.md#capstone) combines a contractor property mapping, an employee’s group-based SAML assignment, and a claim troubleshooting ticket.

[Okta · Manage profiles](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-user-profiles-main.htm) · [Exam coverage](../exam/coverage.md)
