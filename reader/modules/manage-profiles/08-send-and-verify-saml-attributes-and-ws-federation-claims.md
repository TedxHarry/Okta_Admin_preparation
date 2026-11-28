# Lesson 8 · Send and verify SAML attributes and WS-Federation claims

=== "Theory"

    ## Start here: How can an app receive data without an account update?

    At sign-in, a federation protocol can send values about a user in an authentication message. A SAML assertion or a WS-Federation response is not the same operation as updating an app account through provisioning.

    Suppose the app needs the user's cost center. Okta may keep that value in the user profile, map it to the app profile, and include it in a SAML attribute. The app must then recognize the named claim and decide what to do with it.

    ### Follow the logical flow

    1. Read the correct field on the Okta user or app user profile.
    2. Configure the attribute or claim name expected by the receiving app.
    3. Preview the configured value, then make a fresh test sign-in.
    4. Inspect the actual federation message and the receiver's interpretation.
    5. If the receiving account also needs a stored value, examine provisioning independently.

    **Check your reasoning:** Before configuring the feature, write down what should happen to one test user and which record will prove it. The detailed theory below explains the limits and special cases.

    Security Assertion Markup Language (SAML) carries identity data to a receiving service during sign-in. An assertion is the identity statement that the receiver evaluates. The receiving application validates the configured SAML signature. Trace an attribute from its stored value into the assertion and then into the receiver's claim handling.

    ### Separate stored values, provisioning, and sign-in claims

    | Layer | Evidence to inspect |
    | --- | --- |
    | Okta user profile | The built-in or custom value stored on the person in Universal Directory. |
    | App user profile | The value on that app assignment after an Okta-to-app mapping or assignment override. |
    | Provisioning | The operation that creates or updates a downstream account, when a compatible connector is configured. |
    | Federation | The attribute name and value emitted in the new SAML assertion or WS-Federation response. |
    | Receiver | The user or session the application identified, the claims it accepted, and how it used them. |

    A **rich assertion** carries extra user information such as Department or Cost Center. A service provider can use those values to create or update a record or make an authorization decision if it is configured to do so. Verify any such result at the receiver. Group-based app assignment controls who is assigned the integration. A group claim provides group information to the receiver when configured.

    [About rich assertions and claims](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-rich-saml.htm) · [Profile mapping directions](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-attribute-mappings.htm)

    ### Configure a SAML app and its claims

    In a custom SAML 2.0 app, **Single sign-on URL** is the receiving Assertion Consumer Service (ACS) endpoint. **Audience URI (SP Entity ID)** identifies the service provider. **NameID** identifies the subject according to the receiver’s matching requirements. Use the URLs and identifier supplied by your test receiver, then configure the receiver with Okta’s identity provider metadata or the corresponding issuer, endpoint, and signing certificate.

    Add user claims on the app’s **Sign On → Attribute Statements** page. Use the syntax for the editor you opened:

    | Editor | Department expression | Custom cost center expression |
    | --- | --- | --- |
    | Current custom claims, **Add expression** | `user.profile.department` | `user.profile.labM3ClaimCostCenter` |
    | Legacy attribute statements, where exposed | `user.department` | `user.labM3ClaimCostCenter` |

    Use the exact attribute names the receiver expects, such as `department` and `costCenter`. Use one editor for each name because legacy and current statements are additive. The legacy editor can also reference supported app-user properties with `appuser.<variableName>`. Check which profile owns the intended value before selecting the expression. Okta omits a SAML claim when its expression returns empty. If every expression returns empty, Okta can emit an empty `AttributeStatement` element, which some receivers reject. Test populated and blank inputs.

    [Create a SAML app](https://help.okta.com/en-us/Content/topics/apps/apps_app_integration_wizard_saml.htm) · [Configure custom claims](https://help.okta.com/oie/en-us/content/topics/apps/federated-claims-overview.htm) · [Legacy attribute statements](https://help.okta.com/oie/en-us/content/topics/apps/define-attribute-statements.htm)

    ### Compare the preview with a real sign-in

    Use the wizard’s assertion preview where available to check the configuration it displays. If the preview is in the creation wizard and your claims are added later under **Sign On**, use a fresh actual assertion for those claims. Assign the SAML app through a test group whose membership is managed by a rule. Use default-type users for the rule test. Verify the assigned user reaches the app and the control user remains unassigned.

    When the receiver rejects sign-in, check the ACS, audience, certificate, and NameID against the receiver’s configuration. If sign-in succeeds and an app field is missing, compare the saved profile, statement expression, emitted claim name and value, and the receiver’s mapping in that order.

    [Inspect a SAML assertion](https://developer.okta.com/docs/guides/saml-tracer/) · [Custom user type limitations](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-user-types-known-issues.htm)

    ### Read WS-Federation evidence

    Okta documents **Template WS-Federation** for sending Universal Directory fields to a WS-Fed receiver. Use that integration’s settings and the receiver’s documentation. **Realm** identifies the application in the WS-Fed request, **ReplyTo URL** is the receiver endpoint, and **Audience Restriction** must match what the receiver expects. Verify the WS-Fed response and then how the receiver used each required claim.

    [Configure Template WS-Federation](https://help.okta.com/en-us/content/topics/apps/apps_configure_okta_template_ws_federation.htm)

=== "Hands-on Lab"

    --8<-- "manage-profiles-lab-8.md"

=== "Revision"

    Verify claims in a fresh assertion or token. Check the receiving endpoint, intended audience, identity match, and how the app reads the claim.

    ### Lesson completion checklist

    - [ ] Explain a sign-in claim versus a provisioned account attribute.
    - [ ] Identify why the claim's name matters to the receiver.
    - [ ] Show what evidence proves the app received the intended value.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **A correct assertion with a wrong account**

    An actual assertion contains the intended CostCenter. The SAML receiver opens a different local account. A second app uses WS-Federation and its token goes to the wrong endpoint.

    1. Which SAML evidence takes priority?
    2. Which setting is relevant for the WS-Federation endpoint issue?
    3. How would you check whether either claim was also written into the local account store?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>Check the actual NameID and receiver account matching before changing CostCenter. Verify the audience, attributes, and receiver behavior on the intended account.</li>
    <li>Check ReplyTo against the receiving endpoint. Verify Realm and audience independently and inspect the fresh token or receiver evidence.</li>
    <li>Inspect receiving persisted values and the relevant provisioning operation where configured. A transmitted claim is evidence about sign-in.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. A fresh SAML assertion contains the correct Department. The app opens a different local account. What do you check first? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A"> <span>A. Group Push direction</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B"> <span>B. The Department field length</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C" data-correct> <span>C. NameID and the receiver&#x27;s account-matching configuration</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. The AD agent installer identity</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>C.</strong> Correct attribute transmission does not establish the receiver matched the intended account.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. Which checks validate a new federation claim end to end? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A" data-correct> <span>A. The claim name, value, and intended audience</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B" data-correct> <span>B. How the receiving app interprets the claim for the test user</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C"> <span>C. The setup preview by itself</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. The actual test assertion or token</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A and B and D.</strong> Fresh sign-in and receiver evidence prove the claim took effect beyond configuration.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. An attribute in a SAML assertion is evidence that provisioning wrote that value to the receiving account. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A"> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B" data-correct> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> Federation transmits the value at sign-in. Check the connector and target record for a provisioning write.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **1. The wizard preview shows a valid assertion before you add claims on Sign On. How do you verify those new claims?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 1">Show answer</summary>
    <p>Run a fresh sign-in with the assigned test user, inspect the emitted attribute names and values, and confirm what the receiver accepted.</p>
    </details>

    **2. Cost Center is stored correctly in Okta and appears in the assertion. The app still shows a blank value. Where do you look next?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 2">Show answer</summary>
    <p>Check the receiver’s claim name and mapping. If it is expected to persist a value, verify its account update behavior as well.</p>
    </details>

    **3. Which WS-Federation setting points to the receiving endpoint?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 3">Show answer</summary>
    <p>ReplyTo URL. Verify the Realm and Audience Restriction separately against the receiver configuration.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** A new SAML claim is correct in the actual assertion, but the app maps the user to the wrong local account. Which field would you inspect alongside the new claim?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>Inspect NameID and the service provider's account-matching configuration alongside the actual attribute name and value. A correct claim can coexist with the wrong account match at the receiver.</p>
    </details>

    **Interview question.** The tenant uses SAML for one app and WS-Federation for another. How do you verify a similar claim change in both?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Capture a fresh test assertion or token with authorized tools, check the expected attribute or claim name and value, and confirm it reached the intended receiver and identity. Validate the receiving app's claim mapping separately.</p>
    </details>
