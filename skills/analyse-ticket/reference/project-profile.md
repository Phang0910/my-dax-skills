# Project profile — the project's memory

Every customer project has one **Project profile** page in DAXONET Notes. It holds the facts every
ticket of that project needs, so no skill and no colleague has to find them again. The whole team
reads and updates the same page.

```
Notes > Projects > <Project> > Project profile
```

- Collection **Projects**: `8ffd9631-0595-49fe-8093-ad1900574b5e`
- `<Project>` is the project map's short name (`C:\D365Std\CLAUDE.md`), matched from the ticket's
  Tracker project.

| Project | Project page id | Project profile id |
|---|---|---|
| JXM | `8d537ab3-7c00-4f07-b6cd-17541cad5810` | `460954d0-c8c0-41fd-b5ea-c61ba10a8b81` |
| Luvata | `6bec84c4-ecd5-4c5a-be7c-4de834bb465a` | `2e1dfda8-e936-4243-ac0b-c35dd0c3651f` |
| MMM | `f08e22c8-0080-4f94-880e-0cdadf539ec8` | `68624105-b0a3-4d92-b797-39ee742e3b72` |
| MTM | `bd805545-0a84-470c-a0e3-28bc4c1f3047` | `ccdba90b-64ce-4194-be96-641e6df9a0b8` |
| Nichias | `adea411f-181c-4d18-a662-988e6657e490` | `df999245-4373-42c6-bf93-76c8822b7c19` |
| PPNDAP | `f8ce972b-3d70-4c0c-b520-7d0fdc1a18ee` | `27451fe6-4cb0-43f9-8462-ea8d4a0f2026` |
| Schaefer | `46dcdd25-5d56-4fb0-9b14-5de2c08f3037` | `f635c5d0-ead9-4a6f-8866-757c27d3d0cc` |
| UAS | `034343b1-ef1d-4f62-8a05-de15dae94b2f` | `352f95cf-51bc-483d-818d-6d4d0ac6cebb` |
| VSTECS | `34807a82-15bd-4805-b098-540805724cae` | `979bebee-845b-4413-898e-ecefdabdcf84` |

## Read it

As soon as you know the project:

```
mcp__claude_ai_DAXONET_Notes__list_documents(collectionId: "8ffd9631-0595-49fe-8093-ad1900574b5e",
                                             query: "<Project> Project profile")
```

Keep the hit titled **Project profile** whose `parentDocumentId` is the project's page id (table
above). Its text is the profile. Topic pages under the same project page (for example a process
the customer follows) are listed in the profile's **Other** section; open the ones that bear on
the ticket.

Use what it says: the UAT and LIVE URLs, SQL Execute links, refresh date, blockers, setup, and
how the customer works. Do not ask the user for a fact the profile already holds.

## Update it

Add a fact when you **confirmed** it in this run (seen in data, code, a setup screen or from the
user) and it holds for the **whole project**, not only this ticket:

- an environment URL, a UAT refresh date, a legal entity
- a UAT blocker and its workaround
- a setup value or a feature switch
- how the customer works (a process done outside D365, a naming rule, who approves what)
- a data quirk that misleads queries or reports

Write each fact as one line, with the date and where it was confirmed (`(2026-11-05, UAT)`,
`#19264`). A cause not checked says "cause not checked". When a fact changes, replace its line.

To write: read the page again first (a colleague may have changed it), change only your lines,
then `update_document(id: <profile id>, text: <whole page>)`. Tell the user in one line which
facts you added.

Keep out of the profile: passwords, tokens, keys and connection strings; findings that belong to
one ticket (they go in Tracker or a KB article); long explanations — those go in a **topic page**
under the project page, linked from **Other**.

## A project without a page

Create the project page in the collection (`create_document(collectionId, title: "<Project>")`),
then the **Project profile** under it (`parentDocumentId`), with the sections below. Add its ids
to the table above in the next plugin release.

```
Facts every <Project> ticket needs. One line per fact, with the date it was confirmed.

## Environments
| Environment | URL | Legal entity (DATAAREAID) | Notes |
| UAT  | https://… | MTM ('mtm') | refreshed from LIVE on <date> |
| LIVE | https://… | MTM ('mtm') | read-only for us |

## SQL Execute
- UAT:  <UAT URL>/?cmp=<LE>&mi=DEVSQLQueryExecute
- LIVE: <LIVE URL>/?cmp=<LE>&mi=DEVSQLQueryExecute (production: only with the user's yes)

## Common UAT blockers
| You see | Cause | Do this | Found on |

## Known setup
- <parameter or feature> = <value> (<date confirmed>, <environment>)

## Customer
- <how they work, who does what, email preferences>

## Locale
- Date format: <D/M/YYYY or M/D/YYYY>, currency <XXX>

## Other
- LCS project <id>; topic pages: <links>
```

## Notes not connected

Continue without the profile. At the end, list for the user the facts to add to
`Projects > <Project> > Project profile`.
