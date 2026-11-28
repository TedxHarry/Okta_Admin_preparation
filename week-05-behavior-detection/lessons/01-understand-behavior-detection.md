# Lesson 1 · Understand Behavior Detection and enroll Okta Verify

=== "Theory"

    ## Start here: Why does Okta pay attention to sign-in behavior?

    A password or authenticator can be valid while a sign-in still looks unfamiliar. Behavior Detection compares the context of an attempt with the user's recent successful sign-ins. A policy decides what to do with that information; the behavior signal does not grant or deny access by itself.

    Suppose someone normally signs in from one familiar browser but now uses an unfamiliar browser. Okta can evaluate a New Device behavior. The configured authentication policy determines whether the user must provide additional proof.

    ### Follow the logical flow

    1. Enroll a non-admin test user in the authenticator needed for the test.
    2. Establish which sign-in attributes Okta can evaluate, such as device, IP, or location.
    3. Configure or inspect a named behavior definition.
    4. Find the group and app authentication policy rule that uses the behavior.
    5. Test a familiar and changed sign-in and check the policy result in System Log.

    **Check the reasoning:** Before activating or changing a rule, predict what the control user should see. Verify the real outcome before interpreting it.

    **Behavior Detection** compares a sign-in's context with the user's recent sign-in history. **Sign-in context** is information Okta observes about an attempt, such as the browser or client, public IP address, and location inferred from that address. A **behavior profile** is the history Okta uses to decide what is familiar for that user. The behavior supplies a condition. A policy rule uses that condition to decide what proof it requires.

    In this lesson, follow the decision from the user's enrollment through rule selection and the System Log. The [official Administrator Performance Exam study guide](https://certification.okta.com/page/administrator-performance-exam-study-guide) assigns Behavior Detection 30% of Part II. Its tasks cover setting up mobile Okta Verify, configuring a behavior rule for a group, editing the authentication policy's Catch-All Rule, and testing both the policy and behavior.

    ## Which policy controls each part of sign-in?

    An **authenticator** is a method a user sets up to prove their identity. A **factor type** is the kind of proof it provides. A password represents knowledge. Okta Verify can provide possession, proof that the user controls an enrolled device. **Multifactor authentication (MFA)** uses more than one factor type. **Enrollment** associates an authenticator with the user's account so it can be used when policy calls for it.

    | Policy | What it controls | Where to look in the Admin Console |
    | --- | --- | --- |
    | **Authenticator enrollment policy** | Which authenticators users can or must set up. The applicable policy can make enrollment required, optional, or disabled. | **Security → Authenticators → Enrollment** |
    | **Global Session Policy** | How a user establishes an Okta session, whether the session rule requires MFA, and how long the session lasts. | **Security → Global Session Policy** |
    | **App sign-in policy** | What proof Okta requires for access to a particular app, including the Okta End-User Dashboard when you work with its authentication policy. The rule can set the allowed authenticator types and when the user must authenticate again. | **Security → Authentication Policies → App sign-in** |

    These controls work together. Enrollment makes a method available. The session and app policies determine what an attempt requires. An active Okta session may already contain proof the app accepts. If the app rule requires fresh or additional proof, Okta can prompt again. Before explaining a prompt, check the matching rule in each applicable policy, the user's enrollment, and whether the attempt reused a session.

    **Okta Verify** is the app the exam guide asks you to set up for the test user on a phone. On supported mobile devices, **Push** asks the user to approve a notification and can require a number challenge. **FastPass** is a separate Okta Verify method with its own requirements. An Okta Verify enrollment makes the configured methods available to that user. The sign-in rule and the org's authenticator configuration determine what the user can use for a particular attempt. See [authenticator enrollment policies](https://help.okta.com/oie/en-us/Content/Topics/identity-engine/policies/about-mfa-enrollment-policies.htm), [Okta Verify options](https://help.okta.com/oie/en-us/Content/Topics/identity-engine/authenticators/configure-okta-verify-options.htm), and [app sign-in policy rules](https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/add-app-sign-on-policy-rule.htm).

    ## Enrollment, authentication, and mobile Push

    Installing Okta Verify puts the app on the phone. Enrollment connects that app to the intended Okta org and user. Authentication is a later step where the user proves control of the enrolled method. Verify all three steps independently. A phone can run Okta Verify without having an enrollment for the lab user. A successfully enrolled user can still lack Push if the authenticator's verification options do not offer it or the sign-in rule requires a different method.

    The browser used to sign in and the phone used to approve Push play different roles. Behavior Detection evaluates the browser or other sign-in client. Okta Verify on the phone can answer the authentication prompt for that browser session. Moving to a new browser while keeping the same phone lets you change the sign-in context and keep the enrolled factor available.

    Read [Okta Verify options](https://help.okta.com/oie/en-us/Content/Topics/identity-engine/authenticators/configure-okta-verify-options.htm) for enrollment and verification controls. Follow the [Android](https://help.okta.com/eu/en-us/content/topics/end-user/ov-new-install-qr-android.htm) or [iOS](https://help.okta.com/eu/en-us/content/topics/end-user/ov-new-install-qr-ios.htm) setup path for your phone.

=== "Hands-on Lab"

    --8<-- "enroll-okta-verify.md"

=== "Revision"

    | What do you need to verify? | Where to look |
    | --- | --- |
    | Which methods can the user enroll? | Authenticator enrollment policy and authenticator setup |
    | Which proof starts the Okta session? | Matching Global Session Policy rule |
    | Which proof opens the requested app? | Matching app sign-in rule |
    | Did the test user complete Push? | The user experience and the matching verification event |

    ### Lesson completion checklist

    - [ ] Explain behavior signal versus policy decision.
    - [ ] Distinguish authenticator enrollment from a sign-in challenge.
    - [ ] Identify where to verify a behavior value and the rule that consumed it.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **Enrolled, prompted, and verified are three different states**

    The pilot can see the mobile account in Okta Verify. The Dashboard allows a code. A second app requires FastPass. A Push dispatch appears in the log from an earlier attempt.

    1. Which changes determine whether the pilot can see Push on the second app?
    2. How would you test mobile Push from a fresh browser?
    3. What evidence closes the test?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>Check the configured Okta Verify methods and the applicable app rule&#x27;s method requirements. The enrollment policy governs setup. Changing its required status alone does not change the app&#x27;s allowed proof.</li>
    <li>Use the intended test account in a fresh attempt with a rule that allows Push. Select Push and approve the request on the same enrolled phone. The test browser supplies the sign-in context.</li>
    <li>Correlate the verification success identifying push with the same account, time and available session or transaction data. Evidence from a code or a dispatch alone answers a different question.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. Which evidence best establishes that the pilot user completed mobile Push? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A"> <span>A. Account shows as enrolled</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B"> <span>B. Push dispatch event</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C" data-correct> <span>C. Correlated successful verification identifying push</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. Successful sign-in using a six-digit code</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>C.</strong> Enrollment, dispatch, and verification are distinct. Check the specific method on the successful correlated event.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. A user has enrolled in Okta Verify but Push is missing on one app. Which checks help narrow the cause? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A" data-correct> <span>A. App rule and other applicable policy requirements</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B"> <span>B. Compare only the user&#x27;s previous behavior history</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C"> <span>C. Use a dispatch event from a different account</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. Verification methods enabled for Okta Verify</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A and D.</strong> Check eligibility and the actual offered method before retrying delivery.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. Testing with a different sign-in browser requires pairing a new mobile Okta Verify account. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A"> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B" data-correct> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> The browser supplies the sign-in context. The enrolled phone can still approve the challenge for that user.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    ??? question "1. Why might an enrolled user see no Push option?"

        Check the configured Okta Verify methods, the authenticators allowed by the matched rule, and whether fresh verification is needed.

    ??? question "2. Does switching browsers require moving the Okta Verify enrollment?"

        The browser is the source of the sign-in context. The enrolled phone can remain the same while you test the changed browser.

    ??? question "3. Where do you make Okta Verify required for a test group?"

        In the authenticator enrollment policy that applies to the group. Confirm the org has already configured the authenticator and the test user's group matches the policy.

    ### Scenario and interview practice

    **Troubleshooting scenario.** A push dispatch event appears and the user signs in after typing a six-digit code. Did the test prove that Push worked?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>It proved dispatch and code verification if those are the matching records. Repeat the test by selecting Push, approve the new request on the intended phone account, and correlate the successful verification event that reports push.</p>
    </details>

    **Interview question.** An enrolled mobile user sees Push in one app and only FastPass in another. Where would you look?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Compare the applicable app sign-in rules and their eligible methods, then check the global session requirements and the user's enrollment. A shared enrollment can satisfy different rules using different verification methods.</p>
    </details>
