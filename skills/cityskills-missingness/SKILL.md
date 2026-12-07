---
name: cityskills-missingness
description: Shows what New York City public data exists for a user's questions, where it has gaps, and what isn't there, because what isn't there is often the story. Use to search for datasets on a question, check them live, and map what is available, incomplete or absent, with how sure each finding is. Writes a Data map to the project's notes file. Part of cityskills.
license: MIT
---

# cityskills-missingness

Part of cityskills. Read the `cityskills-core` skill first (`../cityskills-core/SKILL.md`) and follow its rules.

## Why this skill exists

What data exists, and what doesn't, shapes what a community can show. Often the story is in what isn't there. But a claim that data is absent is easy to get wrong and easy to dispute, so this skill is careful about what it can confirm and says how sure it is about each finding.

## What it needs

- **Questions:** from the notes file's "Questions" section. If there are none, ask the user what they want to find out, or offer the wonderings skill.
- **Search terms:** only the approved terms in "Search terms". If a question has none, propose terms in the data's own vocabulary and ask for approval first (`cityskills-core` rule 1).

## Status categories

Every Data map line has one status:

| Status | Meaning | How sure |
|---|---|---|
| **Available** | Found, queryable here, current enough for the question | Confirmed live |
| **Available elsewhere** | Found, but only through another tool (an ArcGIS layer, or another BetaNYC server) | Confirmed by the registry |
| **Has gaps** | Found, but incomplete for this question; name the kind of gap | Confirmed by checking the data |
| **Not found** | Not in any source searched; list the sources searched | Confirmed for those sources only |
| **Not published (lead)** | There's reason to think it is collected, but it isn't on a portal | A lead, not a finding |
| **Not collected (lead)** | No sign that anyone gathers it | A lead, from the user's or an expert's knowledge |

Kinds of gap: **missing years**, **missing places** (a borough or district absent), **too coarse** (published at a higher level than the question needs, e.g. borough instead of building), **empty fields** (key columns mostly blank), **withheld** (values suppressed for privacy), **not updated** (no recent updates for data that should change).

Never state "not published" or "not collected" as fact. Record them as leads with the reason, and ask the user what they know.

## Steps

For each question in the notes file:

1. **Search.** Use the registry's dataset search with the approved terms, the question's topics and place, asking for full detail so each result carries what the Socrata server needs. Also list the sources the registry knows for the place. Note any portals the search doesn't cover. How to do each is in `../cityskills-core/references/mcp-tools.md`.
2. **Confirm live.** For each candidate on a Socrata portal, check its metadata: does it still exist, and when was it last updated? Don't rely on the registry's snapshot alone (`cityskills-core` rule 7).
3. **Check the data with summary queries.** For each dataset that looks relevant, run a few aggregate queries, never pulling individual rows:
   - counts by year, to see which years are covered;
   - counts by borough or district, to see which places are covered;
   - the share of empty values in the fields the question depends on;
   - the finest level of place the data carries (borough, district, tract, building).
   These use dataset IDs and column names, not search terms.
4. **Handle what can't be queried here.** For ArcGIS layers and sources handled by another BetaNYC server, record **Available elsewhere**, with the link or server name the registry gives.
5. **Assign a status** to each dataset or source, naming the kind of gap where there is one.
6. **Look at what wasn't found.** If nothing answers part of the question, record **Not found** with the sources searched. If the user or the registry gives a reason to think the data exists or doesn't, add a **lead**, with that reason.
7. **Write the Data map** in the format in `../cityskills-core/references/handoff.md`, one block per question, each line citing portal, dataset ID or link, and as-of date. Add a Log line.
8. **Tell the user**, question by question, in plain words: what's there, where the gaps are, what isn't there, and how sure each finding is. Use the profile's "How much detail" to decide whether to show the queries.

## Writing about what isn't there

Describe absence as a property of the data, never as a failing of the agency that publishes it. Say "not found in the sources searched", "published only at borough level" or "not updated since 2021", not that a publisher missed something. Gaps often have good reasons: privacy rules, how a program is run, or how data is collected.

## What comes next

Offer the user whichever fits:

- **data-biography**, for the datasets they choose to use, to see where each came from and what it can support;
- **framing**, when what isn't there is part of the story;
- **wonderings**, to reframe a question the data can't answer, under the same question number;
- **getting the data:** if the user wants data that isn't published, they may choose to ask the agency that holds it, or make a public records request. Mention this once, neutrally; don't press it.

## Comes after / goes to

- **Comes after:** wonderings, or nothing if the user arrives with a question; or data-biography, when a dataset can't support the question.
- **Goes to:** data-biography; framing when what isn't there is the story; or back to wonderings to reframe a question.
