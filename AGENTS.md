# cityskills: agent index

This repository contains the cityskills agent skills, for New York City open data. Some tools don't discover `SKILL.md` files on their own. If yours doesn't, start with `skills/cityskills-core/SKILL.md`, then match the task to a row below and follow that skill's `SKILL.md`.

The skills use two MCP servers; their settings are in [`.mcp.json`](.mcp.json).

| Skill | When to use | Instructions |
|---|---|---|
| cityskills-core | Always first: the shared rules for both MCP servers and the map of how the skills fit together. | [skills/cityskills-core/SKILL.md](skills/cityskills-core/SKILL.md) |
| cityskills-wonderings | Turning a concern, hunch or goal about NYC into a few exploratory data questions and search terms, through a short inquiry conversation. | [skills/cityskills-wonderings/SKILL.md](skills/cityskills-wonderings/SKILL.md) |
| cityskills-missingness | Finding what NYC data exists for a question, checking it live, and mapping what is available, incomplete or absent, with how sure each finding is. | [skills/cityskills-missingness/SKILL.md](skills/cityskills-missingness/SKILL.md) |
| cityskills-data-biography | Describing where a chosen NYC dataset came from (who, why, how, coverage, definitions, changes) and what it can support for a question. | [skills/cityskills-data-biography/SKILL.md](skills/cityskills-data-biography/SKILL.md) |
| cityskills-framing | Reviewing a draft or writing from findings so NYC data is reported without deficit framing, with every fact kept accurate. | [skills/cityskills-framing/SKILL.md](skills/cityskills-framing/SKILL.md) |

To work on this repository itself rather than use the skills, follow [CLAUDE.md](CLAUDE.md).
