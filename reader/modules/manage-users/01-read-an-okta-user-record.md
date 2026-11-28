# Lesson 1 · Read an Okta user record

=== "Theory"

    ## Start with the idea: Why do we inspect the user record first?

    An employee says that an application is missing. Before changing any access, identify the exact Okta account. A person, their Okta account, the values on its profile, and the apps assigned to it are related, but they are not the same record.

    Suppose two users have similar display names. Changing the wrong account can create a new problem. The username and unique user ID identify the record; its status helps explain sign-in; its group and app views explain assigned access.

    ### Follow the logical flow

    1. Find the employee in **Directory → People** and confirm the username and user ID.
    2. Read the **Status** before assuming the account can sign in.
    3. Open **Profile** to inspect the saved information and, when relevant, its source.
    4. Open **Groups** and **Applications** to identify the actual route to an app.
    5. Compare the finding with the affected app and an appropriate log event before making a change.

    **What to remember:** You must be able to predict the next outcome and point to the screen or event that proves it. The sections below explain the settings and exceptions in more detail.

    Open **Directory → People** in the Okta Admin Console. When you select a person, you’ll see their name, a status, and places to look for more information. Before changing anything, learn to answer four questions. Which account is this? What state is it in? Where did its information come from? What access does it have? Each answer comes from a different part of the record. [Okta · Manage users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-people.htm)

    ## The person, the account, and the profile

    A **person** is the individual. An **Okta user account** is the record Okta uses to represent that individual in your **org**, which is your Okta environment. **Universal Directory** is where Okta keeps the user’s information. The **profile** is the part of the account that holds details such as first name, last name, email, and department. Each field is called an **attribute**. [Okta · Universal Directory](https://developer.okta.com/docs/concepts/universal-directory/)

    | Value | What it tells you |
    | --- | --- |
    | **Username** | The account’s Okta login name. It may look like an email address. In the Okta API, the field is called `login`. |
    | **Primary email** | The email address stored on the profile. Its value can be identical to the username, and each has its own field. |
    | **User ID** | The unique key Okta uses to identify the account. Use it when comparing records across an export or an API response. |

    An **API** is a way for software to request data or perform an action in Okta. If two results have the same name, compare their full usernames and primary emails before selecting a result. Use the user ID when you need to establish that two records refer to the exact same Okta account. [Okta · Users API](https://developer.okta.com/docs/api/openapi/okta-management/management/tags/user)

    ## Find the record before diagnosing it

    ![People page with Add person, Reset passwords, More actions, and username search](../../assets/images/manage-users/people-toolbar.webp)

    Open **Directory → People**. Use the search box for a single account and **Advanced search** to narrow the list.

    If a menu, action, or user is missing, first confirm the test org, clear status filters, and check the administrator role and its scope. A scoped Help Desk Admin can view and perform supported recovery tasks for users in scope. Creating users, suspending them, and assigning apps need different permissions. [Okta · Help desk administrators](https://help.okta.com/oie/en-us/content/topics/security/administrators-help-desk-admin.htm)

    Start in **Directory → People**. You can filter the list by status. You can also search from the Admin Console search bar using the username or email address. If the user doesn’t appear, confirm the org you’re in, clear any status filter, and check what your admin role allows you to see. An **admin role** gives an administrator permission to perform certain actions or view certain records. For example, an administrator who manages only specific groups can see users in those groups. [Okta · Manage users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-people.htm)

    ## Read the account status

    The **status** tells you what state the Okta account is in right now. Find it in the **Status** column on the People page or on the individual user record. Three people can all say “I can’t sign in.” One might be waiting to finish activation, one might be locked out, and one might be suspended. Read the label before choosing an action.

    | Admin Console status | How to read it |
    | --- | --- |
    | **Staged** | The account exists. Activation has yet to start, or an admin action is pending. |
    | **Pending user action** | The user still has an activation step to complete, such as verifying their email or setting a password. The API calls this state `PROVISIONED`. |
    | **Active** | The account is active in Okta. If the user can’t open a particular app, check the app assignment and the sign-in requirements for that app. |
    | **Password reset** | The account is in recovery after an admin requested a password reset. The API calls this state `RECOVERY`. |
    | **Password expired** | The user needs to change the password before accessing apps. |
    | **Locked out** | The user exceeded the allowed sign-in attempts under the applicable policy. |
    | **Suspended** | Suspension blocks access while keeping the user’s app assignments in place. |
    | **Deactivated** | Okta deactivated the account and removes its app assignments. The API calls this state `DEPROVISIONED`. |

    When someone says “the user is provisioned,” ask which system they mean. The **Okta account** can have the API status `PROVISIONED`, meaning it is waiting for the user to finish setup. In an app integration, **provisioning** refers to work such as creating or updating an account **in the app**. [Okta · User account status](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-end-user-states.htm) · [Okta · Universal Directory](https://developer.okta.com/docs/concepts/universal-directory/)

    ## Understand what controls the profile

    A **schema** defines which fields a profile can have and what each field accepts. The profile contains the values for one person. For example, the schema defines the **Department** field, and one user’s profile holds **Finance** as its value. Use **Directory → People → select the user → Profile** to read individual values. Use **Directory → Profile Editor** to inspect field definitions. [Okta · Universal Directory](https://developer.okta.com/docs/concepts/universal-directory/)

    | Setting | Question it answers |
    | --- | --- |
    | **User type** | **Which fields can this user have?** An account uses one profile type. Okta supports the default type plus up to nine custom types. A custom type can require fields that the default type does not have. |
    | **Profile or attribute source** | **Which system supplies the value?** Okta can manage the data itself, or a connected system can supply it. One system can supply most of the profile while another supplies a particular field. |
    | **Realm** | **Which segment of this org does the account belong to?** If the org uses realms, it can organize users into separate populations within the same org and delegate administration. |

    If the field is missing, start with the user type and its field definitions. If you can see the field but its value is wrong, check the source and how that system’s field connects to the Okta field. That connection is a **mapping**. In the API, the account’s `type` identifies the profile type. A profile attribute named `userType` is a separate field. [Okta · Universal Directory](https://developer.okta.com/docs/concepts/universal-directory/) · [Okta · Custom user types](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-usertypes-about.htm)

    ## Read app access in three places

    An **app assignment** is how Okta grants a user access to an application integration. An assignment can go directly to a user or come through a **group**, which is a collection of users. Open the app under **Applications and Resources → Applications → Assignments** to see who receives it. To explain why someone gets the app, check the individual assignment and any group that can grant it. [Okta · Assign applications to users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-assign-apps.htm)

    | Place | What you can learn there |
    | --- | --- |
    | **Okta user profile** | The person’s central details in Okta, such as their Okta username and department. |
    | **App user profile in Okta** | The values Okta holds for this person’s assignment to one integration. The username sent to the app can differ from the person’s Okta username. |
    | **Account inside the app** | The record the receiving app actually has. Check there when you need to prove it received an update or that its account is active. |

    An **Active** status answers the account-state question. An assignment answers the access-assignment question. A successful sign-in establishes that the user can get in. The receiving app’s account record shows what data actually arrived. Knowing which question you’re answering tells you where to look. [Okta · Universal Directory](https://developer.okta.com/docs/concepts/universal-directory/) · [Okta · User account status](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-end-user-states.htm)

=== "Hands-on Lab"

    --8<-- "lab-1.md"


=== "Revision"

    ## Read the user record

    | If you need to know… | Check… |
    | --- | --- |
    | Which user this is | **Directory → People**. Compare the exact username (`login`) and primary email. Use the user ID when you need to prove two records refer to the same account. |
    | What data the user can have | **User type** selects the schema. The schema defines the fields. The profile stores this user's values. |
    | Who supplies a value | Check the profile source, the field's **Source priority**, and the inbound mapping. A realm, where enabled, scopes populations and administration. |
    | Why an action is missing | Check the org, status filter, administrator role, and its scope. A scoped Help Desk Admin can perform supported recovery actions on users in scope. |
    | Why a user sees an app | Check **People → user → Applications** and the app's **Assignments** tab. Compare all assigned groups with the user's memberships. |

    ### Status at a glance

    | Console | What to do next |
    | --- | --- |
    | **Staged** | Check whether an admin needs to start activation. |
    | **Pending user action** (`PROVISIONED`) | Check whether the user still needs to complete activation or set credentials. |
    | **Active** | Use a fresh attempt to verify sign-in. For one failing app, check its assignment and sign-in policy. |
    | **Password reset** (`RECOVERY`) or **Password expired** | Check whether the user must complete recovery or set a new password. |
    | **Locked out** | Check the password policy and where the account is locked. |
    | **Suspended** or **Deactivated** (`DEPROVISIONED`) | Review the lifecycle action. Suspension retains assignments. Completed deactivation removes them. |

    **Exam focus.** A status, Okta sign-in, app assignment, and target-app access are four different checks. A successful result in one view answers only that view's question.

    ### Lesson completion checklist

    - [ ] Explain the difference between the person, the account, and the profile.
    - [ ] Show how you would distinguish two similarly named users.
    - [ ] Prove both the current account status and the route by which an app is assigned.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **The wrong record in the ticket**

    People contains two records for Riley. ID 71 was renamed yesterday and is Active. ID 82 is Pending user action. The failed app event names ID 71, while the help desk searched by ID 82's email.

    1. What establishes which record you should investigate?
    2. What does Active establish, and what still needs evidence?
    3. If ID 71 is assigned and the policy succeeds, but the receiver opens the wrong account, where do you look?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>The actor ID from the failed attempt identifies the affected Okta account. Verify the user&#x27;s current login and email on ID 71 before changing anything. The email lookup returned a different record.</li>
    <li>Active describes ID 71&#x27;s Okta lifecycle state. Verify fresh Okta authentication, the app assignment path, the app policy decision, and access at the receiver as separate observations.</li>
    <li>Compare the app username or federation identity with the intended receiving account. An activation action on ID 82 would leave this failure untouched.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. Which record key best establishes that the account in yesterday&#x27;s ticket and today&#x27;s renamed record are the same? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A"> <span>A. Current primary email</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B" data-correct> <span>B. Okta user ID</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C"> <span>C. User type</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. Display name</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> The ID identifies the account across a rename. Names and email addresses can change or be shared as display information.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. An app works for one person and fails for another with the same display name. Which comparisons help isolate the failure? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A"> <span>A. Application account status inferred from Active in People</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B"> <span>B. The last successful sign-in of an unrelated user</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C" data-correct> <span>C. Exact Okta user IDs</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. App assignment paths</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>C and D.</strong> Check identity, entitlement, and policy separately. List position provides no identity or access evidence.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. A successful Okta sign-in establishes that the app&#x27;s own sign-in succeeded. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A"> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B" data-correct> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Verify assignment, the app&#x27;s policy decision, and access to the receiving app as separate steps.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **1. Two users have the same display name. What do you compare first?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 1">Show answer</summary>
    <p>Compare their exact usernames and primary emails. Use the Okta user ID when you must establish that two records are the same account.</p>
    </details>

    **2. The user is Active and the app is missing. Where do you look?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 2">Show answer</summary>
    <p>Check the app assignment, its assigned groups, and the user’s group memberships. If assigned, check dashboard visibility and app sign-in requirements.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** Two records share a display name. A ticket gives the old primary email and a recent failed sign-in. How would you identify the account before changing anything?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>Find candidates by exact login and compare the user IDs and alternate identifiers in the recent System Log events. Cross-check the intended person's current login and primary email. An email change can make an old ticket look like a different person. Act on the verified user ID.</p>
    </details>

    **Interview question.** A user appears Active in People but says a colleague with the same name can open the app. Walk me through your first three checks.

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Confirm the failing user's ID and exact login, verify a fresh Okta sign-in, then inspect the actual app assignment path and app policy result. This separates account identity, Okta authentication, and application access.</p>
    </details>
