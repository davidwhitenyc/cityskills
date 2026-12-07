# cityskills-wonderings

Turns what you care about into questions public data can answer.

## What it does

Searching for data works from the words you type, so it works best when you already know what the data is called. Most people start somewhere else: with a concern, a hunch or a goal.

Wonderings is a short conversation, in the spirit of inquiry-based teaching. It asks about your story, invites you to wonder, and asks why each question matters to you. Then it helps you turn your questions into exploratory ones (what to count, where, over what period, compared with what) and into the words datasets actually use.

You end up with a few clear questions and a list of search terms you've approved, saved in your project's notes file, ready for the missingness skill to look for data.

## What it doesn't do

- It doesn't search for datasets; missingness does that.
- It doesn't tell you what you'll find, or which questions you should ask.
- It doesn't suggest questions that need data about named individuals unless you ask.

## What it needs

- The `cityskills-core` skill, in the same skills folder.
- The two cityskills MCP servers, set up as in cityskills' `.mcp.json`. Wonderings only looks up the registry's list of topics; it sends no search terms.

## Privacy

The search terms it proposes describe the data, not your organization or plans, and none is sent anywhere until you approve it.

## Credits and licence

By David White, part of cityskills, under the MIT licence (see `../cityskills-core/LICENSE`).
