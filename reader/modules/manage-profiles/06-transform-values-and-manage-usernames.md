# Lesson 6 · Transform values and manage usernames

=== "Theory"

    ## Start here: What does an expression change?

    Okta Expression Language calculates a value from existing inputs. A mapping expression can join, format, or select values, but it cannot repair an incorrect source record or guarantee that a downstream connector runs.

    Suppose a receiving app requires a lowercase username. The expression might transform the correct source username, while the underlying Okta login remains unchanged. You must inspect which target field the expression writes.

    ### Follow the logical flow

    1. Identify the input field and the exact mapping direction.
    2. Write the expected output for at least two distinct test users.
    3. Choose a supported expression and preview each result.
    4. Save and inspect the field that received the output.
    5. If this is a downstream username, verify the receiving account only after a supported provisioning operation.

    **Check your reasoning:** Before configuring the feature, write down what should happen to one test user and which record will prove it. The detailed theory below explains the limits and special cases.

    Okta Expression Language (EL) calculates values for mappings and supported username settings. Check the source field, the expected output type, and the saved result before relying on an expression.

    ### Choose the input for the mapping direction

    | Reference | Use in Profile Editor |
    | --- | --- |
    | `source.fieldName` | Reads the source on the left in either mapping direction. |
    | `user.fieldName` | Reads the Okta user profile in **Okta User to App**. |
    | `appUser.fieldName` | Reads the in-context integration profile in **App to Okta User**. |

    Use the attribute’s **variable name** from the source schema. For an outbound mapping, use the finalized value on the Okta user profile. An explicitly named app reference can exist in some contexts, but a change to an external profile does not by itself trigger an outbound mapping. Move the inbound value into the Okta user profile first if another integration needs it.

    [Modify attributes with expressions](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-attribute-mappings-expressions.htm) · [Attribute mapping directions](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-attribute-mappings.htm)

    ### Predict the result before saving

    | Need | Expression | Example result |
    | --- | --- | --- |
    | Combine two fields | `user.firstName + " " + user.lastName` | `Alex Rivera` |
    | Normalize case | `String.toUpperCase(user.labM3TeamCode)` | `ops` becomes `OPS`. |
    | Extract an email prefix | `String.substringBefore(user.email, "@")` | `alex@example.com` becomes `alex`. |
    | Convert a numeric string for an integer field | `Convert.toInt(user.labM3SeatCount)` | The string `"007"` becomes the integer `7`. |

    Use conversion for quantities. Keep an identifier as a string if its leading zeros matter. Test invalid input before mapping a free-text field to a numeric destination. A blank guard handles missing data, while a nonnumeric string still needs a defined input validation or error-handling plan.

    A conditional uses `condition ? valueIfTrue : valueIfFalse`. This example handles both null and the empty string. Both branches return a string for the same destination.

    ```text
    (user.labM3TeamCode == null || user.labM3TeamCode == "") ?
      "UNASSIGNED" : String.toUpperCase(user.labM3TeamCode)
    ```

    For this expression, a value containing only spaces is still a string with characters. If your input can contain whitespace and the destination expects a short code, define how to normalize it and add a preview case for it. Review the expression reference for the specific editor. A function that works in Profile Editor may be unavailable in a group rule, SAML statement, or username format editor.

    [Okta Expression Language reference](https://developer.okta.com/docs/reference/okta-expression-language/) · [Modify attributes with expressions](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-attribute-mappings-expressions.htm)

    ### Calculate a value once for a group rule

    | Editor | What the expression produces |
    | --- | --- |
    | **Profile Editor → Mappings** | A value that fits the destination field, such as text, an integer, an array, or a Boolean. |
    | **Directory → Groups → Rules** | A Boolean that decides membership. It can read stored Okta attributes, test array membership, and use supported group membership checks. |
    | **An app's claim editor** | A value that can be sent to the receiving application. Use the syntax and return type for that claim editor. |

    A group rule cannot run `Convert.toInt()` or `Time` functions directly. In **App to Okta User**, convert trusted numeric text into an Okta integer or map a date comparison to an Okta Boolean. The rule can then use a numeric comparison or test the stored Boolean. Check the source field and its format before mapping. A valid preview shows the calculated result. Check the saved Okta user profile after the integration processes the mapping so you know what value the group rule reads.

    To compare dates, `Time.fromIso8601ToWindows()` converts a timestamp in ISO 8601 format to a comparable numeric value. An ISO 8601 timestamp such as `2026-01-01T00:00:00.000Z` includes a date, a time, and the `Z` designator for UTC. Convert both the input and the cutoff in the mapping. Use an explicit missing-value result and make sure populated inputs are valid timestamps. The stored result changes when the mapping runs, so a calculation in a mapping does not schedule a future membership change by itself.

    [Group-rule expression limits](https://developer.okta.com/docs/reference/okta-expression-language/#expressions-in-group-rules) · [Date comparison in a profile mapping](https://developer.okta.com/docs/reference/okta-expression-language/#time-functions) · [SAML claim expression editors](08-send-and-verify-saml-attributes-and-ws-federation-claims.md)

    ### Identify which username you are changing

    | Username or setting | Where to inspect |
    | --- | --- |
    | Okta login generated on an inbound flow | Open the source integration’s **App to Okta User** mapping and inspect the username row. **Override with mapping** can replace the selected format with a field or expression where supported. |
    | Application username for an assigned user | For apps that expose it, inspect **Sign On → Application username format** and the update setting. Check the username on the user’s app assignment. |
    | Username mapping managed through Profile Editor | For AD, LDAP, and SAML identity provider integrations, inspect the appropriate direction in **Profile Editor**. Follow the integration’s documentation to identify the specific login field. |
    | SAML subject identifier or downstream account username | Inspect the SAML NameID configuration or the receiving account, as applicable. Confirm the target still identifies the intended user. |

    The outbound Profile Editor procedure for automatic app username updates uses **Okta User to App → Override with mapping → userName → Apply mapping on user create and update**. Use the app’s **Sign On** settings when the app exposes username format and timing there. Verify the setting that applies to your integration before changing a profile value. Some apps let end users supply their own credentials, which can block an admin-defined format change.

    Before applying a new username format, check required syntax, collisions, length limits, and what the receiving app uses to identify existing accounts. An updated username on the app assignment proves a change in Okta. Inspect provisioning or a new test sign-in to verify the corresponding result on the receiver.

    [Expressions and app username settings](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-about-expressions.htm) · [Override an inbound username format](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-override-username-format.htm) · [Automatically update an app username](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-auto-update-app-username.htm)

=== "Hands-on Lab"

    --8<-- "manage-profiles-lab-6.md"

=== "Revision"

    Check which editor evaluates the expression and which object it can read. Preserve the exact format of identifiers. Verify changes to the app username independently of the Okta login.

    ### Lesson completion checklist

    - [ ] Identify the difference between source and target values in an expression.
    - [ ] Explain why an expression's preview is not evidence of a target write.
    - [ ] Test a username change without assuming it changes the Okta login itself.

=== "Quiz"

    [Case challenge](#case-challenge) · [Quick checks](#check-your-answers) · [Interview and troubleshooting](#scenario-and-interview-practice)

    Work the case before revealing its solution. For each decision, name the evidence you would use to verify it.

    ### Case challenge

    **A rename creates a collision**

    A transform lowercases names to build app usernames. Two distinct source values produce the same output and one linked receiver already exists. A group rule also uses a converted numeric field.

    1. Which problems need independent fixes?
    2. What identifiers should remain stable during an app rename?
    3. Which inputs are mandatory in the retest?

    <details class="revision-answer">
    <summary>Reveal the worked solution</summary>
    <ol>
    <li>Choose a collision-resistant app username and establish receiver linkage before change. Verify the expression editor and source object for the group field, and persist the supported type for that rule.</li>
    <li>Verify the Okta user ID and intended login, the app username, and the receiving account identifier separately. Confirm the update changed the intended account without creating another.</li>
    <li>A valid standard value, equivalent normalized values that collide, a missing source input, and a rename of a linked account. Check the computed and stored outcomes.</li>
    </ol>
    </details>

    ### Check your answers

    Choose your answers, then select **Check answer** for feedback. Try the written questions before revealing the model answers.

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>1. Two renamed employees transform to the same app username. What do you fix first? <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-1" value="A" data-correct> <span>A. Choose and test a collision-resistant app username mapping</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="B"> <span>B. Disable inbound import permanently</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="C"> <span>C. Set the Okta field to a number</span></label>
    <label><input type="radio" name="lesson-quiz-1" value="D"> <span>D. Change claim formatting only</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>A.</strong> Retain uniqueness at the receiver and verify the account linkage before switching the mapping.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>2. Which inputs should a username transformation test include? <small>(Select all that apply)</small></legend>
    <label><input type="checkbox" name="lesson-quiz-2" value="A"> <span>A. Only names already in their final format</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="B" data-correct> <span>B. Different names that normalize to the same value</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="C" data-correct> <span>C. A missing source component</span></label>
    <label><input type="checkbox" name="lesson-quiz-2" value="D" data-correct> <span>D. An existing linked user&#x27;s rename</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B and C and D.</strong> Check collisions, missing input, and the effect of renaming on an existing receiving account.</p>
    </details>
    </fieldset>
    </div>

    <div>
    <fieldset class="lesson-quiz-question">
    <legend>3. Changing the app username mapping necessarily changes the user&#x27;s Okta login. <small>(Choose one)</small></legend>
    <label><input type="radio" name="lesson-quiz-3" value="A"> <span>A. True</span></label>
    <label><input type="radio" name="lesson-quiz-3" value="B" data-correct> <span>B. False</span></label>
    <button type="button" hidden>Check answer</button>
    <p role="status"></p>
    <details class="revision-answer">
    <summary>Show answer and explanation</summary>
    <p><strong>B.</strong> The app username and Okta login are separate settings. Compare each persisted value and a fresh app sign-in.</p>
    </details>
    </fieldset>
    </div>

    ### Check your recall

    **1. In an inbound mapping, which references can read the incoming department code?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 1">Show answer</summary>
    <p>Use source.departmentCode or appUser.departmentCode when that is the source schema’s variable name.</p>
    </details>

    **2. The source sends `"007"` as an account identifier. Should you map it through `Convert.toInt`?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 2">Show answer</summary>
    <p>Keep it as a string if the leading zeros are part of the identifier. Integer conversion produces 7.</p>
    </details>

    **3. An app assignment shows a new username. Where do you verify that the receiving app uses it?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 3">Show answer</summary>
    <p>Check the receiving account and provisioning result for a connector write, or inspect the identifier sent and accepted during a test sign-in.</p>
    </details>

    **4. Which editor converts the HR text `"12"` to a number for a group condition?**

    <details class="revision-answer">
    <summary aria-label="Show answer to question 4">Show answer</summary>
    <p>Use Convert.toInt in the inbound profile mapping to populate an integer field. Verify 12 on the saved Okta profile, then compare the integer field to the rule's threshold.</p>
    </details>

    ### Scenario and interview practice

    **Troubleshooting scenario.** A username transform is correct for a typical email but two test people produce the same app username. What would you change before rollout?

    <details class="revision-answer">
    <summary aria-label="Show troubleshooting scenario answer">Show answer</summary>
    <p>Choose an input or disambiguation rule that remains unique for the receiving app. Test case folding, missing inputs, and collision examples. Check how an existing receiving account is linked before changing its username.</p>
    </details>

    **Interview question.** A name change should update the app username without renaming the user's Okta login. How do you verify this was configured at the right layer?

    <details class="revision-answer">
    <summary aria-label="Show interview question answer">Show answer</summary>
    <p>Check the app's username mapping or sign-in settings and its update behavior. Compare the Okta login and saved app username separately, then verify a fresh sign-in and the actual account at the receiver.</p>
    </details>
