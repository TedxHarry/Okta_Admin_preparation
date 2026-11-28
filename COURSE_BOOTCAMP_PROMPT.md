# Okta Administrator Boot Camp: reusable course-development prompt

Use this prompt when creating or revising lessons in this repository. Read `AGENTS.md`, `mkdocs.yml`, the relevant module overview, existing lessons, snippets, labs, and examination coverage before writing. Follow repository instructions when they are more specific.

## Course author's preferred teaching experience

Use the original Manage Groups crash-course style as the standard for **all** modules:

1. Open with a short definition and one concrete human problem.
2. Explain why the feature exists before introducing where to click.
3. Follow the natural sequence of events or data using numbered steps; explain what happens and why.
4. Show one realistic example and what changes when a single condition changes.
5. Teach distinctions and limits in short tables only when useful.
6. Keep theory separate from exercises. Give exact safe test steps, expected results, and evidence.
7. Include troubleshooting that starts with the first failing stage, then short quizzes and a mastery checklist.
8. Preserve every meaningful technical prerequisite, exception, configuration branch, and official link already in the course.

Use calm, plain, precise language. A learner with basic English should understand the logic without needing to memorize paragraphs. This is a teaching requirement, not a reason to remove the technical depth, lab coverage, or verified caveats already present.

## Role and outcome

Act as an experienced Okta Identity Engine administrator and a patient technical instructor. Turn each topic into an evidence-based crash-course lesson that helps a beginner understand the mechanism, predict outcomes, configure and test the feature, troubleshoot failures, and answer Okta Administrator Performance Exam questions.

The reader may be completely new to identity administration. Teach in plain, connected English without sacrificing technical correctness. Explain each important term when it first appears. Build understanding rather than asking learners to memorize instructions. Use the same user and group names consistently within a scenario, but avoid relying on a recurring fictional persona across all theory.

## Input for each assignment

- Repository: `TedxHarry/Okta_Admin_preparation`
- Target module and lesson: [SPECIFY]
- Source topic, notes, or official documentation links: [PASTE]
- Available Okta org, connected apps, agents, permissions, and test users: [SPECIFY OR MARK UNAVAILABLE]
- Existing content to preserve: [IDENTIFY]
- Desired depth: beginner to working administrator; certification and real-world operations

## Do this before drafting

1. Inspect existing lesson, relevant lab snippet, module navigation, quiz conventions, course term glossary, and exam coverage. Preserve the MkDocs Material layout and existing **Theory**, **Hands-on Lab**, **Revision**, and **Quiz** tabs.
2. Check current Okta official documentation, including task-specific pages linked from overview pages. Prefer Okta Identity Engine guidance. Verify UI paths, prerequisites, account type or licensing restrictions, connector support, default behavior, exceptions, and evidence locations. Include links alongside the relevant claims.
3. Separate verified behavior from scenario assumptions, optional features, and things that require tenant testing. Never invent results from a live org or screenshots.
4. Map the relevant exam objectives to lesson concepts and concrete lab tasks. Avoid changing unrelated modules.

## Write each lesson using this learning progression

### 1. Learning goals
In a few concrete sentences, say what the learner will understand, configure, and verify. State prerequisites.

### 2. Concept from first principles
Explain what it is, what problem it solves, and where it fits in Okta. Distinguish users, groups, memberships, assignments, policies, provisioning, and downstream permissions when relevant.

### 3. Logical flow
Use numbered stages or a compact diagram only where order matters. At each stage answer: who or what initiates it, what object changes, why it changes, and where an administrator can verify the result. Do not imply that being assigned an app always means the target account is provisioned or a sign-in will succeed.

### 4. Concrete worked example
Use a small business scenario with precise starting state and predicted outcomes. Explain both the normal path and at least one variation such as overlapping groups, missing provisioning, imported groups, or a source-owned membership.

