# Module 5 · Behavior Detection

Learn how Okta decides whether a sign-in context is familiar, how an app policy uses that signal, and how to prove which rule applied. Behavior Detection accounts for **30% of Part II** in the Okta Administrator Performance Exam study guide. [Official study guide](https://certification.okta.com/page/administrator-performance-exam-study-guide)

[Start Lesson 1 · Behavior Detection and Okta Verify](../week-05-behavior-detection/lessons/01-understand-behavior-detection.md){ .md-button .md-button--primary }

Open each lesson's **Theory** tab first. Use **Quiz** to test your understanding. Then complete the guided **Hands-on Lab** tabs in order and attempt the independent practice cases.

## Start with one sign-in

An employee signs in from an unfamiliar browser. Okta can evaluate the new context, but the applicable app authentication policy determines whether the attempt requires another authenticator.

**Follow the logic:** User starts a sign-in → group and application policy are identified → the policy checks rule order and behavior condition → Okta challenges, allows, or denies according to that rule → the System Log records the relevant result.

**What to prove:** Which app policy and rule matched, what the behavior result was, what authenticator was required, and whether the sign-in succeeded. A visible challenge alone does not identify the behavior that caused it.

Work from [Lesson 1](../week-05-behavior-detection/lessons/01-understand-behavior-detection.md) through the comparison tests and evidence review.

## Lessons

1. [Understand Behavior Detection and enroll Okta Verify](../week-05-behavior-detection/lessons/01-understand-behavior-detection.md)
2. [Configure a group-scoped behavior rule](../week-05-behavior-detection/lessons/02-configure-a-group-scoped-behavior-rule.md)
3. [Modify the Catch-All Rule](../week-05-behavior-detection/lessons/03-modify-the-catch-all-rule.md)
4. [Test the policy and read the System Log](../week-05-behavior-detection/lessons/04-test-the-policy-and-read-the-system-log.md)

## Hands-on and practice

[Start the end-to-end Behavior Detection project](behavior-detection/behavior-detection-project.md){ .md-button .md-button--primary }

- [All hands-on labs](behavior-detection/hands-on-labs.md) has four guided exam exercises and an optional lab for combining behavior signals and resetting user history.
- [Practice use cases and capstone](behavior-detection/practice-use-cases.md) has an independent configuration exercise, two troubleshooting exercises, and an offline evidence drill with answers.
- [Exam objectives and official reading](behavior-detection/source-and-lab-plan.md) maps each study-guide task to the lesson, lab, and evidence.

Use an Okta Identity Engine test org, two test users, a phone with Okta Verify, and access to the Admin Console and System Log. Confirm Adaptive MFA is available for app sign-in behavior conditions before starting configuration. [Okta prerequisites for behavior conditions](https://help.okta.com/oie/en-us/content/topics/security/behavior-detection/add-behavior-app-signon-rule.htm)
