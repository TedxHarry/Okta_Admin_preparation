## Lab 1 · Read a user record { #lab-1 }

Use an Okta Identity Engine lab org and an admin account that can view a training user and its assignments. This lab is read-only. If People has no training user, create one in [Lab 2](hands-on-labs.md#lab-2), then return here. See the [module lab setup](hands-on-labs.md#before-you-start) for shared prerequisites and test data.

![People page with Add person, Reset passwords, More actions, and username search](../../assets/images/manage-users/people-toolbar.webp)

Open **Directory → People**. Use the search box for a single account and **Advanced search** to narrow the list.

1. Open **Directory → People**. Type the training user’s exact username and press Enter. Select the matching row.
2. Open **Profile**. Compare **Username** and **Primary email**. Record the user type if it is displayed. Return to **People** and note the status in the matching row.
3. Open the **Status** filter and select a status that excludes the training account. Confirm its row is absent. Clear the filter and search again. The same record should return.

    ![Advanced search filter with Choose field and Value](../../assets/images/manage-users/advanced-search.webp)

    For a second lookup, open **Advanced search → Choose field**. Select an available user field, choose the comparison, enter a known test value, and select **Search**. Clear the filters after the test.
4. On the same user record, open **Groups** and **Applications**. Record one membership and one assignment, or record that the app list is empty. If an app is listed, open **Applications and Resources → Applications → that app → Assignments**. Compare **People** and **Groups** to see how the user receives it.
5. Write a two-sentence ticket update. Give the alias, observed status, and the view you would check next for a missing app.

**Pass check.** You can find the same record with the status filter cleared and distinguish a user's account state from their app assignment. This exercise makes no configuration changes.

**Try one more ticket.** You can view the user but cannot see **Suspend**. Identify where you would check your admin role and scope. Compare a Help Desk Admin's recovery permissions with the permission needed to suspend a user.

[Okta · Manage users](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-people.htm)
