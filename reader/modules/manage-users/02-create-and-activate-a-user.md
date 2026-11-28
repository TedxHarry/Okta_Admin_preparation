# Lesson 2 · Create and activate a user

=== "Theory"

    ## Start with the idea: What happens between creating a user and their first sign-in?

    Creating a user saves an Okta account. Activation starts the process of making that account usable, and the first sign-in checks the account's state and the requirements of the applicable policies. These events can happen at different times.

    Imagine an administrator saves an account on Monday but selects activation later. The record appears in **People** on Monday even though the new employee cannot sign in yet. The administrator must distinguish a saved account from one that has completed activation.

    ### Follow the logical flow

    1. Decide whether the employee should be created manually or through an existing import process.
    2. Enter the correct login, email, type, and any approved initial groups.
    3. Save the account and inspect its initial status.
    4. Start activation using the intended method, then have the test user complete any required setup.
    5. Verify the final status and a new sign-in rather than treating **Save** as evidence of access.

    **What to remember:** You must be able to predict the next outcome and point to the screen or event that proves it. The sections below explain the settings and exceptions in more detail.

    When you add someone in Okta, there are three moments to keep straight. **Creation** saves their account. **Activation** starts or completes the steps that make the account available for use. **First sign-in** is when the person actually tries to get in and Okta applies the sign-in requirements. These moments can happen together or at different times. That is why you can find someone in **Directory → People** before they can sign in. [Okta · Manage users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-people.htm) · [Okta · User account status](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-end-user-states.htm)

    ## What you enter in Add Person

    ![Blank Add Person form with user type, contact fields, groups, and activation settings](../../assets/images/manage-users/add-person.webp)

    Check **Username** and **Primary email** before saving. The activation choice determines whether setup starts now or waits for an administrator.

    In the Admin Console, **Directory → People → Add Person** is where an administrator creates a user manually. Manual creation is a good fit when an admin needs to create an individual account directly in Okta. When an external system already holds the records you want to bring in, import and first-sign-in provisioning are other paths. Those are covered in Lesson 3. [Okta · Add users manually](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-add-users.htm) · [Okta · Import users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-import-users-main.htm)

    | What you choose or enter | What it controls |
    | --- | --- |
    | **User type** | The profile definition this user will use. Start with the default type when it fits. If your org uses a custom type, check which additional fields it requires before you save. |
    | **First name and Last name** | The name values on the profile. Use the values that identify the person in your directory. |
    | **Username** | The account’s Okta login name. The documented Add Person form asks for it in email format. It identifies the sign-in account. |
    | **Primary email** | The main email address. Enter it separately if it differs from the username. For email activation, confirm the user can receive mail at the address you enter. |
    | **Secondary email** | An optional additional address that can help when the primary email is unavailable. |
    | **Groups** | Optional memberships you apply during creation. A group can grant an app or bring the user under a policy, so check what the group does before selecting it. |
    | **Realm** | Where the account belongs if the org uses realms. You can select a realm or let a realm assignment determine it. A delegated realm admin can only select a realm or create users where they have the required privileges. |

    Use **Save** to create the account or **Save and Add Another** to continue entering individual users. Okta documents support for up to three-byte UTF-8 characters in this form. UTF-8 is how text is encoded, so take that limit into account if a character in a name is rejected. [Okta · Add users manually](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-add-users.htm)

    ## Choose when activation starts and who sets the password

    **Activate now** and **Activate later** answer *when should Okta start activation?* **I will set password** answers *who supplies the initial password?* These are separate decisions.

    | Path | What happens next | What to look for |
    | --- | --- | --- |
    | **Activate later** | Okta saves the account. An administrator can start activation when the person is ready. | Look for **Staged** in People. |
    | **Activate now**, with the user setting up their credentials | Okta starts activation. If the user has an email verification or password setup step, the account waits for the user to complete it. | Look for **Pending user action** when setup is still waiting on the user. |
    | **Activate now**, with **I will set password** selected | The administrator enters the initial password. The form shows **User must change password on first login**, which Okta selects by default. | The account can show **Active** even when the user still has to change that password during their first sign-in. |

    An **authenticator** is a method a user can use to prove their identity, such as a password or Okta Verify. **Enrollment** means setting up one of those methods on the account. Your authenticator enrollment policy controls which methods the user has to set up. So if the user sees a setup prompt after activation, read the prompt before assuming activation failed. They may already have an active account and still need to enroll an authenticator. [Okta · Add users manually](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-add-users.htm) · [Okta · User account status](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-end-user-states.htm) · [Okta · Authenticator enrollment policies](https://help.okta.com/okta_help.htm?id=ext-about-mfa-enrol-policies&type=oie)

    ## Start activation for an account that already exists

    The place to start depends on the user’s current status.

    - **One staged user.** In **Directory → People**, find the account and select **Activate** in its **Status** column. Confirm with **Activate User** in the dialog.
    - **Multiple users.** In **Directory → People → More Actions → Activate**, review the eligible users. Choose **Activate Selected** for specific accounts or **Activate All** when the entire eligible list is intended, then confirm.
    - **Suspended or deactivated user.** Open the person’s record and look for **Activate** on their page. Here the action restores an existing user. We’ll compare the access effects of suspension and deactivation in the offboarding lesson.

    For an activation path that uses email, the message gives the user instructions to finish. Watch the status of the same account after the admin action and again after the user completes the steps. [Okta · Activate user accounts](https://help.okta.com/oie/en-us/Content/topics/users-groups-profiles/usgp-activate-user-account.htm)

    ## Work out where activation stopped

    | What you see | What to inspect |
    | --- | --- |
    | **The user is still Staged.** | Confirm the correct record and check whether an administrator started activation. If the account was intentionally saved for later, use its **Activate** action when appropriate. |
    | **The user is Pending user action and sees no email.** | Verify the address on the user’s record and ask the user to check the mailbox and spam folder. If needed, open the same user and use the resend action if it appears. Okta Support documents the button as **Resend Password Email**. |
    | **The user opened an expired activation link.** | Okta documents seven days as the default validity period, which the org can configure. In Identity Engine, the user can use **Request activation email** on the expired-link page and follow the new message for the same account. |
    | **The user is Active and sees a password change or enrollment prompt.** | Check whether the admin set a password that must be changed on first login. For an enrollment prompt, check which authenticator the applicable policy requires. |
    | **The user can sign in to Okta but can’t open a particular app.** | Check app assignment, the app’s sign-in requirements, and the receiving app’s account where applicable. You’ve verified Okta sign-in already, so follow the problem to the specific app. |

    [Okta · Resend an activation email](https://support.okta.com/help/s/article/How-to-resend-activation-emails) · [Okta · Expired activation links](https://support.okta.com/help/s/article/okta-user-activation-flow-when-the-activation-email-link-expires) · [Okta · Assign applications to users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-apps.htm)

    **Active** tells you what state the account is in. A successful sign-in tells you the user met the requirements for that attempt. App assignment and a successful app launch each give you another piece of evidence. Check the one that answers the question you’re investigating.

=== "Hands-on Lab"

    --8<-- "lab-2.md"


=== "Revision"

    ## Create, activate, verify

    | Scenario | Action and expected evidence |
    | --- | --- |
    | Prepare the record for later | **Directory → People → Add Person → Activate later → Save**. Expect **Staged**. |
    | Start activation immediately | Choose **Activate now**. If setup is still required, look for **Pending user action**, then verify the user's first sign-in. |
    | Admin supplies an initial password | Choose **I will set password** where offered. Check **User must change password on first login**. The account can already show **Active** while the prompt is still due. |
    | Activate a staged user | In the **People** list, choose **Activate** in the **Status** column, then confirm **Activate User**. For multiple users, use **More Actions → Activate** and check the selected scope. |
    | Restore a suspended or deactivated user | Open the user's record and choose **Activate**. The prior state determines what must be verified after that action. |

    **Before saving.** Choose the user type, enter an email-format username and a reachable primary email, and check optional group or realm selections. A group can affect access and which policy applies.

    **Troubleshooting.** For a missing setup email, confirm the account status, address, and mailbox before using the resend action. If an **Active** user is prompted to set up a method, check authenticator enrollment policy.

    **Exam focus.** Compare creation, activation, and first sign-in as separate events. AD-sourced activation has directory-specific settings and belongs in the [exam coverage map](../../exam/coverage.md).

    ### Lesson completion checklist

    - [ ] Explain why a user can exist without being able to sign in.
    - [ ] Predict what changes when you choose activation now versus later.
    - [ ] Find the evidence that activation and first sign-in completed.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **One onboarding deadline, three account states**

    One employee is Staged because activation was delayed. Another is Pending user action after an invitation was issued. A third is Active and sees a password-change prompt.

    1. What would you do for each employee?
    2. If the pending employee asks you to create a new user with another email, what would you check first?
    3. What evidence closes onboarding for each person?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>Start activation for the staged record at the approved time. For the pending record, verify invitation delivery and completion or use the supported resend path. For the active record, verify the initial-password option and complete the expected change.</li>
    <li>Verify the exact login, user ID, and primary email on the existing intended record. Correct the approved contact or activation workflow rather than risking a duplicate.</li>
    <li>The intended user reaches the expected lifecycle state and completes a fresh sign-in after any required credential setup and enrollment.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. A new account was saved with Activate later. Which action advances onboarding? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A" data-correct> <span>A. Start activation from the user record</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B"> <span>B. Change the primary group</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C"> <span>C. Unlock the account</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. Reset its authenticators</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A.</strong> A Staged account is awaiting activation. A recovery action does not start its intended onboarding flow.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. Which details can change what happens on a user&#x27;s first sign-in? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A"> <span>A. The app assignment by itself, without checking policy or setup</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B" data-correct> <span>B. The activation and initial-password choices</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C" data-correct> <span>C. The enrollment policy that applies to the user</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. Whether the user has finished required setup</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B and C and D.</strong> Activation starts the account lifecycle. Credential setup and policy requirements still determine what the user sees.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. Which sequence demonstrates successful delayed onboarding? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A" data-correct> <span>A. Save staged → activate at the approved time → finish setup → test a fresh sign-in</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B"> <span>B. Create active user → reset every factor → mark staged</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="C"> <span>C. Send recovery email → create user → test</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A.</strong> The sequence preserves the delayed start and confirms that the user can actually sign in after setup.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **1. A user was saved with Activate later. Should you start with a password reset?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 1">Show answer</summary>
    <p>Check for Staged and use Activate from the People list when the account is ready.</p>
    </details>

    **2. Can an Active user still see a first-sign-in password change?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 2">Show answer</summary>
    <p>Yes. Check whether the administrator required a change when setting the initial password.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** An activation email was sent yesterday. Today the user is still Pending user action. A second user is Staged. Would you give both the same instructions?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>For Pending user action, check delivery and whether the user completed the existing activation flow. For Staged, initiate activation from the user record. Recheck the state and test a fresh sign-in before closing either request.</p>
    </details>

    **Interview question.** A bulk onboarding request requires accounts to exist Friday but sign-in to begin Monday. How would you stage and verify the handoff?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Create the intended users without activating, verify the Staged state and scope, then activate only the approved population on Monday. Verify a completed first sign-in and distinguish the users still waiting to complete setup.</p>
    </details>
