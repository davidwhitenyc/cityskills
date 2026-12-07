# cityskills-core

The hub of cityskills. Every other cityskills skill, and any skill you build on them, starts here. It holds the rules they share: what may be sent to the data portals, how to cite data, how to handle data that names individuals, and how the skills pass work to each other.

You don't use it directly. Your agent reads it whenever it uses one of the other skills.

## What's in this folder

- `SKILL.md`: the shared rules, for your agent.
- `references/mcp-tools.md`: how to use the two servers' tools.
- `references/handoff.md`: the format of your project's notes file.
- `assets/`: templates for your profile, your notes file and your own skills.
- `VERSION`: which cityskills release you have.
- `LICENSE`: the MIT licence for cityskills.

## Two files in your project root

**Your profile (optional):** copy `assets/profile.example.md` to `cityskills-profile.md` in your project's root folder and fill in what you want: your organization, your goals and issues, any area you always focus on, who you report to, how much detail you want to see, and anything to avoid.

**Your notes file:** the skills create `cityskills-notes.md` in your project root the first time they need it. It holds your questions, the search terms you've approved, the data they find, the history of the datasets you choose and your framing notes.

Neither file is ever sent to the data portals; only the search terms you approve are. Your AI agent does read both, so its own privacy terms apply. Both may hold confidential details, so committing them is your choice.

## Who owns what

Every `cityskills-*` folder, including this one, is replaced when you update. Your own skill folders, your profile and your notes file are never touched.

> **Before you update:** commit your work. Updating replaces every `cityskills-*` folder, so any edits you made to these skills will be overwritten; you'll see them in `git diff` afterwards and can put them back.

To add your own skills, change these, or update to a new version, see [ADAPTING.md](https://github.com/davidwhitenyc/cityskills/blob/main/ADAPTING.md).

## Credits

cityskills is by David White, under the MIT licence (see `LICENSE`). It's built on [BetaNYC's ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) (registry data licensed CC BY-SA 4.0) and npstorey's [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) (MIT).
