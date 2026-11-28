## Lab 3 · Import and match users { #lab-3 }

Use an isolated Okta Identity Engine lab org with the People CSV import action and an admin who can import users. The connected extension also requires a supported test integration and access to its source. See the [module lab setup](hands-on-labs.md#before-you-start) for shared prerequisites and test data.

![Import Users from CSV dialog with template link, Browse, Upload CSV, and Next](../../assets/images/manage-users/csv-import.webp)

Use **this template**, select a file with **Browse**, and start validation with **Upload CSV**. Select **Next** after the correct file passes validation.

1. In **Directory → People → More Actions → Import users from CSV**, select **this template** if offered. Keep the header row. Add one test row with first name `Lab`, last name `CSV User`, a fresh email-format username, and an inbox you control. Fill any additional required columns and save the file as CSV.
2. Copy the file and empty the username cell in the copy. Use **Browse → Upload CSV** on the incomplete copy. Read the validation message and stop before importing this copy.
3. Use **Browse → Upload CSV** for the corrected file. After validation succeeds, select **Next**.
4. Leave **Automatically activate new users** off and submit the valid import. Search **People** by the exact username. Confirm one account exists with the expected profile values and that it still requires activation. Use Lab 2 later if you want to activate it.
5. Compare two simulated source records with user A from [Lab 2](hands-on-labs.md#lab-2). One has A’s unique employee ID and a changed last name. The other matches only on display name. An exact, mapped employee-ID rule can propose the first as a match. Compare source identifiers and the intended Okta record before confirming the second.

**Connected extension.** With a supported lab integration, open its **Provisioning → To Okta** settings and review matching and confirmation. Disable automatic confirmation for the exercise if available and safe in the isolated org. Stage an existing match and a new user in the source, run **Import → Import Now**, and compare the proposed results before confirming only the intended records. Record source and Okta identifiers and the outcome. For **Just-in-Time (JIT)**, use a separate eligible user in a configured test directory or identity provider. Check that the account is absent from Okta, perform first sign-in through that source, then verify the new record and its source. Those paths require external systems. The People CSV exercise demonstrates importing from a file.

**Import troubleshooting practice.** In a supported connector, open **Reports → Import Monitoring**, find your run, and follow its **Logs** link if available. For a simulated case, assume an import safeguard paused after a source administrator narrowed the import scope unexpectedly. Record what you would compare before resuming: the old and new source scope, the proposed removal count, and which users or assignments would be affected. Leave safeguards in place for the People CSV exercise.

**App CSV comparison.** On an isolated app that exposes **Import from CSV**, open **Import**, inspect its template, and identify which incoming mapped fields it expects. Compare the template with the People CSV workflow from step 1. If the app only offers **Import Now**, use the documented connected import path for that configuration.

**Pass check.** The CSV user is visible with the expected field values, and you can explain how a connected import could link an existing user instead of proposing a new record. Keep the CSV user only if you need it for further practice.

[Okta · Import from CSV](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-import-users-csv.htm) · [Okta · Match imported attributes](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-matching-imported-users.htm) · [Okta · Add users with JIT](https://help.okta.com/oie/en-us/Content/topics/users-groups-profiles/usgp-add-users-jit.htm)
