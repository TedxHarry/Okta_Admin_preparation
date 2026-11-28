# Boot camp primer · Understand groups and access flow

This is the starting point for [Module 2 · Manage Groups](../manage-groups.md). Learn how a group changes access before working with group rules, imported directories, or Group Push. You do not need a provisioning connector for the core labs.

=== "Theory"

    ## What you will learn

    By the end of this lesson, you should be able to explain **what a group is**, **why an app assignment and a group membership are separate**, **who owns a membership**, and **why Group Push is different from giving someone access to an app**. You will also predict what happens when a person joins or leaves a group and prove your answer in a test org.

    **Prerequisites:** A disposable Okta Identity Engine org, permission to view and create groups, permission to assign a safe test app, and two non-admin test users. A connected Active Directory (AD) domain or provisioning-enabled app is **optional** and only needed for the advanced exercises.

    ## Start with the problem that groups solve

    A company has 100 Sales employees. Each needs access to the same application. Assigning the application 100 times is difficult to maintain: every joiner, transfer, or leaver creates another individual change.

    Create a group named `Sales`, add those employees, and assign the application to the group. Now membership can drive access. When a new employee joins the group, they become eligible for that group-based app assignment. If you remove an employee from the group, that particular assignment path ends.

    That last result has a condition: **an employee may still have the application through another group or a direct assignment**. An administrator must inspect all assignment paths before declaring access removed.

    Groups can represent departments, project teams, job functions, or a particular resource. A group's **name** describes a population or purpose; its **membership** defines who belongs; its **assignments** or policy references determine what that membership affects. The group alone does not grant every permission inside a downstream application.

    [Okta · Groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-groups.htm) · [Okta · Assign a single app to groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-app-group.htm)

    ## Build the mental model: five separate things

    | Object or operation | Question it answers | Example evidence |
    | --- | --- | --- |
    | **User** | Who is the person in Okta? | `Directory → People` |
    | **Group membership** | Which groups contain that person? | `Directory → Groups → group → People` |
    | **Application assignment** | Which group or direct grant gives the person the app? | `Applications and Resources → Applications → app → Assignments` |
    | **Provisioning** | Did Okta create or update an account in the receiving app? | Provisioning history and the target application's account list |
    | **Target authorization** | Which group, role, or permission does the account have inside the app? | The receiving app's groups, roles, and resource permissions |

    A successful **assignment** is not proof that a target account was created. A successful **provisioning operation** is not proof that the person can sign in. A successful **sign-in** does not guarantee the correct role inside the receiving app. Each layer has its own evidence.

    ### Follow one employee through the flow

    1. **Start with the user.** Confirm the employee has the intended Okta user record.
    2. **Add the user to a group.** Someone or something controls this membership: an Okta admin, a group rule, AD, LDAP, or an application import.
    3. **Find the app assignment.** Okta evaluates the employee's direct and group-based assignment paths for that app.
    4. **Provision if configured.** If the integration supports and has enabled provisioning, Okta can create or update the receiving account. A Bookmark App illustrates assignment but does not provision a downstream account.
    5. **Evaluate sign-in.** The relevant sign-in policy can allow, challenge, or deny the attempt.
    6. **Check in-app permissions.** The receiving app may require a separate group, role, or resource permission.

    **Reason through a transfer:** A person belongs to `Sales` and `All-Employees`. The CRM app is assigned only to Sales; the intranet app is assigned to All-Employees. If the employee leaves Sales but remains in All-Employees, the CRM group-based grant ends while the intranet grant remains. Whether a provisioned CRM account is deactivated depends on the integration settings and any other surviving assignment path.

    ## Where does a group's membership come from?

    | Source type | Typical membership authority | First investigation |
    | --- | --- | --- |
    | Native Okta group | An admin in Okta or an Okta group rule | Group's People list, rules, and administrator permissions |
    | Active Directory group | AD; verify whether supported bidirectional group management is configured | AD group, scope, import, and Okta group's source |
    | LDAP group | Connected LDAP directory | LDAP group and connector import configuration |
    | Application group | Connected application, except where an explicit linking workflow changes authority | Target group, integration import, and linking state |

    Do not assume that every group visible in `Directory → Groups` can be edited there. **Source** tells you where a group came from; **membership authority** tells you where the membership change belongs; **your admin role** determines whether you are permitted to make it.

    ### Why nested groups look different in Okta

    Suppose AD contains:

    ~~~text
    IT (parent group)
      └── Developers (child group)
            └── User A
    ~~~

    In AD, User A belongs directly to Developers and reaches IT through the nesting. Okta does **not** maintain a parent-group-containing-child-group relationship. With a supported import of the parent, child, and user memberships, Okta represents the effective result as **User A in Developers** and **User A in IT**. The hierarchy itself remains in AD.

    Import scope matters: if a directory group or user is outside configured import scope, do not assume the effective membership will appear. Verify the source groups, user, and the exact Okta records.

    [Okta · Manage groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-groups-main.htm) · [Okta · Group source types](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-types.htm) · [Okta · Import AD groups](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-import-groups.htm)

    ## App assignment, Group Push, and Group Linking are different jobs

    Consider a Sales team using an external application. There are two possible requirements:

    - **Requirement A:** Give each Sales employee an account and an application assignment.
    - **Requirement B:** Maintain a Sales group **inside** that application so its own permissions can use that membership.

    These are separate operations.

    | Need | Choose | What changes |
    | --- | --- | --- |
    | Give employees an application | **Group-based app assignment** | Okta assignment; downstream accounts when provisioning is supported and enabled |
    | Create a new application-side group and maintain its members | **Group Push** | Target group and its memberships |
    | Use a group that already exists in a supported target app | **Group Linking** | Link an Okta group to that existing target group and maintain its membership |
    | Read supported groups *from* an app into Okta | **Group Import** | Imported group records and memberships in Okta |

    **Use separate Okta groups for app assignment and Group Push to the same application.** Okta does not support using one group for both operations. For example, use `LAB-Sales-App-Access` to assign the application and `LAB-Sales-Push` to manage its target group.

    The Group Push membership path depends on the application account already existing. Before pushing members, confirm those users are **assigned and provisioned** in the target app. An inactive Okta user is not pushed. Check the specific integration's supported operations and API permissions before starting.

    ### Two examples to choose from

    **Target group does not exist:** Select a new, dedicated Okta push group and use Group Push to create the target group in a connector that supports it.

    **Target group already exists:** If that integration supports Group Linking, refresh its app groups and link the Okta push group to the existing target group. Avoid creating a duplicate group with the same name.

    Removing access also has an order: first remove the member from the Okta push group and verify target membership removal; then remove their app assignment, if no other access path should remain. Removing the app assignment first can leave stale target-side group membership.

    [Okta · App assignments and Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/app-assignments-group-push.htm) · [Okta · Group Push prerequisites](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-prerequisites.htm) · [Okta · Group Push operations](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-group-push-operations.htm)

    ## Why a search for part of a group name might fail

    Open `Directory → Groups`. The ordinary search is a **prefix** search: the text must appear at the **start** of a group name.

    | Group name | Search `Sales` | Search `Pre` |
    | --- | --- | --- |
    | `Sales` | Match | No |
    | `Sales-Team` | Match | No |
    | `PreSales` | No | Match |
    | `Global-Sales` | No | No |

    In **Advanced search**, a **Contains** operator may be available for `groupName` and `groupDescription`, with a search term of at least three characters. Use the group-source filter and the exact group ID when different systems provide similarly named groups.

    [Okta · Groups](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-groups.htm) · [Okta · Manually assign people to a group](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-group-people.htm)

    ## Troubleshoot from the symptom, not from a guess

    | What happened? | First checks | What evidence settles it? |
    | --- | --- | --- |
    | User appears in a group but cannot see an app | Exact app assignment, other groups, direct assignment, tile visibility | App Assignments and user's current assignment |
    | User has app assignment but target account is missing | Provisioning enabled, connector error, app account state | Provisioning result and receiving app account |
    | User can open app but lacks an app role | Target group, push mapping, in-app role assignments | Target member/role record |
    | Group Push created a target group without all members | Each missing user's Okta status, assignment, and provisioned target account | Target group list and Push Groups error/status |
    | Imported group member is missing | Import scope, last sync, authoritative source membership | Source directory/app and exact imported group |
    | Group search returns no result | Prefix search, source filter, Advanced Search | Correct group ID/source and chosen search operator |

    The right question is not merely *“Is the user in a group?”* Ask which group, which source owns it, which app assignment is active, and which receiving-system evidence proves the outcome.

