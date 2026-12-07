# cityskills-missingness

Shows what data exists for your questions, where it has gaps, and what isn't there.

## What it does

For each of your questions, missingness searches New York's data portals, checks each dataset live, and runs a few summary counts to see which years and places it really covers. It then maps what it finds:

- **available**, or available through another tool;
- **has gaps:** missing years or places, too coarse for your question, mostly empty fields, values withheld for privacy, or not updated;
- **not found** in the sources searched;
- **leads** about data that may be collected but not published, or not collected at all.

Each finding says how sure it is. Often the story is in what isn't there, so missingness is careful never to claim more than it can show.

The results go in your project's notes file, with a citation for every dataset, ready for the data-biography and framing skills.

## What it doesn't do

- It doesn't pull individual records; it works with counts and summaries.
- It doesn't claim data "doesn't exist". It can only say what wasn't found in the sources searched, and record leads.
- It doesn't blame the agencies that publish data. Gaps often have good reasons.

## What it needs

- The `cityskills-core` skill, in the same skills folder.
- The two cityskills MCP servers, set up as in cityskills' `.mcp.json`.
- Questions and approved search terms in your notes file, usually from the wonderings skill. If you don't have them, it will ask.

## Credits and license

By David White, part of cityskills, under the MIT license (see `../cityskills-core/LICENSE`).

Influenced by *Data Feminism* by Catherine D'Ignazio and Lauren F. Klein, which writes about missing data and what goes uncounted.
