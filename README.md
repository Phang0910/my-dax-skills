# my-dax-skills

Claude Code skills for the DAXONET Customer Success team — D365FO / Dynamics day-to-day work.

This repo is both a **plugin marketplace** and the **plugin** itself, so one `marketplace add`
plus one `install` is all it takes on a new machine.

## Install

```
/plugin marketplace add Phang0910/my-dax-skills
/plugin install my-dax-skills@my-dax-skills
```

Then restart Claude Code. Skills are invoked namespaced by the plugin:

```
/my-dax-skills:draft-progress
```

## Check your setup

Run this once after install, and again whenever a skill tells you to:

```
/my-dax-skills:setup-mydaxskills
```

It checks the connectors, the browser and the standard D365FO code — the same for everyone. Custom
code is optional: it lists every project, and you pick the ones you work on, or none. In a
conversation about a ticket, it sets up that ticket's project by itself — you never type a
project. It shows one checklist, does what it can itself, and guides you through the rest. Every other skill sends you here when it finds a missing piece, so
setup steps live in one place.

## What each skill needs

`/my-dax-skills:setup-mydaxskills` checks all of these for you. This table is only so you know what a prompt
is asking for.

| Skill | Needs | If it's missing |
|---|---|---|
| everything | the **Tracker** connector | enable it in Claude settings → Connectors |
| `update-weekly-report`, `kb-this` | the **DAXONET Notes** connector | same place |
| every ticket skill | the **DAXONET Notes** connector, for the project profile | it carries on without it and lists the facts for you to add |
| `raise-ms-support-ticket` | **Claude in Chrome** (optional) | take the guide-pack path instead — it needs no browser at all |
| `analyse-ticket` | **Claude in Chrome** or the built-in browser, for ticket images and SQL Execute; **DAXONET Notes** and **Microsoft Learn** for known answers; for code tickets, the standard and custom code folders ([code setup](skills/setup-mydaxskills/reference/code-setup.md)) | it falls back to the built-in browser on its own; without a browser it asks you to run the SQL and paste the images; setup and data tickets need no code; a code ticket without the code shows you the setup steps in the same run and carries on when you type done |
| `implement-ticket` | **Claude Code** on a dev VM with the **d365fo CLI plugin** (`vs-d365fo-cli-claude-plugin`) and the project's custom code; **SQL JIT** access for dev testing | `setup-mydaxskills` installs the plugin; SQL JIT is asked for when needed, through `Invoke-DevSql.ps1` |
| `handover-uat` | **Claude Docs** (the `docs` skill), SQL Execute in UAT, and the **DAXONET Notes** connector for the project profile | an empty profile gets filled from what it knows; without a browser it asks you to run the SQL |
| `update-es-weekly-sheet` | **Claude Code**, plus the SharePoint folder synced | it checks first and tells you to switch, and gives you one link + **Sync** for the folder; writes go through your desktop Excel |

The two person-scoped skills — `update-weekly-report` and `update-es-weekly-sheet` — default to **you**, resolved from your Tracker account rather than a name baked into the skill. Pass
a name to work on a colleague's behalf. The rest are ticket-scoped: give them a ticket number.

Only `update-es-weekly-sheet` is Claude Code-only — it edits the workbook on your own disk, which Chat and Cowork cannot reach because they run code on Anthropic's servers. Everything else works in Chat and Cowork too, since it all goes through connectors.

## Skills

