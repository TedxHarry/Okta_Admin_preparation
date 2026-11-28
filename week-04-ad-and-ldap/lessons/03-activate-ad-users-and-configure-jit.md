# Lesson 3 · Activate AD users and configure Just-In-Time provisioning

=== "Theory"

    ## Start here: How can a user appear before or during their first sign-in?

    Import can create an Okta account before the employee signs in. Just-in-Time (JIT) provisioning takes a different path: in a supported, correctly configured flow, an eligible AD user can be created when they first authenticate successfully.

    Imagine two new employees. One has already been imported and confirmed, but remains staged. Another has never been imported and qualifies for JIT. Their first sign-in can follow different paths, so do not assume JIT will activate every staged account.

    ### Follow the logical flow

    1. Identify whether the user already has a confirmed imported Okta account.
    2. Review the integration's import, JIT, and activation settings.
    3. If using import, confirm the new record and activate it by the configured method.
    4. If using JIT, test an eligible first delegated sign-in and verify creation.
    5. Confirm account status, linked AD identity, and resulting app access separately.

    **Try to predict:** Where would you look if the next stage failed? Use the detailed sections below to check prerequisites, limits, and verification evidence.

    ## Choose when users enter Okta

    **Activation** is the account lifecycle step that lets a user proceed with sign-in or enrollment, subject to the org's policies. **Just-In-Time provisioning (JIT)** creates the Okta user when an eligible AD user first authenticates. Import can create the linked user ahead of time. Each path has its own triggers and activation settings.

    | Path | Creation trigger | Activation behavior |
    | --- | --- | --- |
    | Import with manual confirmation | An admin confirms a New record under **Import → Confirm Assignments**. | Select immediate activation at confirmation, or activate the new user later under **Directory → People**. |
    | Automated import and activation | The import finds a new user and applies the configured auto-confirm and auto-activate settings. | Verify both settings and check the activation-email option separately under **Provisioning → To Okta**. |
    | JIT | First successful AD delegated authentication or supported Desktop Single Sign-On (SSO) for an eligible new Okta user. | Okta creates and activates the user as part of the first-sign-in flow. JIT sends no activation email. |

    An AD user already confirmed in Import Results is ineligible for JIT activation, even if the Okta account is still staged. Activate that record through the import or admin process. JIT bypasses the import's **User Creation & Matching** settings. Existing AD-sourced profiles can still refresh through JIT at sign-in. Okta also documents a refresh when an admin loads or refreshes the profile. Remember that side effect when measuring which event updated a field.

    [JIT creation and updates](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-add-update-jit.htm) · [Confirm imported assignments](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-confirm-user-assignments.htm)

    ## Follow first sign-in

    1. Under **Directory → Directory Integrations → AD instance → Provisioning**, check delegated authentication under **Integration** and enable **Create and update users on login** under **To Okta → General**.
    2. Confirm that the user lives in a selected user OU. Review the sign-in name format. For a custom Okta username expression, Okta documents that AD authentication uses the last saved non-custom format. UPN is the default.
    3. The user submits their directory credentials. The AD domain controller validates them through the agent.
    4. For an eligible first sign-in, Okta creates the user and imports applicable profile and group data. JIT includes security groups in selected group OUs. The user proceeds through applicable Okta sign-in and enrollment requirements.
    5. Verify the linked AD account and the new user's status in **Directory → People**. Inspect group membership and the System Log for the same sign-in attempt.

    You can use JIT with scheduled imports or by itself. **Skip users during import** allows the import job to synchronize groups without onboarding new users in bulk. Okta documents that with this setting, group membership changes await a user import and all imports run as full imports. Read the group and user separately when checking the result.

    [AD import settings and JIT scope](https://help.okta.com/oie/en-us/content/topics/directory/ad-agent-configure-import.htm) · [AD integration FAQ](https://help.okta.com/oie/en-us/content/topics/directory/directory_faq_okta_and_ad_groups.htm)

    An enabled AD account outside the selected user OU can still show **Active** in Okta before an import reconciles the change. JIT sign-in is denied. Compare the account status, sign-in result, and import type in the [directory lifecycle comparison](08-manage-ad-profile-sourcing-and-lifecycle.md#compare-disabling-deleting-and-moving-a-user-in-ad).

    ## Keep activation, sign-in, and app access distinct

    A confirmed user may remain staged until activated. Suppressing the activation email changes delivery. It leaves the activation decision to the process or admin you configured. An activated user can still have an enrollment step or fail an Okta sign-in policy. Verify **People**, the sign-in attempt, and any app assignment separately.

    **Desktop Single Sign-On** uses the Windows identity under its own prerequisites and policy. A Desktop SSO sign-in can also trigger JIT. It has a separate setup path from testing a typed AD password through the agent. [Desktop SSO and JIT](https://help.okta.com/oie/en-us/content/topics/directory/ad-desktop-sso-main.htm)

=== "Hands-on Lab"

    --8<-- "ad-lab-3.md"

=== "Revision"

    ### Cheat sheet

    | Topic | Remember |
    | --- | --- |
    | Import and confirm | Review the resulting user and activate separately if staged. |
    | JIT | Eligible user plus directory authentication, scope, and a first sign-in. |
    | JIT refresh | Existing sourced profile can refresh at sign-in or when viewed by an admin. |

    ### Lesson completion checklist

    - [ ] Distinguish import-driven creation from JIT creation.
    - [ ] Explain why a confirmed staged account is not the same as an eligible new JIT user.
    - [ ] Verify the first sign-in outcome rather than assuming authentication completed.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **Three first attempts, one positive result**

    User A is in scope and never imported. User B is in scope with a confirmed Staged record. User C is outside the selected OUs. JIT and delegated authentication are enabled.

    1. Predict the first-sign-in behavior for A, B, and C.
    2. How would you prove that A really came through JIT?
    3. What if the record exists but an app still fails?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>A can be created on eligible first sign-in. B requires activation. C should not get a new JIT account through an out-of-scope attempt under this setup.</li>
    <li>Verify A does not exist in Okta just before the attempt and no intervening user import occurs. Sign in from a fresh session and inspect the new linked record and matching events.</li>
    <li>Check identity state, app assignment, and policy proof. JIT creation establishes the account, while the app still needs its own conditions and grants.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. Which user best proves AD first-sign-in creation in a JIT lab? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A"> <span>A. A user already visible and Active in People</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B" data-correct> <span>B. An in-scope AD user verified absent from Okta before the attempt</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C"> <span>C. An out-of-scope user who has a cached session</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. A user confirmed in yesterday&#x27;s import</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Check absence before sign-in and confirm the new linked record afterward.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. Which controls keep a JIT comparison interpretable? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A" data-correct> <span>A. No intervening user import for your previously absent test user</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B"> <span>B. Reuse an existing active session for all accounts</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C" data-correct> <span>C. In-scope and excluded-OU accounts</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. A confirmed Staged account as a separate comparison</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A and C and D.</strong> These cases separate eligibility, activation, and creation.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. Loading or refreshing an existing user in the Admin Console can also trigger an AD profile update when JIT is enabled. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A" data-correct> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B"> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A.</strong> An observed refresh is not necessarily evidence of first-login creation. Record which action led to the update.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **Can first sign-in activate a staged user after an admin confirmed their AD import?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>Use admin activation. A confirmed import result is outside the JIT creation and activation path.</p>
    </details>

    **Which configuration decides whether a new JIT user can enter from a particular AD OU?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>Check the selected user OUs, delegated authentication, and Create and update users on login. The import matching rules are bypassed for JIT.</p>
    </details>

    **What else can refresh an existing AD-sourced JIT profile?**

    <details class="revision-answer">
    <summary>Show answer</summary>
    <p>Okta documents a refresh when an administrator loads or refreshes that profile in the Admin Console.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** Two new AD users have correct passwords. One is absent from Okta and in scope. The other already has a confirmed Staged record. With JIT enabled, predict the different outcomes.

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>The in-scope, previously absent user can be created through eligible first sign-in with delegated authentication. A confirmed Staged user needs activation. Check the saved account and linked source after each attempt.</p>
    </details>

    **Interview question.** A team says its first-login creation test passed, but a scheduled import ran just before it. How would you make the retest conclusive?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Create a brand-new in-scope AD test user after the last import, prevent intervening user imports in the lab, verify the user is absent, then start a fresh sign-in. Confirm the new linked record and related events.</p>
    </details>
