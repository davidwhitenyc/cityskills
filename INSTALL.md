# Installing cityskills

<!-- DRAFT, not yet ready for users. This is the full guide; README.md carries only the essentials and links here.
     <tag> stays as written: README.md is the only file with the real release tag (D-011). -->

The cityskills skills work as a set, on top of two MCP servers:

- [BetaNYC ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp), for finding datasets across New York data portals
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server), for live metadata and queries

The skills work with any agent that supports Agent Skills (`SKILL.md`) and MCP. You install them by **copying them into your project**. They then belong to you: you can edit them, add your own, and choose when to take updates.

Wherever this guide says `<tag>`, use the release tag shown in the [README](README.md).

## Before you start

- **Node.js 22.16 or newer.** Both servers run locally through `npx`; the registry server needs 22.16 for its built-in search.
- **About 130 MB of disk space.** On first start, the registry server downloads its dataset index (about 19 MB, 110 MB unzipped) to `~/.cache/betanyc/ny-data-registry/`, and refreshes it every few days. It also saves search results as CSV files there.
- **A Socrata app token is optional.** Everything works without one; the only difference is a lower rate limit. See [Using your own Socrata app token](#using-your-own-socrata-app-token-optional).
- **Review before installing.** Skills steer your agent, and the two servers are third-party code that runs on your machine. Read `skills/` and `.mcp.json` at the release tag first.
- **Know your agent's skills folder.** Claude Code reads `.claude/skills/`; many other agents read `.agents/skills/`. Check your agent's docs if unsure.

## Install into a project

Run these from your project's root folder.

### 1. Copy the skills

**With npx:**

```bash
npx skills add davidwhitenyc/cityskills@<tag> --copy -a <agent>
```

- For `<agent>`, use your agent's name from the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Repeat `-a` for each agent you use. Without `-a`, the CLI may install two separate copies of every skill.
- Keep `--copy`: it installs real files you can edit, not links.
- Check that the CLI's summary shows `@ <tag>`. If it doesn't, your copy of the CLI is too old; run `npx skills@latest add …` instead.
- The CLI also creates `skills-lock.json` in your project root, recording what it installed.

**With git:** clone the release outside your project, then copy **everything** in its `skills/` folder into your agent's skills folder:

```bash
git clone --depth 1 --branch <tag> https://github.com/davidwhitenyc/cityskills.git /tmp/cityskills
mkdir -p <skills folder>
cp -R /tmp/cityskills/skills/. <skills folder>/
```

Copy every folder, because the skills depend on `cityskills-core`. You can delete `/tmp/cityskills` once you've finished step 2.

### 2. Add the MCP servers

Add the two servers to your agent's MCP settings, using the exact values in my [`.mcp.json`](.mcp.json): command, arguments and pinned versions.

- **If your agent reads a project `.mcp.json`:** copy mine into your project root. If you already have one, add my two entries to its `"mcpServers"` block instead of overwriting it.
- **Otherwise:** enter the same values wherever your agent keeps MCP settings (see its docs). Each server's README also explains its setup.

My `.mcp.json` has no token in it and works as-is, anonymously.

### Using your own Socrata app token (optional)

Without a token, your requests share a pool of limits with everyone else on your IP address, so they can be slowed down when the portal is busy. With one, Socrata gives much higher limits ([Socrata: App Tokens](https://dev.socrata.com/docs/app-tokens.html)). Nothing else changes.

1. **Get a token.** Register for an app token in your Socrata profile. Socrata's article [Generating an App Token](https://support.socrata.com/hc/en-us/articles/210138558-Generating-an-App-Token) has the steps.
2. **Store it in an environment variable** named `SOCRATA_APP_TOKEN`, e.g. in your shell profile.
3. **Add an `env` block with `SOCRATA_APP_TOKEN` to the `socrata` server** in your MCP settings (my entry has no `env` block). Point it at the environment variable, using your agent's syntax for that (see its docs).
4. **Never write the token itself into a file you commit**, such as a project `.mcp.json`. If your agent can't refer to environment variables in project settings, add the Socrata server to your **user-level** MCP settings instead, which aren't committed.

Things to know:

- Make sure the token has no spaces before or after it. The server sends it exactly as given.
- Teammates who clone your project don't get your token. Each person adds their own, or works without one.
- The server's metrics lookup fetches dataset row counts anonymously, so those counts use the anonymous rate limit even when you have a token.

### 3. Create your profile (optional)

The profile tells the skills about your organization, so their work fits what you're doing. It has six short, optional sections: your organization, your goals and issues, any area you always focus on, who you report to, how much detail you want to see, and anything to avoid.

Copy `cityskills-core/assets/profile.example.md` from your skills folder to **`cityskills-profile.md` in your project root**, and fill it in. Updates never touch it, because it lives outside the skills folder.

The profile is never sent to the data portals: the skills use it to decide what to look for, but only the search terms in your notes file go to the portals. Your AI agent does read it, so its own privacy terms apply. Commit it if you're happy for everyone with access to your project to read it; leave it uncommitted if your project is public and the profile isn't.

### 4. Commit

Commit your skills folder, your MCP settings file, `skills-lock.json` (if you used npx) and, if you chose to, `cityskills-profile.md`. Teammates who clone your project then get the same setup.

Once you start using the skills, they create **`cityskills-notes.md`** in your project root: a working file where they record your questions, the data they find, the history of the datasets you choose and your framing notes. Like the profile, it may hold confidential project details, so committing it is your choice. Only its "Search terms" section is ever sent to the servers; your AI agent reads the rest, under its own privacy terms.

### 5. Check it works

Restart your agent and check that both servers are connected (see your agent's docs). Then try a request like one of these:

- **Wonderings:** "Our tenant association thinks heat complaints in our buildings are getting worse. Help us work out what to look into."
- **Missingness:** "What data is there on street tree planting by community district in Brooklyn, and where are the gaps?"
- **Data-biography:** "Write a data biography for the 311 service requests dataset."
- **Framing:** "Review this paragraph from our report for deficit framing: …"

Your agent should start with the `cityskills-core` skill, create `cityskills-notes.md` and tell you it has.

## Install for yourself, in every project

Same steps, but copy into your agent's **personal** skills folder (with npx, add `-g`) and add the servers to your agent's user-level MCP settings. The profile still goes in each project's root. This works for one person; nothing is shared with your team.

## Adapting and updating

- **Updating replaces every `cityskills-*` folder.** Commit your work first. Updates are never automatic; the full steps are in [ADAPTING.md](ADAPTING.md).
- **To add your own skills or change mine**, see [ADAPTING.md](ADAPTING.md). Never start your own skill names with `cityskills-`, or an update could overwrite them.

## Not supported

Chat apps, on the web or desktop. Skills there are added one at a time and can't refer to each other, and there's no project folder for your notes file. Coding agents with a desktop interface work like any other coding agent.