| Skill | What it does |
|---|---|
| `setup-mydaxskills` | Checks everything the plugin needs on this PC — connectors, browser, standard D365FO code, and optionally the projects' custom code you pick — then sets up what it can and guides you through the rest. Run it by name; it never starts on its own. |
| `analyse-ticket` | Analyses a ticket to its root cause — reads every journal and image, checks known answers, the custom and standard code, and the real data through SQL Execute (UAT first), then proposes the fix, workaround or setup change. |
| `implement-ticket` | Builds the fix for an analysed ticket in the project's code — checks the analysis handover, gets one approval for the plan (names and objects), creates everything through the d365fo CLI with DAXONET naming and a feature switch, checks the project is complete, tests in dev when deployed, and hands over. Never checks in. |
| `handover-uat` | Writes the UAT test document for an implemented ticket as a Claude Doc for a consultant to test from — short, table-based cases with real UAT record IDs, a one-line reason each, and the expected result per feature state, grouped by tester. |
| `draft-progress` | Drafts a short progress/completion note for a Tracker (Redmine) ticket in the house format, shows it with the ticket number for confirmation, then posts it to the ticket. |
| `draft-email` | Drafts a reply email to a customer or vendor in the house style, then hands it back for you to review and send yourself. |
| `draft-acknowledge-email` | Drafts the first-response acknowledgement email for a newly registered support case — confirms the Support Case ID and the assigned consultant, both read off Tracker. |
| `draft-closing-email` | Drafts the final ticket-closure email for a resolved support case, in the DAXONET closure format, with the consultant hours taken from Tracker rather than the template. |
| `draft-follow-up-email-chaser` | Drafts the chaser email on a case the customer has gone quiet on — picks the 1st/2nd follow-up, the 3rd that warns of closure, or the system-behaviour archive request, recommending the stage from the ticket's journals. |
| `draft-follow-up-email-progress` | Drafts the progress-update email on a case still sitting on our side — where we are, and when the next update lands. |
| `raise-ms-support-ticket` | Raises a Microsoft support request in the Power Platform admin center — drafts the description and the answers Microsoft will ask for, gets them approved in one question, then either hands you the pack to file yourself or drives Chrome and submits it, and writes the Microsoft ticket number into the Tracker ticket's Principal Case # field. |
| `close-ticket` | Closes a resolved Tracker ticket — sets the status, picks the Root Cause from the dropdown, writes the Resolution in the internal house style, and stamps today as the Resolution Date. The natural next step after `draft-closing-email`. |
| `update-weekly-report` | Owns the Customer Success Weekly Report in DAXONET Notes for a given week — creates that week's doc if there isn't one, otherwise rewrites the existing one, including any change you ask for by name. |
| `update-es-weekly-sheet` | Fills a week's column in the ES Weekly Update team tracker spreadsheet from the Tracker — splits your open issues across the In Progress / In Review / Closed rows and writes the per-ticket Excel cell notes. |
| `kb-this` | Writes a knowledge base article about a resolved case and publishes it to DAXONET Notes under the customer's KB page, in the house format. |

### setup-mydaxskills

One command that answers "is this PC ready?". It runs every check first, then shows a single
checklist — ✅ ready, ❌ missing or sign-in needed, ⏸ optional, ➖ checked by its own skill — with
a summary line on top and a **Fix** column that says who does each fix. You pick which item to
fix; choosing it is your agreement. It re-checks the item when done and offers the next one.

It checks the Tracker, DAXONET Notes, Microsoft Learn and Microsoft 365 connectors (a cheap read
call each, so "connected but signed out" shows as such), Claude in Chrome and the built-in browser,
and — in Claude Code — the standard code in `C:\D365Std`. Those are the required rows.

Custom code is a separate, optional list: one row per project in the project map, showing which
are already set up. You can set up any of them, several, or none — the plugin is ready either way,
and `analyse-ticket` offers a project's setup when a ticket for it comes in. When the
conversation already has a ticket, that ticket's project becomes a required row, matched from its
Tracker project, so you never type it.

