# Installing cityskills

<!-- DRAFT, not yet ready for users. This is the full guide; README.md carries only the essentials and links here.
     Replace before publishing: <owner> (the GitHub account).
     Change every vX.Y.Z to <tag> plus "use the tag shown in the README": README.md is the only file with the real tag.
     "Adding your own skills" and "Updating to a new version" move to ADAPTING.md (marked below).
     Items marked TODO need confirming. -->

The cityskills skills work as a set, on top of two MCP servers:

- [BetaNYC ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp), for finding datasets across New York data portals
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server), for live metadata and queries

The skills work with any agent that supports Agent Skills (`SKILL.md`) and MCP. You install them by **copying them into your project**. They then belong to you: you can edit them, add your own, and choose when to take updates.

## Before you start

- **Node.js 22 or newer.** Both servers run locally through `npx`.
- **A Socrata app token is optional.** Everything works without one; the only difference is a lower rate limit. To use your own, see [Using your own Socrata app token](#using-your-own-socrata-app-token-optional) after step 2.
- **Review before installing.** Skills steer your agent, and the two servers are third-party code that runs on your machine. Read `skills/` and `.mcp.json` first.
- **Know your agent's skills folder.** Claude Code reads `.claude/skills/`; many other agents read `.agents/skills/`. Check your agent's docs if unsure.

## Install into a project

Run these from your project's root folder.

### 1. Copy the skills

**With npx** (it knows where each agent keeps skills):

```bash
npx skills add <owner>/cityskills@vX.Y.Z --copy -a <agent>
```

- For `<agent>`, use your agent's name from the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Repeat `-a` if you use more than one agent.
- Keep `--copy`: it installs real files you can edit, not links.

**With git:** clone the release and copy **everything** in `skills/` into your agent's skills folder:

```bash
git clone --depth 1 --branch vX.Y.Z https://github.com/<owner>/cityskills.git
```

Copy every folder, because the skills depend on `cityskills-core`.

### 2. Add the MCP servers

Add the two servers to your agent's MCP settings, using the exact values in our [`.mcp.json`](.mcp.json): command, arguments, pinned versions, environment variables.

- **If your agent reads a project `.mcp.json`** (Claude Code does): copy ours into your project root. If you already have one, add our two entries to its `"mcpServers"` block instead of overwriting it.
- **Otherwise:** enter the same values wherever your agent keeps MCP settings (see its docs). Each server's README also explains its setup.

Our `.mcp.json` has no token in it and works as-is, anonymously.

### Using your own Socrata app token (optional)

Without a token, Socrata portals apply a stricter anonymous rate limit. With one, you get a higher limit. Nothing else changes.

1. **Get a token.** Sign in to the portal (e.g. data.cityofnewyork.us) and create a free app token in your account's developer settings.
2. **Store it in an environment variable** named `SOCRATA_APP_TOKEN`, e.g. in your shell profile.
3. **Add an `env` block with `SOCRATA_APP_TOKEN` to the `socrata` server** in your MCP settings (our entry has no `env` block). Point it at the environment variable, using your agent's syntax for that (see its docs).
4. **Never write the token itself into a file you commit**, such as a project `.mcp.json`. If your agent can't refer to environment variables in project settings, add the Socrata server to your **user-level** MCP settings instead, which aren't committed.

Things to know:

- The token must not contain spaces. The server sends it exactly as given.
- Teammates who clone your project don't get your token. Each person adds their own, or works without one.
- Even with a token, the dataset row counts returned by the server's metrics lookup are fetched anonymously (a quirk of the server).

### 3. Commit

Commit the skills folder and your MCP settings file. Teammates who clone your project then get both.

### 4. Check it works

Restart your agent and confirm both servers are connected (e.g. `/mcp` in Claude Code). Then try a request the skills are designed for.
<!-- TODO: one example prompt per skill. -->

### 5. Set up your profile (optional)

Copy `cityskills-core/profile.example.md` to `profile.md` in the same folder, fill it in, and commit it. Updates never overwrite `profile.md`.

## Install for yourself, in every project

Same steps, but copy into your agent's **personal** skills folder (with npx, add `-g`) and add the servers to your agent's user-level MCP settings. This works for one person; nothing is shared with your team.

<!-- MOVES TO ADAPTING.md: this section and "Updating to a new version". Leave a one-line link to ADAPTING.md here. -->

## Adding your own skills

1. Start from [`templates/skill/`](https://github.com/<owner>/cityskills/tree/main/templates/skill).
2. Save your skill in your skills folder.
3. List it in the **"my skills"** section of your `profile.md`.

Never start your own skill names with `cityskills-`; updates could overwrite them. See ADAPTING.md.

## Updating to a new version

Updates are never automatic. To hear about new releases, use **Watch → Custom → Releases** on GitHub.

1. **Commit or stash your changes.** Updating overwrites the `cityskills-*` folders.
2. **Read the release notes in CHANGELOG.md**, especially "Affects custom skills" and "Action required."
3. **Repeat step 1** with the new tag.
4. **Run `git diff`.** Keep the changes you want, and restore any edits you'd made to `cityskills-*` files.
5. **Do any "Action required" items**, such as deleting a renamed skill's old folder or updating a server version in your MCP settings. Edit your MCP settings by hand rather than copying our `.mcp.json` over them, so your token entry (if you added one) stays put.
6. **Try a request for each of your own skills**, if you have any, to check they still work, then commit.

Your own skill folders and `profile.md` are never touched.

## Not supported

Claude.ai and other web chat apps. The skills need two servers running locally on your computer.
