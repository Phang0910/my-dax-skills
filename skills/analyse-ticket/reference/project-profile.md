# Project profile

One file per project: `C:\D365Std\projects\<Project>.md`, where `<Project>` is the project map's
name (for example `MTM.md`). It holds the facts every ticket of that project needs, so no skill
has to find them again. It lives in `C:\D365Std` (private, shared with the team) because it holds
environment URLs.

**Read it** at the start of `analyse-ticket` (once the project is known) and `handover-uat`.
**Add to it** whenever you confirm a new fact: a URL, a refresh date, a UAT blocker, a setup
value. Keep each fact to one line, with the date you confirmed it. When a fact changes, replace
its line.

No file yet → create it with the sections below and fill what you know.

```
# <Project> profile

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

## Locale
- Date format: <D/M/YYYY or M/D/YYYY>, currency <XXX>

## Other
- LCS project <id>, environments <names>; Tracker project name <name>
```