**Claude does:** the checks, extracting `D365Std.zip` to `C:\`, installing Git with winget, cloning
a Git project, the TFVC download without Visual Studio, and asking for folder access.
**You do:** sign-ins, connecting connectors, the Chrome extension, the zip download link, approving
folder access, and — on a Visual Studio machine — **Get Latest Version** in Source Control Explorer.

For TFVC without Visual Studio, the bundled
[`Get-TfvcLatest.ps1`](skills/setup-mydaxskills/scripts/Get-TfvcLatest.ps1) uses a read-only token that you
save once **in your own terminal** — the token never enters the chat. The manual steps for
everything are in [`code-setup.md`](skills/setup-mydaxskills/reference/code-setup.md).

### analyse-ticket

**Before first use**, run `/my-dax-skills:setup-mydaxskills`. The skill first sorts the ticket: setup
and data tickets skip the code. When a code ticket's project has no custom code on this PC yet, it
shows you the setup steps in the same run and carries on when you type done.

Takes a ticket from "what is wrong" to a proven root cause and a proposed action, and stops there.
Building the fix, the customer email and closing the ticket are the other skills.

It reads the whole ticket. Text-only tickets come straight from the Tracker connector. Images and
files open in **Claude in Chrome**, or the built-in browser if Chrome is not connected — the
connector cannot see them, and on #19264 the first clue was in a screenshot.

It checks for a known answer first (DAXONET Notes KBs, Microsoft Learn), then reads the
project's extensions and the standard code on the symptom path, and asks early for setup
screenshots.

Data is checked in **UAT first** through SQL Execute. Only when UAT does not have the ticket's
records does it ask whether to check production — read-only, and only with your yes. It asks once
whether you run the SQL or it does. Every query is one statement, checked against the AOT first,
and labelled with its environment.

Every finding carries an evidence level — hypothesis, supported, reproduced, confirmed. A cause
is "reproduced" only when the symptom was produced on purpose in UAT, and "confirmed" only when
the opposite test also passed. Colleague conclusions in the journals start as hypotheses and are
checked again.

The output is written for a functional consultant: Problem / See it / Cause / Fix / Next step
first, then Why it happens, a UAT test when the cause is not proven yet, the options, and a short
For the developer block that `implement-ticket` builds from.

### implement-ticket

Builds the fix that `analyse-ticket` chose. It checks the handover against the current code
first, then sends **one plan to approve**: the VS project, feature class, label file, and a table
of every object it will create or modify. Names follow
[`conventions.md`](skills/implement-ticket/reference/conventions.md); the prefix comes from the
project map. Nothing is created before you approve.

All AOT work goes through the d365fo CLI. A bundled check
([`Test-ProjectCompleteness.ps1`](skills/implement-ticket/scripts/Test-ProjectCompleteness.ps1))
confirms every element and label `.txt` is in the project, no folder is empty, and new files are
pending adds. It builds and deploys only when you ask, and never checks in.

After a dev deploy it tests with the feature on and off, through a saved SQL JIT connection
([`Invoke-DevSql.ps1`](skills/setup-mydaxskills/scripts/Invoke-DevSql.ps1)): you save it once in
your own PowerShell; one read-only SELECT per run, rolled back, 200-row cap, expires after 8
hours. When dev cannot test the case, it tells you to check in and test in UAT.

### handover-uat

Writes the test document a consultant follows in UAT, as a Claude Doc you share with them. It
reads `implement-ticket`'s handover and the **project profile**, finds real records in UAT with
SQL Execute (a record on the changed path, plus a known-good one to copy values from), and reads
the code so the steps pass every check.

The Doc is short and table-based: two sentences on what changed, a *Pre-conditions* table
(environment, where to switch the feature, the date the test data was confirmed), one cases
section per tester (one section for most tickets; D365 and mobile get their own when both test),
each case a table row with its data, a one-line reason and the expected result per feature
state, and a troubleshooting table from the profile's common UAT blockers.

### Project profiles — each project's memory

Every customer project has a **Project profile** page in DAXONET Notes:
`Projects > <Project> > Project profile`. It holds environment URLs, UAT refresh date, SQL
Execute links, common UAT blockers, known setup and how the customer works. Every ticket skill
reads it once it knows the project, and adds each project-wide fact it confirms, so the whole team
shares one memory per project. Anyone can open the page and correct a line. How skills read and
update it: [`project-profile.md`](skills/analyse-ticket/reference/project-profile.md).

### draft-progress

Writes up what you just did, in the short format that suits a PM or functional consultant —
what changed, the user-facing message, the feature gate, and anything deliberately left alone.
No element lists, no file paths, no build logs.

It resolves the ticket number from context (conversation, project folder name, handoff doc),
reads the ticket back to show you its subject, and **always** asks before posting. Nothing
reaches the Tracker until you confirm.

Requires the Tracker MCP server to be connected.

### draft-email

Writes a reply in the way the team actually writes to customers — short, plain labels
(`What is needed:`, `Steps:`, `To confirm:`), menu paths as `A > B > C`, closing on
`Do let me know if you have any further questions.`

It reads the existing thread off the Tracker ticket first, so it picks up the real recipient
list and the exact subject line — including the `[#id]` prefix that files the reply back into
Tracker. It answers every question the other side asked, and adds a verification step so the
thread does not bounce back unverified.

**It never sends.** The draft comes back in chat for you to review. It can save an Outlook draft
if you ask, but sending is always yours.

Tracker MCP for reading the thread; Microsoft 365 MCP only if you want the Outlook draft.

### draft-acknowledge-email

Writes the opening acknowledgement — the email that tells the customer their request is
registered and gives them the reference they will quote for the rest of the case. Two detail
lines only, `Support Case ID` and `Assigned Consultant`, as one compact block, first names only.

It reads both values off the Tracker ticket rather than the user's summary, since being wrong
about them is the only way this email can fail. If the ticket has no assignee yet it asks instead
of guessing, and it flags the cases where a first response would look odd — replies already
traded on the thread, or a requester who is not the ticket author.

Deliberately says nothing about the issue itself. No ETA, no first findings, no questions — that
is the next email, drafted with `draft-email`.

**It never sends.**

Requires the Tracker MCP server.

### draft-closing-email

Writes the final closure email for a resolved case, in the format actually in use: the detail
block (`Support Case ID`, `Reported By`, `Consultant Assigned`, `Summary of Resolution`,
`Consultant Hours`) as one compact run with no blank lines, first names only, signed off
`Best Regards,` plus your own first name.

Two things it does that save a round trip. It reads `spent_hours` off the Tracker ticket instead
of trusting the placeholder figure that circulating copies of the template carry, and it keeps
the Summary of Resolution to one plain-language sentence — no class names, environments or
deployment detail.

It also reads the last few journals before drafting and flags when closure looks premature — a
data fix not yet run, a deployment still unscheduled, or a customer question that was only
answered on a call. It still shows you the draft; it just tells you what it noticed.

**It never sends.**

Requires the Tracker MCP server.

### draft-follow-up-email-chaser

Writes the chaser for a case awaiting the customer's reply. Three standing templates: **A** for
the first follow-up (the next working day after the resolution went out) and the second (three
business days later), **B** for the third, which adds `otherwise we'll proceed to set this case to
close`, and **C** for cases whose answer was "this is system behaviour" and which we want
archived.

It counts the chasers already on the ticket and recommends the stage, so you do not have to read
back through the journals — you still choose. It also flags when the chaser is the wrong email:
the customer already replied and is waiting on us, the gap is too short, or we are the ones
holding an open commitment. After Template B the next step is `draft-closing-email`, not a fourth
chaser.

**It never sends.**

Requires the Tracker MCP server.

### draft-follow-up-email-progress

The other half of the follow-up pair. `draft-follow-up-email-chaser` chases a customer who has gone
quiet; this one goes out when **we** are the ones holding the case — a fix in UAT, a vendor reply
pending, a deployment scheduled — and they are waiting on us.

Takes the ticket number and a plain description of what has moved: `/draft-follow-up-email-progress 19119 fix is built,
now in UAT`. One template, no stage counting. The progress line stays to one
to three sentences in plain English, and `Target next update:` defaults to the third working day
from send unless the work itself names a date — a deployment window or a vendor ETA wins over the
counter.

It flags when this is the wrong email: nothing has actually moved, the customer is sitting
unanswered, the work is finished (that is `draft-closing-email`), or we are about to re-promise a
date we already missed.

**It never sends.**

Requires the Tracker MCP server.

### raise-ms-support-ticket

Files a Microsoft support request without you having to hold the whole case in your head in front
of a form that times out.

**It drafts first and asks once.** Before anything opens, you get the pack: the portal URL, the
description block ready to paste, and the questions Microsoft is going to ask with the recommended
answer for each — Power Platform Administration, Technical, Severity B, grant diagnostic consent —
the reason in a clause rather than a paragraph. Headed *likely asks, not a script*, because the
Support agent pane makes up clarifying questions per case.

Then one question — *does this look right, and how do you want it filed?* — which approves the
content and picks the path in the same click. Both options come with their cost as well as their
upside, because neither is the right answer every time:

**"Give me the guide, I'll proceed myself."** No setup and you see every screen before it happens
— you do the clicking, but paste it anything that blocks you and it answers. It gets out of the
way and lets you work at your own pace with no round-trip per click. The better path when you
already know the wizard.

**"You fully drive it for me end to end."** Hands-off — it fills the form in, submits, and writes the
case number to Tracker; you just sign in to the portal. It checks whether **Claude in Chrome** is
already connected *before* offering this, so it never quotes you a setup cost you do not owe. If it is not connected it sets up what it can and hands you only what is physically
yours — one link, two clicks — then detects the connection rather than asking whether you have
done it yet. If it still does not come up, it drops you to the guide instead of looping.

**In Path B the approval is the whole gate**, since nobody sees the form before Microsoft does.
So one rule carries it: anything the portal asks that the approved pack does not answer **stops
the flow** — it shows you the question and waits, rather than deciding on your behalf. After
submitting it reports what actually went in, and flags any value that differs from what you
approved.

It never asks you to describe what happened in words; a screenshot is the page, your description
is not. **It never signs in** — that is always you. Material comes from the conversation you are
already in plus the Tracker ticket, and anything it cannot find is left **blank**. No
questionnaire.

Afterwards the ticket number goes into the Tracker ticket's Principal Case # field (`cf 43`), the
only field it touches — read off the confirmation page and written straight through if it drove,
echoed back for your confirmation if you filed it yourself and typed it. Then it stops; chasing
Microsoft's reply is the email skills' job.

Always PPAC, never Lifecycle Services. Needs the Tracker MCP; the `claude-in-chrome` extension is
Path B only.

### close-ticket

Closes the ticket the way it is supposed to be closed — status, **Root Cause**, **Resolution** and
**Resolution Date**, in one update, rather than a status change that leaves the reporting fields
empty.

It recommends a Root Cause from the nine dropdown values with a reason drawn from the ticket, then
asks you to confirm it, since an unconfirmed dropdown value is the kind of thing that quietly
skews a quarter's reporting. For the Resolution it starts from the Summary of Resolution
`draft-closing-email` produced, but keeps the technical specifics that email drops — the number
sequence, the table, the fact that the fix was a SQL update in the notes — because this field is
the internal record, not the customer's copy.

It reads the field ids directly (`cf 7`, `cf 52`, `cf 53`) rather than calling
`list_custom_fields`, which needs admin and errors on this account, and it touches nothing else —
no `done_ratio`, no reassignment, no note.

It also flags a premature close before showing you the values: work still outstanding, an
unanswered customer question, or a case still waiting on Microsoft with the Principal Case # open.
`Rejected` is handled as its own path — Root Cause only, no Resolution, since nothing was resolved.

**Nothing is written until you confirm**, and the confirmation shows the ticket number and subject.

Requires the Tracker MCP server.

### update-weekly-report

Owns one week's Customer Success Weekly Report in DAXONET Notes. You never pick between writing and
updating: if that Friday has no doc it creates one, and if it does it rewrites it.

Updating curates rather than appends — it re-pulls the week, folds in what landed since, and drops
what the Tracker no longer supports, so sections stay inside the template's counts. Name a week and
a change ("in the 28 August report, add the Luvata RAF fix") and it edits that report instead of
starting a new one.

### update-es-weekly-sheet

Writes one week's column on your sheet in `ES Weekly Update_Customer Success Team.xlsx` (the
SharePoint-synced team tracker, not the Notes report). It pulls your open Tracker issues, asks you
to confirm the real status of every Subtask — Redmine cannot express "In Review" on a subtask — and
then writes both the counts and the per-ticket cell notes.

