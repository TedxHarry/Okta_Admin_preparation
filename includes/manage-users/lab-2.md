## Lab 2 · Create and activate users { #lab-2 }

Use an isolated Okta Identity Engine lab org, an admin who can create and activate users, and two different email addresses or aliases you control. Use a separate browser session for each test sign-in. See the [module lab setup](hands-on-labs.md#before-you-start) for shared prerequisites and test data.

![Activation dropdown with Activate now and Activate later](../../assets/images/manage-users/activation-choices.webp)

Select **Activate later** for the staged account in this lab. Select **Activate now** for the user who should begin setup immediately.

1. Open **Directory → People → Add Person**. Use the default **User** type where shown. Enter first name `Lab`, last name `User A`, a unique email-format username, and the primary email of a test inbox you control. Leave optional groups empty.
2. Open **Activation**, select **Activate later**, and select **Save**. Find A by exact username in **People**. The account should show **Staged**.
3. Select **Add Person** again. Enter last name `User B`, a different username, and another test inbox. Select **Activate now** and leave **I will set password** clear if offered. Save and check B’s inbox.
4. Use B’s separate browser session to complete the offered setup and any required enrollment. Sign in as B and verify the account in **People**.
5. In **People**, find A and select **Activate** in the **Status** column. Confirm **Activate User**. Check A’s test inbox, finish the offered setup, and sign in using A’s separate browser session. If the message is missing, check the saved address and spam before using an available resend action.
6. Compare the two users’ statuses at creation, when activation started if you observed it, and after successful sign-in. The intermediate status depends on which setup steps the user still needs to finish.

**Pass check.** Both users can sign in and you can explain which account needed an extra admin action to start activation. Keep A and B for the next labs.

**Optional comparison.** Create a separate disposable user with **Activate now → I will set password**. Keep **User must change password on first login** selected if offered. Check the recorded status, then sign in as that user and record the password-change prompt. Use the approved secure handoff for any temporary credential. For bulk activation practice, open **People → More Actions → Activate**, inspect how **Activate Selected** limits scope, then exit without changing other accounts.

[Okta · Add users manually](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-add-users.htm) · [Okta · Activate user accounts](https://help.okta.com/oie/en-us/Content/topics/users-groups-profiles/usgp-activate-user-account.htm)