=== "Hands-on Lab"

    ## Lab setup: two users, two groups, and one safe app

    **Goal:** Predict access from membership changes and verify each result. This core lab needs no external provisioning-enabled connector.

    **You need:** An Okta Identity Engine test org, an administrator who can create groups and assign apps, two active non-admin test users, and an unused Bookmark App or permission to create one. Use test users only. Record their exact usernames as `User A` and `User B` in your lab notes.

    | Lab object | Purpose | Created here? |
    | --- | --- | --- |
    | `LAB-BOOT-Sales` | First source of app access | Yes |
    | `LAB-BOOT-Shared` | Second, overlapping source of app access | Yes |
    | `LAB-BOOT-Portal` | Safe test Bookmark App | Yes, if none exists |
    | User A | Member of Sales only | Reuse existing non-admin test user |
    | User B | Member of both groups | Reuse existing non-admin test user |

    ### Task 1: Create and inspect groups

    1. Open **Directory → Groups → Add Group**.
    2. Create `LAB-BOOT-Sales` with description `Boot camp first app-assignment path`.
    3. Create `LAB-BOOT-Shared` with description `Boot camp second app-assignment path`.
    4. Open Sales, choose **Assign people**, find User A and User B, assign both, and finish.
    5. Open Shared and assign **User B only**.
    6. Verify the membership in each group's **People** list and each user's **Groups** view. Record the source and exact group ID.

    **Expected state:** Sales contains A and B; Shared contains B only. There is no new application assignment yet.

    ### Task 2: Predict search results

    1. Search for `LAB-BOOT` in **Directory → Groups**. Both groups should appear.
    2. Search for `Sales` in the ordinary group search. Neither lab group starts with that text, so neither is a prefix match.
    3. If available, open **Advanced search**, choose **Group name → Contains**, and search for `Sales`. The Sales lab group should match.
    4. Clear any saved filters before continuing.

    ### Task 3: Assign the application through both groups

    1. Open **Applications and Resources → Applications**. Add a safe **Bookmark App** if needed, with label `LAB-BOOT-Portal` and URL `https://example.com/`.
    2. Open that app's **Assignments** tab, then **Assign → Assign to Groups**.
    3. Assign `LAB-BOOT-Sales` and `LAB-BOOT-Shared`. Finish the assignment dialog for each.
    4. Check the app's **Groups** and **People** assignment views. Confirm both User A and User B are assigned.
    5. Optionally sign in as each user in a separate test-user session and inspect the dashboard tile. A Bookmark App does **not** provision a receiving user account.

    **Prediction:** If you remove User A from Sales, User A should lose this app assignment. If you remove User B from Sales, User B should **retain** it through Shared.

    ### Task 4: Change membership and prove the prediction

    1. Remove User A from `LAB-BOOT-Sales`. Verify A belongs to neither assignment group and check the app's **People** assignments again.
    2. Remove User B from `LAB-BOOT-Sales`. Verify B still belongs to `LAB-BOOT-Shared` and still receives the app assignment.
    3. Remove User B from Shared. Verify the last group-based assignment path is gone.
    4. In **Reports → System Log**, narrow to the lab time and look for `group.user_membership.remove` events. Compare event user and group IDs with the current group records.

    If another group or a direct assignment already grants the same app, that surviving path changes the expected result. Inspect it rather than treating the lab as failed.

    ### Record evidence

    | Checkpoint | User A | User B |
    | --- | --- | --- |
    | After Task 1 | Sales only | Sales and Shared |
    | After Task 3 | App assigned | App assigned |
    | After removing both from Sales | App no longer assigned through either lab group | Still assigned through Shared |
    | After also removing B from Shared | No lab group assignment | No lab group assignment |

    ### Optional connector exercise: Group Push or Group Linking

    Run this only if you administer a **disposable, supported provisioning-enabled target application**. If not, read the decision table in Theory and continue to [Lesson 8](08-push-groups-and-link-an-existing-target-group.md) for the full connector-specific lab.

    1. Confirm the app supports provisioning and Group Push; check Group Linking separately.
    2. Create **two new** Okta groups: one for assigning the app and one for pushing target membership. Do **not** reuse the same group for both.
    3. Assign and provision your test user through the app-assignment group. Verify the account exists downstream.
    4. If the target group is **new**, use Group Push. If it **already exists** and linking is supported, use Group Linking.
    5. Verify the target group's ID and member list in the receiving app.
    6. Remove the user from the push group; verify membership removal before unassigning or deactivating the account.

    **Without a supported connector you have not tested Group Push.** A Bookmark App can verify Okta assignment behavior only.

    ### Reset the lab

    Unassign `LAB-BOOT-Portal` from both lab groups, confirm users have no lab-granted assignment, and remove the disposable Bookmark App if you created it for this lab. Remove test memberships, then delete `LAB-BOOT-Sales` and `LAB-BOOT-Shared`. For the optional connector exercise, verify and clean up target memberships **before** removing app assignments or deleting test objects.

