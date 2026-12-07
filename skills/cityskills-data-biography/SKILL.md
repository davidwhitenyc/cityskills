---
name: cityskills-data-biography
description: Writes a data biography for each New York City dataset a user has chosen, describing who collected it, why, how, what it covers and leaves out, how its terms are defined and how it has changed, so the user knows what it can and can't support. Use after datasets have been found for a question, or when a user asks where a dataset comes from or whether they can rely on it. Writes to the project's notes file. Part of cityskills.
license: MIT
---

# cityskills-data-biography

Part of cityskills. Read the `cityskills-core` skill first (`../cityskills-core/SKILL.md`) and follow its rules.

## Why this skill exists

Every dataset was made by someone, for some purpose, in some way, and that shapes what it can show. A count of complaints measures who complained, not only what happened. A dataset built to run a program counts what the program needed. Knowing a dataset's history helps a user use it fairly, explain it honestly, and avoid claims it can't support.

## What it needs

- **Chosen datasets:** usually from the notes file's "Data map", where missingness recorded each dataset with its portal, dataset ID and status. Ask the user which ones to write biographies for. If there's no Data map, ask which dataset they mean.
- **The question each dataset serves:** from "Questions", so the biography can judge fit.

## The biography's questions

Answer each, in plain words, with its source. When the answer isn't available, write **Open question** rather than guessing.

1. **Who** collected it, and who publishes it now?
2. **Why** was it collected: for what program, law, service or purpose?
3. **How** was it collected: records of a service, complaints, inspections, surveys, sensors, applications? Who decided what to record?
4. **What, where and when** does it cover? Who or what isn't counted?
5. **Definitions:** how are its key terms defined (what counts as a complaint, an eviction, a household)? Have definitions changed?
6. **Changes over time:** updates, breaks in the series, changes in method or coverage.
7. **Before publication:** what was done to it, such as cleaning, combining, summarizing, or withholding values for privacy?
8. **Whose view:** whose needs and choices shaped it, and whose experience might it miss?
9. **Fit:** given all this, what can it support for this question, and what can't it?

## Where to find answers

- **The registry:** the dataset's publisher, license, distributions, column descriptions and per-field provenance, and its own record of where its data comes from and whether it is official.
- **The Socrata server:** the dataset's description, last update, row count and column descriptions.
- **The dataset's own documentation:** data dictionaries, methodology notes and attachments linked from its portal page, if the user can share them or the agent can read them.
- **The user:** people who work with the data often know its history. Ask.

How to use the servers is in `../cityskills-core/references/mcp-tools.md`. Use dataset IDs and column names; send no free-text search terms that aren't approved.

## Steps

1. Confirm which datasets to cover, and which question each serves.
2. Gather what the servers and documentation say, for each dataset.
3. Answer the nine questions, citing a source for each answer and marking gaps as **Open question**.
4. Judge **fit** for the question. If the dataset can't support it, say so plainly and suggest going back to missingness to look for another source.
5. Write each biography to "Data biographies" in the notes file, in the format in `../cityskills-core/references/handoff.md`, and add a Log line.
6. Summarize for the user in plain words, using the profile's "How much detail": the two or three things about each dataset's history that matter most for their question.

## Writing a biography

- Describe how a dataset was made, not how well. A dataset built for one purpose isn't flawed because it doesn't serve another.
- Never state a guess about purpose, method or exclusions as fact; mark it as an open question or say where the answer came from.
- Open questions are useful findings: they're what to ask the publisher, and what to mention when sharing results.

## Comes after / goes to

- **Comes after:** missingness, or nothing if the user names a dataset.
- **Goes to:** framing; or back to missingness when a dataset can't support the question.
