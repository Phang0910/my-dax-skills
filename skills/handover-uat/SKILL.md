---
name: handover-uat
description: Write the UAT test document for an implemented Tracker ticket — test cases with real UAT record IDs, exact steps, and expected results with the custom feature on and off — as a Claude Doc a consultant tests from. Use when the user asks for UAT test cases, a UAT test script or test document for a ticket, usually after implement-ticket.
argument-hint: "[ticket no]"
---

# handover-uat

Write the **test document** a consultant follows to test a ticket's fix in UAT. The user shares it
with the consultant. Stop when the user has the Doc link.

**Done when** the Doc exists, every test case in it uses records found in UAT in this run, and
every case has an expected result for the feature **on** and **off**.

**Reader of the Doc:** a functional consultant. Write in functional words (screens, documents,
fields, buttons) and ASD-STE100 style: short sentences, active voice, one term per thing, menu
paths as `A > B > C`, D365 names copied exactly.

## What the user sees

Show only checkpoint questions (a sign-in, a missing fact, all in one message) and the hand-back
in Step 5. Keep your queries, code reading and record searches to yourself. Mention only what the
user must do.

## Step 1 — Read the handover

Take `implement-ticket`'s handover from this conversation. Without one, read the ticket with
`mcp__claude_ai_Tracker__get_issue` and use the latest implementation note in its journals.

From it, note: what the fix changes (functional words), the changed objects, the feature
(ticket number and display name), whether a DB sync is needed, and the dev test result.

**Done when** you can state the changed behaviour in one sentence, and you know the feature.
No implementation found → stop and suggest `/my-dax-skills:implement-ticket`.

## Step 2 — Read the project profile

Read `C:\D365Std\projects\<Project>.md` — the format and rules are in
[`../analyse-ticket/reference/project-profile.md`](../analyse-ticket/reference/project-profile.md).
It gives the UAT URL, legal entity, SQL Execute URL, refresh date and **common UAT blockers**.

No profile → create it from the format, filled with what you know from this conversation, the
project map and memory. Ask the user only for the UAT URL if you cannot find it.

## Step 3 — Find the test data in UAT

Use SQL Execute in **UAT**, read-only, as `analyse-ticket` does
([`../analyse-ticket/reference/sql-execute.md`](../analyse-ticket/reference/sql-execute.md)).
Ask once whether the user or you runs the queries.

For each test case, find:

- **a record that goes through the changed path** — the case the fix is for;
- **a known-good record of the same type** — copy its values (dimensions, vendor or customer,
  item, site) into the steps, so the test does not stop on unrelated validation;
- **the setup the path reads** (parameters, policies, feature-related setup), so the
  document states it.

Read the code on the path (the changed objects, plus the mandatory fields, workflow stages and
lookups of that document type) so the steps pass every check the system makes.

**Done when** every planned test case has record IDs that exist in UAT now. Records created
before the UAT refresh date are gone; check that date in the profile.

## Step 4 — Write the test document

Create it as a Claude Doc with the docs skill (`anthropic-skills:docs`). Title:
`UAT test — #<ticket> <short subject>`. Structure:

```
# UAT test — #<ticket> <subject>

<One paragraph: what changed, in functional words, and which feature switches it.>

## Before you test
1. The change is deployed to UAT: <how to see it — a new field, a menu item, or the feature in the list>.
2. <DB sync: "Run a database sync" / "No DB sync needed">.
3. The feature switch: System administration > Setup > Custom feature management
   (per-company features: Custom feature management by company). Find <ticket> – <display name>.
   Each test case says whether it needs the feature on or off.
4. Setup that the tests rely on: <parameter = value, as checked in UAT>.

## Test cases
| # | Type | What it proves |
| 1 | Positive | … |
| 2 | Negative | … |
| 3 | Regression | … |

### Case 1 — <title>
Data: <record IDs, values copied from <known-good record>>
Steps (feature ON):
1. Go to <A > B > C>.
2. …
Expected: <result>.
Evidence: <screenshot of … / the value of … >.
Feature OFF: repeat steps 1–n. Expected: <the old behaviour>.

## Troubleshooting
| You see | Do this |
<common UAT blockers from the profile that this path can hit>
```

- **Positive** cases prove the fix; **negative** cases prove invalid input is still blocked;
  **regression** cases prove nearby paths (other options of the same dialog, other document
  types the changed object serves) behave as before.
- Every case has the feature **on** and **off** results.
- Steps are exact: menu path, button names, field values, record IDs. One action per step.

**Done when** every case has data, exact steps, an expected result for on and off, and evidence
to capture.

## Step 5 — Hand back and update the profile

Add every new UAT blocker or setup fact you found to the project profile.

Then reply with the Doc link and one or two lines: how many cases of each type, and anything
the consultant must set up first.