=== "Revision"

    ## Which feature solves which problem?

    | You need to… | Start with… | Prove it by… |
    | --- | --- | --- |
    | Give a user an app via a group | Group-based app assignment | App's Assignments and user's assignment path |
    | Create a group in the target app | Group Push | Target group and push status |
    | Reuse an existing target group | Group Linking, if supported | Target group ID and linked mapping |
    | Read membership from AD or an app | Group import | Source ownership, import result, Okta group membership |
    | Find `Finance Access` by typing `Access` | Advanced Search → Contains, if available | Exact group record and source |

    ## Common mistakes to catch

    - Confusing membership in Okta with app assignment or a target permission.
    - Assuming removing one group removes an app that another group still assigns.
    - Treating an imported AD nested group hierarchy as nested Okta groups.
    - Using the **same** Okta group for app assignment and Group Push.
    - Trying Group Push before the app accounts are assigned and provisioned.
    - Assuming ordinary group search matches any part of a name.

    ## Mastery checkpoint

    - [ ] I can explain, without notes, the difference between group membership, app assignment, provisioning, and in-app authorization.
    - [ ] I can predict the result of removing one membership when two groups assign the same app.
    - [ ] I can identify the group source and where membership should be changed.
    - [ ] I can explain why imported nested AD memberships appear flat in Okta.
    - [ ] I can choose between Group Push and Group Linking without confusing either with app assignment.
    - [ ] I can show the evidence for the core lab, including group memberships, app assignments, and membership events.

    **Next:** [Lesson 1 · Identify the group and its owner](01-identify-the-group-and-its-owner.md) → [Lesson 2 · Create a group and manage membership](02-create-a-group-and-manage-membership.md).

