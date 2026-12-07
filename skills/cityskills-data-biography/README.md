# cityskills-data-biography

Tells the story of where a dataset came from, so you know what it can and can't show.

## What it does

Every dataset was made by someone, for a reason, in a particular way. For each dataset you choose, data-biography writes a short biography: who collected it and why, how, what it covers and leaves out, how its key terms are defined, how it has changed, what was done to it before publication, whose view shaped it, and what it can support for your question.

Each answer names its source. Where the answer isn't public, it says so as an open question: something to ask the publisher, and to mention when you share your findings.

The biographies go in your project's notes file, ready for the framing skill.

## What it doesn't do

- It doesn't guess. Unknown answers stay open questions.
- It doesn't judge publishers. It describes how a dataset was made, not whether it was made well.
- It doesn't search for new datasets; missingness does that.

## What it needs

- The `cityskills-core` skill, in the same skills folder.
- The two cityskills MCP servers, set up as in cityskills' `.mcp.json`.
- Datasets chosen for your questions, usually from the missingness skill.

## Credits and license

By David White, part of cityskills, under the MIT license (see `../cityskills-core/LICENSE`).

The idea of a data biography comes from Heather Krause and We All Count. This skill's questions are written independently, and the skill is not affiliated with or endorsed by We All Count. Also influenced by *Data Feminism* by Catherine D'Ignazio and Lauren F. Klein.