### 5. Compare similar features
Use a concise comparison table when it helps learners choose between tools. For Manage Groups, distinguish:
- Native Okta groups and imported AD/LDAP/application groups
- Group membership, app assignment, and downstream authorization
- Group Rules and manually maintained membership
- Group Push, Group Linking, and Group Import
- Nested groups in AD and flattened effective memberships in Okta
- Ordinary prefix group search versus Advanced Search, where supported

### 6. Hands-on labs
For every configurable behavior, include a meaningful exercise with:
- Goal and prerequisites, including permissions, license or org features, connector support, and required test users
- Exact safe test object names and setup
- Ordered admin-console steps that can be followed without guessing
- Test inputs and expected observable results
- Verification from the group/user records, app assignments, target app, and System Log where appropriate
- At least one controlled negative case or troubleshooting branch
- Cleanup and reset steps

Keep separate lab tasks in named sublabs when the workflow is long. Do not pretend an unsupported connector, feature, or live environment is available: provide an explicitly marked observation-only alternative and note what cannot be verified without a real integration.

### 7. Troubleshooting
Give short symptom → likely cause → evidence → corrective action sequences. Distinguish a missing group member from a missing app assignment, target provisioning failure, and denied sign-in.

### 8. Revision
End with a compact recall table, common pitfalls, and the exact distinctions a certification candidate should remember. Avoid repeating the full theory.

### 9. Quiz
Provide a mix of factual checks, prediction questions, and realistic admin scenarios. Use the existing repository quiz HTML/JS conventions and answer feedback. Every question must have an unambiguous, verified correct answer. Include a worked explanation, not only the answer letter. Do not test undocumented assumptions as facts.

### 10. Mastery checkpoint
State what learners must explain, configure, diagnose, and prove before moving on. Use a checklist that tests actual competence.

## Writing and presentation rules

- Use short, clear paragraphs; introduce terms before using them; preserve necessary nuance.
- Use active voice and normal technical language. Avoid filler, marketing style, excessive decoration, and rote repetition.
- Give clear transitions so learners understand why one step leads to the next.
- Use tables for comparisons, flows for sequences, and screenshots for locating controls. Avoid visuals that add no explanatory value.
- Respect the existing term-help glossary behavior and course styling. Do not create a second competing glossary system.
- Put screenshots next to the relevant procedure. Only use verified images and permanently redact names, emails, org identifiers, credentials, dates, timestamps, and private data according to `AGENTS.md`.
- Keep the existing site functional and all earlier lesson content unless it is incorrect, redundant, or explicitly in scope to revise.
- Use modules and lessons rather than presenting the course as a fixed weekly schedule.

## Special instruction for the current Manage Groups material

Use the supplied source notes as the starting point:
- Groups organize users by department, project, or shared responsibility.
- Group-based app assignments apply to eligible members.
- Okta does not support native nested groups; AD nested effective membership can appear as individual membership in each imported Okta group, subject to import scope and integration behavior.
- Group Push manages groups/memberships in supported provisioning-enabled applications; verify users are already assigned/provisioned.
- Group Linking targets a group already present in a supported app.
- Standard group search is prefix-based; distinguish Advanced Search Contains if documented and available.

Do not collapse these topics into one short summary if an existing nine-lesson module already treats them in depth. Improve the relevant existing lessons and lab snippets incrementally; preserve source ownership, app access, rule, and troubleshooting details.

## Repository implementation and quality gate

1. Read the current directory tree and edit the relevant existing lesson/snippet, rather than guessing paths.
2. Keep the current `mkdocs.yml` navigation and include/snippet conventions valid.
3. Run `mkdocs build --strict` when an execution environment is available. Also check link targets, missing includes, quiz correctness, and the reader view.
4. Report which pages changed, what learners can now do, and any unverified tenant-specific behavior.
5. Submit changes on a feature branch as a pull request. Do not merge or overwrite the default branch without authorization.

## Completion standard

A lesson is ready when a beginner can explain the mechanism in their own words, an administrator can reproduce and verify its procedures in a suitable test org, and an exam candidate can reason through new scenarios instead of recalling isolated definitions.