First run, once per person: install this plugin, enable the Tracker connector, and click **Sync**
on the SharePoint folder (that click is what puts the workbook on your disk). Then open Claude Code
in that synced folder and run the skill.

The rest is automatic. It finds the workbook wherever OneDrive has put it, whatever your username.
If it is not synced yet, it gives you one link and one button — the toolbar's `⋯` then **Sync** —
and then waits and checks for itself, so you are not asked to confirm anything.

Writes go through your desktop Excel (the bundled `es_write.ps1`), with the workbook open from
SharePoint and AutoSave on. Excel co-authors: it sends only the changed cells and merges whatever
teammates are editing at the same moment, so nobody's update overwrites anyone else's, and you can
keep the workbook open throughout. The synced file on disk is only read — last week's notes come
from it via the stdlib-only `xlsx_notes.py`, since the SharePoint connector cannot see notes.

### kb-this

Turns a resolved case into a KB article and publishes it to DAXONET Notes as a child of the
customer's KB parent page (for Panasonic, the `PANASONIC` page).

It reads *every* existing KB under that page before drafting, because the house format is adaptive
— only **Date Resolved** and **Resolved By** appear in all of them, and the rest of the metadata
table is fitted to the subject. The oldest Panasonic article uses a shape that was superseded two
hours after it was written, so inferring the template from one article gets it wrong.