=== "Quiz"

    Work through the cases before revealing the answers. Select an option and use **Check answer** for feedback.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. An employee belongs to Sales, but Sales is not assigned the CRM app. What is certain? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-1" value="A"> <span>A. The employee must see CRM on the dashboard</span></label>
    <label><input type="radio" name="bootcamp-quiz-1" value="B" data-correct> <span>B. Sales membership alone does not grant CRM</span></label>
    <label><input type="radio" name="bootcamp-quiz-1" value="C"> <span>C. A CRM account has been provisioned</span></label>
    <label><input type="radio" name="bootcamp-quiz-1" value="D"> <span>D. Group Push will grant CRM access</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Membership and app assignment are separate records. Look for another group or direct grant before making a statement about the employee's total access.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. East and West both assign the same app. User B belongs to both. User B leaves East. What should you expect? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-2" value="A"> <span>A. The app always disappears</span></label>
    <label><input type="radio" name="bootcamp-quiz-2" value="B" data-correct> <span>B. The app remains assigned through West</span></label>
    <label><input type="radio" name="bootcamp-quiz-2" value="C"> <span>C. Okta deletes both groups</span></label>
    <label><input type="radio" name="bootcamp-quiz-2" value="D"> <span>D. Group Push automatically creates a new account</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Removing one of two surviving group-based assignment paths does not remove the other path. Check the app's Assignments view.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. AD nests Developers inside IT. Both groups and their effective memberships are imported into Okta. What does Okta retain? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-3" value="A"> <span>A. Developers as a nested child group inside IT</span></label>
    <label><input type="radio" name="bootcamp-quiz-3" value="B" data-correct> <span>B. Users as members of each applicable imported group</span></label>
    <label><input type="radio" name="bootcamp-quiz-3" value="C"> <span>C. No membership information</span></label>
    <label><input type="radio" name="bootcamp-quiz-3" value="D"> <span>D. Only the parent group</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Okta represents effective imported user memberships as flat relationships, subject to supported group scope and import configuration. The nesting remains in AD.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>4. A Finance group already exists in a supported target application. You need to manage that exact group's memberships from Okta. Which feature fits? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-4" value="A"> <span>A. Create another Finance group with Group Push</span></label>
    <label><input type="radio" name="bootcamp-quiz-4" value="B" data-correct> <span>B. Group Linking</span></label>
    <label><input type="radio" name="bootcamp-quiz-4" value="C"> <span>C. Group Rules only</span></label>
    <label><input type="radio" name="bootcamp-quiz-4" value="D"> <span>D. Ordinary group search</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Linking uses an existing target group where the connector supports it; Group Push can create a new target group instead.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>5. You search for "Sales" in the ordinary group search. Which name is a prefix match? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-5" value="A"> <span>A. Global-Sales</span></label>
    <label><input type="radio" name="bootcamp-quiz-5" value="B" data-correct> <span>B. Sales-East</span></label>
    <label><input type="radio" name="bootcamp-quiz-5" value="C"> <span>C. PreSales</span></label>
    <label><input type="radio" name="bootcamp-quiz-5" value="D"> <span>D. Finance-Sales</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Ordinary search matches the start of a group name. Advanced Search may provide Contains for a middle fragment.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>6. Group Push creates the target group but a member is missing. What should you investigate first? <small>(Choose one)</small></legend>
    <label><input type="radio" name="bootcamp-quiz-6" value="A"> <span>A. Whether the member has an Okta admin role</span></label>
    <label><input type="radio" name="bootcamp-quiz-6" value="B" data-correct> <span>B. Whether the member is active, assigned, and provisioned to the target app</span></label>
    <label><input type="radio" name="bootcamp-quiz-6" value="C"> <span>C. Whether ordinary search matches the last word of the group</span></label>
    <label><input type="radio" name="bootcamp-quiz-6" value="D"> <span>D. Whether the same group was used as a nested child in Okta</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer"><summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Group Push expects the user to be active and already assigned and provisioned. Verify the app account, then investigate the push error and target membership.</p>
    </details>
    </fieldset>
    </div>

    ## Independent case: the missing CRM role

    A user is in the Sales Okta group. The CRM app appears on their dashboard and sign-in succeeds, but the account has no Sales role.

    **Explain three distinct checks:** (1) the Okta app assignment, (2) the target account and group membership, and (3) the CRM's own role mapping. Where would Group Push be relevant, and what would it *not* prove?

    <details class="revision-answer">
    <summary>Show worked answer</summary>
    <p>First verify which group or direct assignment gives the user the CRM app. Next check the receiving account, its identifier, and whether a separately configured Group Push mapping placed that account in the target Sales group. Finally confirm that the CRM uses that group to grant the expected role. Group Push can manage membership in a supported target app; it does not itself prove how CRM maps that membership to a role.</p>
    </details>
