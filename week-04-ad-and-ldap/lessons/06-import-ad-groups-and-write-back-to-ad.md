# Lesson 6 · Import AD groups and write data back to AD

=== "Theory"

    ## Start here: Which way is group data moving?

    An AD group imported into Okta is different from an Okta group pushed to AD. Import reads source-owned memberships; Group Push writes a group and its memberships through a supported target integration. User provisioning and attribute write-back are further separate operations.

    Imagine a group visible in Okta with an AD source. Adding someone manually to an unrelated native Okta group will not fix the AD membership. First identify the exact group, source, and intended direction of change.

    ### Follow the logical flow

    1. For import, select the relevant group and user OU scope in AD.
    2. Run the supported import and verify source-owned membership in Okta.
    3. For an outbound action, identify the Okta assignment or push group and enabled provisioning feature.
    4. Confirm the agent account's permissions for the requested AD write.
    5. Verify the exact resulting AD user, attribute, or group membership rather than only the Okta configuration.

    **Try to predict:** Where would you look if the next stage failed? Use the detailed sections below to check prerequisites, limits, and verification evidence.

    An **AD group** is a group object in the directory. When Okta imports it, the import brings an AD-sourced group and its resolved memberships into Okta. An **Okta group** created in Okta can receive direct memberships or members calculated by a group rule. Know which group you are looking at before changing membership.

    | Operation | Direction | What to verify |
    | --- | --- | --- |
    | Import an AD group | AD → Okta | Group OU, selected user OU, linked users, and imported membership. |
    | Use an imported group in a rule | AD membership → Okta rule → Okta group | Imported membership exists first, then the active rule matches and assigns its target. |
    | Assign an Okta provisioning group to the AD instance | Okta → AD user account | Group assignment includes the intended OU and the eligible user is assigned. Check **Create Users** and the resulting account. |
    | Update a mapped AD user attribute | Okta → AD user account | The integration can update users, the outbound mapping evaluates correctly, and the agent has write permission on the attribute. |
    | Group Push to AD | Okta → AD group | The push mapping targets the intended group and the directory shows the expected group and members. Okta is the source for the pushed membership. |

    Okta resolves AD nested group membership into user memberships. Okta groups themselves have users as members. During ordinary imports, a nested child group beyond the selected scope can leave the visible parent membership incomplete. Check user OU, group OU, direct versus nested membership, and import type before troubleshooting a rule.

    [Import AD groups](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-import-groups.htm) · [AD import scope and nesting](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-configure-import.htm) · [Group rules](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-group-rules.htm)

    ### Check group category, scope, and membership timing

    AD **security groups** can govern access in AD. **Distribution groups** are intended for distribution lists. **Global**, **Domain Local**, and **Universal** are AD scopes with different membership rules. Okta AD JIT imports security group memberships and does not synchronize distribution group membership. Use scheduled imports if you need supported distribution-group memberships. A child distribution group also does not confer membership in a parent security group through JIT.

    Cross-domain universal security groups have additional prerequisites. Check connected domains, domain trust and group ownership, the selected user and group OUs, and the **Universal Security Group Support** setting available with JIT. Okta documents an agent for each domain in the forest that contains a universal security group to synchronize. It also documents a boundary for domain-local groups containing members from multiple domains.

    [AD FAQ on universal groups and distribution groups](https://help.okta.com/oie/en-us/content/topics/directory/directory_faq_okta_and_ad_groups.htm) · [AD scope, membership and JIT settings](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-configure-import.htm)

    ## Make the direction explicit before enabling writes

    Under **Directory → Directory Integrations → AD instance → Provisioning → To App**, **Create Users** controls account creation in AD and **Update User Attributes** controls profile updates. In **Directory → Profile Editor**, review the **Okta User to AD** mapping for the field. An update also needs a linked receiving account and a service account with effective write permission. When AD both supplies a profile and receives writes, review both mappings and the field's source priority before enabling the update. Read the resulting field on the original directory account.

    Assign users through a provisioning group. Use a separate group for **Group Push**, which provisions the group object and membership to a supported target. Follow the [AD-specific Group Push instructions](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-push-group.htm) for its capabilities and permissions.

    [AD provisioning settings](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-configure-provisioning.htm) · [Service account permissions by operation](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-about-service-account.htm) · [Group Push](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-group-push.htm)

=== "Hands-on Lab"

    --8<-- "ad-lab-6.md"

=== "Revision"

    ### Cheat sheet

    | Topic | Remember |
    | --- | --- |
    | AD group | Verify source ownership and imported membership. |
    | Native Okta group | Verify rule or direct membership and app assignment. |
    | Group Push | Use a separate group and verify actual membership in AD. |

    ### Lesson completion checklist

    - [ ] Differentiate AD import, user provisioning, attribute write-back, and Group Push.
    - [ ] Explain why nested AD membership can appear flat in Okta.
    - [ ] Show the direction and evidence for one inbound and one outbound operation.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **A group sync is not a write-back test**

    A JIT user gets a security group but not a distribution group. A separate Okta-created AD user lands in the wrong OU. A receiver team is listed but missing an expected member.

    1. Which evidence is relevant to the distribution group?
    2. What drives destination placement for the provisioned user?
    3. Which records establish why the receiver's team is missing a member?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>AD JIT handles eligible security membership. Use the supported regular import path for relevant distribution membership and verify actual imported membership and scope.</li>
    <li>Check the assigned provisioning group&#x27;s Directory settings and exact target OU, alongside scoped runtime rights. A correctly mapped display name proves a separate attribute path.</li>
    <li>Check the applicable Okta push membership, linked target group and provisioning result. Verify actual downstream membership on the receiving account.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. Where would you check the intended destination OU for a new account provisioned from Okta to AD? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A"> <span>A. Inbound AD group import scope only</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B"> <span>B. The Okta enrollment policy</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C" data-correct> <span>C. The provisioning group&#x27;s directory target OU setting</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. The app sign-in rule priority</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>C.</strong> Object placement and attribute mappings address different parts of the create request.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. Which checks distinguish an AD group import issue from downstream push failure? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A" data-correct> <span>A. Imported and rule-managed memberships in Okta</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B" data-correct> <span>B. Push mapping, outcome, and membership at the receiver</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C"> <span>C. Only the last successful delegated login</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. Membership in the source AD group</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A and B and D.</strong> Check each boundary to see which copy stopped reflecting the source change.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. AD JIT imports eligible security group memberships and also synchronizes distribution-group memberships the same way. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A"> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B" data-correct> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Use the supported import path to test distribution membership. JIT uses security group membership.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **The Okta app user profile shows the mapped value, but AD shows the old one. What do you check?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>Check Update User Attributes, the linked AD account, the write outcome, and effective service-account permissions on that AD attribute. The app user record establishes what Okta stored.</p>
    </details>

    **Is a distribution group's membership synchronized by AD JIT?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>JIT imports the applicable security group memberships. Use scheduled imports for supported distribution membership.</p>
    </details>

    **Which group maintains membership in the target?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>The separate push group maintains membership. The provisioning group controls the account assignment.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** A newly onboarded user receives an AD account in the wrong OU, but the mapped display name is correct. Where do you look?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>Check the provisioning group's directory target OU and the actual assignment used to create the user. Verify the selected instance and scoped rights. A successful attribute mapping does not determine object placement.</p>
    </details>

    **Interview question.** A member disappears from an imported source group but remains in a downstream target group. How would you find where the removal stopped?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Trace source sync into Okta first, then inspect the native rule or push-group membership, the push mapping and result, and the receiving group. Check whether another grant remains before changing the push configuration.</p>
    </details>
