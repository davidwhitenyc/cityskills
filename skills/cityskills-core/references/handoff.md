# Passing work on: the notes file

Every cityskills skill, and every skill built on them, passes its work to the next through one file: `cityskills-notes.md` at the project root. This file describes its format. Read it before writing to the notes file for the first time in a task.

The notes file belongs to the user. Updates to cityskills never touch it, and the user may edit it at any time; treat their edits as correct.

## Creating it

If the notes file doesn't exist, copy `../assets/notes.example.md` to `cityskills-notes.md` at the project root. Then tell the user three things: that you've created it, that it may hold confidential project details, and that committing it is their choice. Do this once per project.

## The sections

The file has six sections, always in this order and with these exact headings. Other skills find their input by these headings, so never rename, reorder or remove them.

| Section | Written by | Read by |
|---|---|---|
| `## Questions` | wonderings | every skill |
| `## Search terms` | any skill, with the user's approval | every skill, before any server call |
| `## Data map` | missingness | wonderings, data-biography, framing |
| `## Data biographies` | data-biography | framing, and the user |
| `## Framing notes` | framing | framing, and the user |
| `## Log` | every skill | every skill, to pick up where the last session stopped |

A skill writes only to its own section, the Search terms (with approval) and the Log. It may read everything. If a section is empty, the step that fills it hasn't happened yet; ask the user, or offer that skill.

### Questions

One entry per question, numbered so other sections can refer to it: `Q1`, `Q2`, and so on. Never reuse a number; mark a dropped question "dropped" instead of deleting it.

```markdown
### Q1: <the question, in the user's words or close to them>
- Why: <what they want to do with the answer, and who needs to hear it>
- Data question: <the exploratory form, e.g. "How many … per … by year, … to …?">
- Measure: <what is counted or measured>
- Place: <the area, and the level to break it down by: borough, community district, council district, census tract, building or lot; or "citywide">
- Period: <the time span the question covers, if any>
- Compare with: <another place, time or group, if any>
- Topics: <one or more of the registry's 24 topics, if they fit>
- Likely publishers: <agencies that might hold this; guesses for missingness to check>
- Notes: <anything else that shapes the search>
```

The search vocabulary for each question goes in "Search terms" once the user approves it, tagged with the question's number.

### Search terms

The only text that may be sent to the servers as free text (see `mcp-tools.md`, "What counts as a search term"). One term per line, with the date it was approved and the question it serves.

```markdown
- "<term>" · approved <YYYY-MM-DD> · for Q1
```

Rules:
- Add a term only after the user approves it. Propose terms in plain words and say they will be sent to public data portals.
- Never add anything from the profile, a confidential detail from elsewhere in the notes, or a named individual.
- Remove a term if the user asks; don't send it again.

### Data map

What the data looks like for each question. One block per question, with one line per dataset or source found.

```markdown
### Q1
- <dataset name> · <portal>, <dataset ID> · as of <YYYY-MM-DD> · <status> · <one-line note>
- <source or layer> · <link or server name> · <status> · <one-line note>
```

`<status>` is one of the missingness skill's categories: `Available`, `Available elsewhere`, `Has gaps (<kind>)`, `Not found`, `Not published (lead)` or `Not collected (lead)`. Kinds of gap: missing years, missing places, too coarse, empty fields, withheld, not updated. Every line names its portal, dataset ID or link, and as-of date, so the citation rule in `../SKILL.md` can be met from the notes alone.

### Data biographies

One block per dataset, headed with its name, portal and ID, answering the data-biography skill's questions. Each answer names its source; an unknown answer is `Open question`.

```markdown
### <dataset name> (<portal>, <dataset ID>)
- For: Q1, Q2
- Who: <who collected it; who publishes it now>
- Why: <the program, law, service or purpose it was collected for>
- How: <how it was collected; who decided what to record>
- Covers: <what, where and when; who or what isn't counted>
- Definitions: <how key terms are defined; any changes>
- Changes: <updates, breaks, changes in method or coverage>
- Before publication: <cleaning, combining, summarizing, values withheld>
- Whose view: <whose needs shaped it; whose experience it might miss>
- Fit: <what it can and can't support for these questions>
- Open questions: <what's unknown; what to ask the publisher>
- Sources: <where each answer came from>
```

### Framing notes

Notes for reporting the findings, one block per question or finding.

```markdown
### Q1
- Finding: <what the data shows, in neutral terms>
- Framing: <how to say it without deficit framing>
- Caveats: <limits the reader should know, including what isn't in the data>
```

### Log

One line per piece of work, newest last, so the next session can see where things stand.

```markdown
- <YYYY-MM-DD> · <skill name> · <what was done, in one line>
```

## How the skills connect

The main path is wonderings → missingness → data-biography → framing; any skill can be used on its own. Three backward or skipping links:

- **missingness → wonderings:** when the data isn't there and the question needs reframing. Add a note under the question and a Log line; wonderings revises it under the same number.
- **missingness → framing:** when what isn't there is itself the story. Note it in the Data map line, so framing can use it.
- **data-biography → missingness:** when a dataset can't support the question. Note it under "Fit", so missingness can look for another source.

## Sections for your own skills

A skill you add can keep its own section. Put it after `## Log`, headed with the skill's name, e.g. `## my-budget-skill`. Read the standard sections as described above, write your Log lines in the same format, and follow the Search terms rules like every other skill.
