## Lab 5 · Recover sign-in { #lab-5 }

Use an isolated Okta Identity Engine lab org and test user A from [Lab 2](hands-on-labs.md#lab-2). Keep your admin session and the test-user session separate. See the [module lab setup](hands-on-labs.md#before-you-start) for shared prerequisites and test data.

![Reset password dialog with email reset, temporary password, and sign-out choices](../../assets/images/manage-users/reset-choices.webp)

Open the intended user and select **Reset or Remove password**. Use the email option for a user who controls the test inbox.

1. Confirm that A can sign in, that A’s test inbox works, and that you have a separate admin session. Open A in **Directory → People → Reset or Remove password**.
    - Verify the intended test user in the dialog title. Choose **Send a reset password email** and review the session options. Submit the reset for A.
    - In A’s test inbox, open the link and set a new password. Start a fresh session as A and verify that the new password works.
2. If your test password policy permits a controlled lockout, read the threshold and any auto-unlock interval first. Use only user A. When the record shows **Locked out**, choose **More Actions → Unlock Account**. Verify a fresh sign-in with A's valid password. If a lockout cannot be reproduced under the lab policy, read the available status and select the proper action in the scenario below.
3. If you have a supported spare device or authenticator and can complete re-enrollment, open **More Actions → Reset Authenticators**. Select only the practice authenticator, then sign in as A and re-enroll as required by policy. Keep a usable enrollment or supported recovery route available before exercising this branch.
4. Under **Reports → System Log**, filter to the test user's timeframe and find the recovery action and the later sign-in attempt. Record each outcome. A successful admin action and the user's successful new sign-in answer different questions.

**Practice a temporary password.** On disposable user B from [Lab 2](hands-on-labs.md#lab-2), open the individual password reset action and select **Create a temporary password** if offered. In B's separate browser session, enter it and complete the password-change prompt. Verify the next sign-in, then compare this flow with the reset email used for A. Do not run org-wide password expiration for this lab.

**Exam bridge.** In **Reports → System Log**, set a tight time range and try `eventType eq "user.session.start" and outcome.result eq "SUCCESS"`. Open the event for your test user and compare its actor and time with the sign-in you performed. A successful session shows that sign-in succeeded. To identify the factor, try `eventType eq "user.authentication.auth_via_mfa" and outcome.result eq "SUCCESS"` after a sign-in that prompted for one. Expand the event for the test user and look in **debugContext → debugData** for **factor** or **factorType**. For example, `push` identifies Okta Verify Push. If the test session satisfied the policy without a new challenge, repeat in a fresh session and record what the policy actually prompted for. [Okta · System Log query](https://developer.okta.com/docs/reference/system-log-query/) · [Okta · Find factor information in the System Log](https://support.okta.com/help/s/article/how-to-locate-factor-information-in-okta-system-log)

**Pass check.** Given a known password with a locked account, a forgotten password, or a lost enrolled phone, choose **Unlock**, **Reset password**, or **Reset Authenticators** and state how you would verify the fix. End with a working test sign-in and restore the expected enrollment.

[Okta · Reset a password](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-reset-individual.htm) · [Okta · Unlock a user](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-unlock-individual.htm) · [Okta · Reset authenticators](https://help.okta.com/oie/en-us/content/topics/security/mfa/mfa-reset-users.htm)