Encodes the rest of what went wrong doing this by hand: `Reported by` is omitted rather than left
as a placeholder, titles are capped at 100 characters, `list_documents` rejects a `collectionId`
so the corpus has to be found by full-text search and filtered offline, and oversized search
results are parsed from the saved file instead of retried smaller. Credentials that surfaced during
the investigation never reach the article.

Both are `disable-model-invocation`, so they only run when you invoke them by name.

## Adding a skill

Create `skills/<name>/SKILL.md` with frontmatter:

```markdown
---
name: <name>
description: <when Claude should use this skill>
---
```

End the skill with the standard `## Missing setup` section (copy it from any existing skill), and
add any new connector, tool or folder it needs to the checks in `skills/setup-mydaxskills/SKILL.md`. Setup
steps live only in `setup-mydaxskills`; skills point to it.

Then **bump `version` in `.claude-plugin/plugin.json`** — this step is not optional. The plugin
cache is keyed by version (`~/.claude/plugins/cache/my-dax-skills/my-dax-skills/<version>/`), so
if the version is unchanged, `marketplace update` refreshes the marketplace metadata but never
re-extracts the plugin. The new skill is pushed, present in the repo, and still invisible in
Claude Code.

Commit and push, then on each machine:

```
/plugin marketplace update my-dax-skills
```

and restart Claude Code. To confirm it landed, check that a directory for the new version exists
under the cache path above and contains your skill.
