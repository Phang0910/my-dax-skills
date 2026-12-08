---
name: handover-uat
description: Write the UAT test document for an implemented Tracker ticket — short, table-based test cases with real UAT record IDs, a one-line reason each, and the expected result per feature state — as a Claude Doc the testers work from. Use when the user asks for UAT test cases, a UAT test script or test document for a ticket, usually after implement-ticket.
argument-hint: "[ticket no]"
---

# handover-uat

Write the **test document** the testers follow to test a ticket's fix in UAT: usually a
functional consultant, sometimes also a mobile or integration developer. The user shares it with
them. Stop when the user has the Doc link.

**Done when** the Doc exists, every test case in it uses records found in UAT in this run, and
every case has an expected result for each feature state its tester runs.

**Reader of the Doc:** the tester. Write in functional words (screens, documents, fields,
buttons) and ASD-STE100 style: short sentences, active voice, one term per thing, menu paths as
`A > B > C`, D365 names copied exactly.

## What the user sees

Show only checkpoint questions (a sign-in, a missing fact, all in one message) and the hand-back
in Step 5. Keep your queries, code reading and record searches to yourself. Mention only what the
user must do.

## Step 1 — Read the handover

Take `implement-ticket`'s handover from this conversation. Without one, read the ticket with
`mcp__claude_ai_Tracker__get_issue` and use the latest implementation note in its journals.

From it, note: what the fix changes (functional words), the changed objects, the surfaces it
touches (D365 screens, mobile app, an API), the feature (ticket number and display name), and the
dev test result.

**Done when** you can state the changed behaviour in one sentence, and you know the feature.
No implementation found → stop and suggest `/my-dax-skills:implement-ticket`.

## Step 2 — Read the project profile

Read the project's **Project profile** in DAXONET Notes — how to find, create and update it is in
[`../analyse-ticket/reference/project-profile.md`](../analyse-ticket/reference/project-profile.md).
It gives the UAT URL, legal entity, SQL Execute URL, refresh date and **common UAT blockers**.

An empty profile → fill it with what you know from this conversation. Ask the user only for the
UAT URL if you cannot find it.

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

Plan the cases first: **positive** cases prove the fix, **negative** cases prove invalid input is
still blocked, **regression** cases prove nearby paths (other options of the same dialog, other
document types the changed object serves) behave as before. The types guide your coverage; the
Doc does not print them.

Group the cases by **tester**: one section per person or surface that tests them (the D365
consultant, the mobile developer, an integration caller). Most tickets have one group, so the Doc
has one cases section and no tester table. Ask the user who tests which surface only when the
fix spans more than one.

Create the Doc with the docs skill (`anthropic-skills:docs`). Title
`UAT test — #<ticket> <short subject>`. The layout is **tables first**: every fact sits in a
table row or a one-line note, every table has header text, and a step that every case shares is
written once per section.

```
# UAT test — #<ticket> <subject>

<Two sentences: what changes, in functional words; the feature **<ticket> – <display name>**;
feature off = the old behaviour.>

## Pre-conditions
| Item | Detail |
| Environment | UAT – <URL>, legal entity **<LE>** |
| Feature switch | System administration > Setup > Custom feature management > **<ticket> – <display name>**. <Which cases run with the feature ON first, then OFF.> |
| <Setup the path reads> | <parameter = value, as checked in UAT> |
| Test data | Confirmed in UAT on <DD/MM/YYYY>. If any data or status has changed since then, find new suitable data before testing. |

| Tester | Cases | Where |          <- only with more than one tester group
| <name> | 1–6 | <surface> |

## Cases <a–b> – <surface> (<tester>)
<One line for the record the cases share, if they share one.>
| Screen | Path |                    <- only when the section uses more than one screen
**Steps (every case):** <A > B > C> > <action> > read the result.
| # | Screen | <data columns: order, item, serial, new value…> | Why | FEATURE ON | FEATURE OFF |
**Blocked message:** *<exact text>*
**Note:** <only what the next case depends on, e.g. change the value back after a saved edit>

## Troubleshooting
| You see | Do this |
<common UAT blockers from the profile that this path can hit>
```

- **Why** is a short justification: the data fact that makes the case pass or fail
  ("Delivered before, but for another item (HPI-588J7B)").
- **Feature columns follow the tester's access.** The D365 consultant can switch the feature, so
  their cases get FEATURE ON and FEATURE OFF columns. A tester outside D365 (a mobile developer,
  an integration caller) cannot switch it and tests the fix with the feature ON only: their cases
  get one **Expected** column with the feature-ON result, and their section says nothing about the
  feature. The Pre-conditions feature-switch row names only the D365 cases.
- **An API caller** gets a `Field | Value` table: Request, Body (values from the case table), what
  each flag means, and the Accepted and Blocked responses.
- Steps are exact: menu path, button names, field values, record IDs.
- Leave out what only the developer acts on (DB sync, deployment, build). The Troubleshooting row
  "<ticket> is not in Custom feature management → the change is not deployed, tell the developer"
  covers deployment.
- Dates in the Doc read DD/MM/YYYY.

**Done when** every case row has data, a Why, and an expected result for each feature state its
tester runs, and every table has a header row with text.

## Step 5 — Hand back and update the profile

Add every new UAT blocker or setup fact you confirmed to the project profile in Notes.

Then reply with the Doc link and one or two lines: how many cases each tester has, and anything
they must set up first. With a tester outside D365, remind the user to switch the feature ON
before that tester starts.
