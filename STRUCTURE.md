# cityskills: repo structure

**Status:** the released structure (v1.0.0 and later), revised 2026-12-14. The root files, the hub and all four skills exist. This document is the plan they were built from and the reference for changing them. The set is named **cityskills** (D-018): the repo name and the prefix on every skill folder. It covers New York City (D-025), for people doing data work for civic change (D-026). There are four skills besides the hub: wonderings, missingness, data-biography and framing (D-027, D-035). The reasoning behind each decision is in DEVLOG.md (cited as D-numbers).

**The author's decisions:**

- The skills are installed **as a set** and **work together** as one system (D-001).
- Shared material lives in one place: a hub skill (D-001).
- All MCP details are consolidated in one file (D-002).
- There is one profile template for users (D-021), plus starter templates for their own skills (D-020); both live in the hub's `assets/`.
- The server configs ship with the repo (D-004).
- Users keep the **two MCP servers named below** and **write or adapt their own skills** on top of them.
- **No Claude Code plugin** (D-005, note 1).

**The MCP servers the set is built on:**

- BetaNYC ny-data-registry-mcp, for discovery across NY portals: https://github.com/BetaNYC/ny-data-registry-mcp
- npstorey socrata-mcp-server, for live metadata, metrics and queries: https://github.com/npstorey/socrata-mcp-server

## How the set is distributed

The repo is a **starter kit**. Users copy the contents of `skills/` (at a release tag) into their own project's skills folder, either with `git clone` + `cp` or with `npx skills add <owner>/cityskills@<tag> --copy -a <agent>` (the only npx command documented, D-024). They also merge `.mcp.json` into their project, and may create `cityskills-profile.md` at their project root from the hub's `assets/profile.example.md` (D-021). From then on the files belong to the user's project and are tracked in its git history. Updates are opt-in: commit first, re-copy at a newer tag and review `git diff`.

## File tree

```
cityskills/
│
├── .gitignore                   cityskills-profile.md and cityskills-notes.md (the maintainer's test copies; a user's
│                                profile and working file live in their own project and are never shipped from here),
│                                .DS_Store, .claude/settings.local.json
│                                (personal Claude Code settings), .env and .env.* (local secrets, e.g. a Socrata token
│                                used while testing)
├── .claude/                     Local only: holds the maintainer's gitignored settings.local.json. Nothing in it is
│                                committed or shipped
├── CLAUDE.md                    COMMITTED and public (D-013): the maintainer's instructions for Claude sessions in this
│                                repo. Current rules only: how to work, decisions as rules citing their D-numbers,
│                                design rules, release process, server behavior to document. Under 200 lines (Claude Code memory docs).
│                                Names DEVLOG.md in backticks, not as an @ import, so the growing log isn't loaded
│                                into every session; tells Claude to read DEVLOG's "Now" at the start of a session and
│                                to draft entries when a decision is made. Nothing personal: personal preferences stay
│                                in the maintainer's user-level instructions. Users never copy it (it isn't in skills/)
├── DEVLOG.md                    COMMITTED and public (D-014): how the set is designed and built. Three sections:
│                                Now (focus, next steps, blockers; edited in place), Decisions (D-001…, context /
│                                decision / rejected / consequences; never edited after acceptance, superseded by new
│                                entries; small changes are amended on the status line, D-036), Log (dated,
│                                append-only; days newest first, in order within a day). Explains WHY; CHANGELOG says
│                                WHAT changed for users. Never holds tokens, personal details or client information
├── STRUCTURE.md                 COMMITTED and public (D-016): THIS FILE. The planned file tree and design notes; the
│                                reference for every structural question and home of the pre-release checklist (note 3).
│                                Maintainer-facing: users don't need it. Updated when a decision changes the structure
├── .mcp.json                    Both servers. The official record of server versions and settings for every agent;
│                                Claude Code users copy it unchanged into their project:
│                                exact versions pinned in the npx args, NO token entry (works anonymously everywhere),
│                                no paths that depend on this repo, only an "mcpServers" block (easy to merge).
│                                The Socrata entry is named `socrata`, matching the registry's handoff text ("the
│                                `socrata` MCP"), and has NO env block: DATA_PORTAL_URL is left unset, so there's no
│                                default portal and every call must name its portal with `domain` (D-015).
│                                Users who want their own Socrata token add it themselves (see note 8).
│                                It also loads both servers in the maintainer's own sessions in this repo, for trying
│                                tools directly, so it stays at the root. The skills themselves don't load here (agents
│                                don't read skills/): testing them needs a separate test project, outside this repo,
│                                with skills/* copied into its skills folder
│
├── README.md                    The landing page: the ESSENTIALS only, with links to INSTALL.md and ADAPTING.md.
│                                Sections: what the set is and that it works as one set (naming both servers, with links);
│                                available skills (one line each, linking to each skill folder's README, hub first);
│                                requirements in one line (Node 22.16+, an agent that supports Agent Skills and MCP);
│                                quick install: the npx command pinned to the CURRENT TAG, plus "add both servers using
│                                the values in .mcp.json" and "works without a Socrata token";
│                                "Full instructions: INSTALL.md"; "Adapting and updating: ADAPTING.md";
│                                privacy (only the notes file's search terms go to the portals; the agent reads the profile and
│                                notes under its own privacy terms); following development (links to INSTALL.md,
│                                DEVLOG.md and STRUCTURE.md; kept after v1); credits and licenses (BetaNYC registry and
│                                its CC BY-SA 4.0 data, npstorey's server under MIT, the set's own license, and the
│                                project structure credit to Yan Holtz's dataviz-skills, and the influences: Data Feminism,
│                                Democracy's Data, DataStory).
│                                THE ONLY FILE THAT HOLDS THE REAL RELEASE TAG: every other doc writes <tag> and says
│                                "use the tag shown in the README", so a release updates the tag in one place.
│                                Images come from images/ with relative links (D-019). Before v1 shipped, it said the set
│                                was pre-release and not ready to install, and had no install command
├── INSTALL.md                   The full install guide (its header comment says <tag> stays as written, D-011).
│                                Sections: before you start (review before installing; where agents keep skills, the one
│                                allowed hint); copy the skills (npx `add …@<tag> --copy -a <agent>` only, D-024,
│                                and git, both with <tag>); add the MCP servers (merging into an existing .mcp.json; other agents use
│                                the same values); using your own Socrata app token (optional); commit; check it works;
│                                create cityskills-profile.md at your project root (optional, D-021); install for
│                                yourself in every project; not supported (chat apps, web or desktop, D-031).
│                                Covers GETTING SET UP only; adding skills and updating live in ADAPTING.md
├── ADAPTING.md                  For users, LIVING WITH THE SKILLS after install: writing their own skills on the two
│                                servers (scaffolded from the hub's assets/ templates, never the cityskills- prefix; each
│                                declares its place in its comes-after / goes-to section, with no registration anywhere),
│                                editing the cityskills-* skills or copying one to a name without the prefix to own it outright, the
│                                ownership rule, updating to a new version (the step-by-step process, moved here from
│                                the install guide: re-run npx at the new tag, or re-copy with git), opening with the
│                                warning: updating replaces every cityskills-* folder, commit first, put edits back from
│                                git diff; no git tutorials (D-022), and the VERSIONING PROMISE (what major/minor/patch
│                                mean for custom skills; the "Affects custom skills" and "Action required" sections)
├── AGENTS.md                    A fallback INDEX (D-023) for tools that don't load SKILL.md on their own and are working
│                                from this repo (a clone or the GitHub URL). Never copied into users' projects. Says
│                                "read skills/cityskills-core/SKILL.md first", then a table: skill / when to use /
│                                link to its SKILL.md. One row per skill (note 3, item 12)
├── CHANGELOG.md                 One version for the set; includes a section on changes that affect users' own skills.
│                                For users: what changed in each release and what they must do. Entry format in
│                                CLAUDE.md's release process; "Affects custom skills" and "Action required" whenever they
│                                apply. The heading format `## [X.Y.Z] - YYYY-MM-DD` is load-bearing: release step 6
│                                extracts the entry with awk into the annotated tag message, and `gh release create
│                                --notes-from-tag` turns that into the GitHub release notes. One text, three places. The
│                                top entry must match VERSION and the tag in README.md (note 3). Says WHAT changed;
│                                DEVLOG.md says why
├── LICENSE                      MIT, Copyright (c) 2026 David White (D-017). A copy also goes in the hub, because the root
│                                file isn't copied. Files quoting BetaNYC registry content stay CC BY-SA 4.0 and get their
│                                own LICENSE.txt with the credit, in that skill's folder
├── images/                      Images for the ROOT README only (D-019). Outside skills/, so never copied to users.
│                                Referenced with relative links, so they render at any tag. Images in a skill's README
│                                would have to live in that skill's folder and be copied to every user, so v1 has none
│
├── skills/                      SKILL FOLDERS ONLY: users copy everything in here, so nothing else belongs here
│   │
│   ├── cityskills-core/         The hub. Every other skill depends on it
│   │   ├── SKILL.md             Entry point: the workflow map (the set's own skills; users' skills declare their place
│   │   │                        in their own comes-after / goes-to sections), the rules for using the MCP servers
│   │   │                        (D-030: outside-NYC requests, combining with an organization's own data only on
│   │   │                        explicit confirmation, aggregate by default for data naming individuals, ArcGIS
│   │   │                        results as "available but not queryable here", confirming freshness live through
│   │   │                        Socrata, citing portal / dataset ID / as-of date; tool-level detail in mcp-tools.md),
│   │   │                        reading the profile (cityskills-profile.md at the project root, if present; continue
│   │   │                        with defaults if not and offer to create it; NEVER put its contents into a server
│   │   │                        query; adjust detail to "How much detail", respect "Things to avoid", and let the
│   │   │                        notes file's place win over "Focus area" when they differ), the working file (cityskills-notes.md at the project root, D-028: create it
│   │   │                        from assets/notes.example.md if missing and tell the user it may hold confidential
│   │   │                        details; every skill reads and updates it; send the servers ONLY what's under
│   │   │                        "Search terms", and ask before adding to that list), the main path (wonderings →
│   │   │                        missingness → data-biography → framing, any skill usable alone), and adding a
│   │   │                        skill (scaffold it
│   │   │                        from assets/)
│   │   ├── README.md            For PEOPLE, not agents (see note 9): what the hub is and why every other skill needs it,
│   │   │                        how to set up cityskills-profile.md at the project root, the ownership rule (which files
│   │   │                        updates replace), a short update reminder (commit before updating; updating replaces
│   │   │                        every cityskills-* folder), and a link to ADAPTING.md. It is the ONLY doc for people
│   │   │                        that reaches users' projects, so the reminder must live here. The link is a full GitHub
│   │   │                        URL to ADAPTING.md on main (a relative link would leave skills/; a tag would be a
│   │   │                        second place holding the real tag, against D-011). GitHub shows it when someone opens
│   │   │                        the folder
│   │   ├── LICENSE              Travels with the copied skills
│   │   ├── VERSION              The one place the set's version lives (e.g. 1.2.0). Held 0.0.0 (unreleased) until
│   │   │                        the v1.0.0 release commit (D-032); bumped only in release commits
│   │   ├── assets/
│   │   │   ├── profile.example.md   THE profile template (D-021). Users copy it to cityskills-profile.md at their
│   │   │   │                        PROJECT ROOT, not in the skills folder, where no update can touch it. Six headed
│   │   │   │                        sections, each optional, in plain prose (D-029): Organization, Goals and issues,
│   │   │   │                        Focus area, Audiences, How much detail, Things to avoid. The headings are a
│   │   │   │                        CONTRACT (note 4). A note beside "Things to avoid" says it may be the most
│   │   │   │                        sensitive field. No "my skills" section. Tells users it is never
│   │   │   │                        sent to the data portals but that their AI agent reads it (so the agent's own
│   │   │   │                        privacy terms apply) and it shapes what the agent searches for, and that a pointer to their
│   │   │   │                        own CLAUDE.md or AGENTS.md is enough if they already describe this there
│   │   │   ├── notes.example.md     Starter for the WORKING FILE (D-028). The first skill that needs it copies it to
│   │   │   │                        cityskills-notes.md at the user's PROJECT ROOT, automatically, one per project;
│   │   │   │                        updates never touch the copy. Fixed sections, in order: Questions (wonderings),
│   │   │   │                        Search terms (the ONLY text sent to the servers), Data map (missingness),
│   │   │   │                        Data biographies (data-biography, D-035), Framing notes (framing), Log (dated
│   │   │   │                        one-liners from every skill). Users' own skills
│   │   │   │                        add sections below these. Section names are a CONTRACT (note 4): renaming one is a
│   │   │   │                        major release. Says at the top that the file may hold confidential project details
│   │   │   │                        and that committing it is the user's choice
│   │   │   ├── SKILL.template.md    Starter for users' own skills (D-020). Not named SKILL.md, so no tool mistakes it
│   │   │   │                        for a skill. Fixed parts filled in: frontmatter, "read the cityskills-core skill
│   │   │   │                        first", pointer to mcp-tools.md, comes-after / goes-to section. The hub points
│   │   │   │                        agents here when a user asks to add a skill
│   │   │   └── README.template.md   Starter README for users' own skills (what it does, what it needs, credits). Not
│   │   │                            named README.md, so GitHub doesn't show it as this folder's README
│   │   └── references/
│   │       ├── mcp-tools.md     The ONLY file that names MCP tools. Starts with which server to use for what,
│   │       │                    then every tool on both servers (parameters, return fields, behavior to know),
│   │       │                    then common tool sequences
│   │       ├── handoff.md       How skills pass work on (D-028), users' skills included: the format of
│   │       │                    cityskills-notes.md (each section's purpose, who writes it, what an entry looks
│   │       │                    like), the rule that only "Search terms" is sent to the servers, how users' skills
│   │       │                    add their own sections, and the main path with its other links
│   │       │                    (missingness → wonderings, missingness → framing, data-biography → missingness)
│   │       └── <shared-topic>.md
│   │
│   ├── cityskills-wonderings/   (D-027) Helps users frame questions about their project in a way that helps them
│   │   │                        locate data. Shared prefix, so names never clash with users' skills.
│   │   │                        Shown here with ALL FOUR kinds of content the Agent Skills spec allows, plus
│   │   │                        README.md, as the reference layout for every skill. Only SKILL.md and README.md are
│   │   │                        required in this set; which optional folders wonderings actually uses is decided when
│   │   │                        it's designed (a skill includes scripts/, references/ or assets/ only when it has
│   │   │                        something to put there; see note 9)
│   │   │
│   │   ├── SKILL.md             1. REQUIRED (spec). The instructions the agent loads when the skill activates.
│   │   │                        Frontmatter: portable fields only. Body under 500 lines (spec: < 5,000 tokens recommended).
│   │   │                        Opens: "Part of cityskills. Read ../cityskills-core/SKILL.md first."
│   │   │                        Ends: comes after / goes to.
│   │   │                        Every pointer to a file below uses a relative path from the skill root, one level deep
│   │   │                        (e.g. references/<topic>.md), and says WHEN to read or run it
│   │   │
│   │   ├── README.md            REQUIRED in this set (not part of the spec). For PEOPLE, never instructions: what the
│   │   │                        skill does and doesn't do, what it needs (servers, scripts' runtime), credits and the
│   │   │                        license of any third-party content. Agents don't load it. GitHub shows it when someone
│   │   │                        opens the folder, and the root README's skill list links here
│   │   │
│   │   ├── scripts/             2. OPTIONAL (spec: "executable code that agents can run"). Self-contained, or with
│   │   │   └── <script>.<ext>      dependencies documented in SKILL.md and the `compatibility` field; helpful error
│   │   │                           messages. Language depends on what agents can run (spec names Python, Bash,
│   │   │                           JavaScript). No test files here: everything in skills/ is copied to users
│   │   │
│   │   ├── references/          3. OPTIONAL (spec: "additional documentation that agents can read when needed").
│   │   │   └── <topic>.md          Loaded on demand, so keep each file focused and small. Only material no other skill
│   │   │                           needs; anything shared goes in the hub's references/. Never names MCP tools
│   │   │                           (those live only in the hub's mcp-tools.md)
│   │   │
│   │   └── assets/              4. OPTIONAL (spec: "static resources"). Files the skill USES rather than reads as
│   │       └── <file>              guidance: templates (e.g. an output or report template), images, data files
│   │                               (lookup tables, schemas). Third-party content here needs its own LICENSE.txt
│   │
│   ├── cityskills-missingness/  (D-027) Shows what data is available, what data has gaps and what is absent
│   │   │                        altogether; often the story of the data is that it is absent. Same layout as
│   │   │                        wonderings: SKILL.md and README.md always; scripts/, references/, assets/ only when
│   │   │                        needed. What kinds of missingness it distinguishes (e.g. not found in the sources
│   │   │                        searched, not published, not collected) is settled when it's designed. Its README may
│   │   │                        credit Data Feminism (D'Ignazio and Klein), decided when the README is written
│   │   ├── SKILL.md
│   │   └── README.md
│   │
│   ├── cityskills-data-biography/  (D-035) Writes a data biography for each dataset the user chooses: who collected
│   │   │                        it, why, how, what it covers and leaves out, definitions, changes, what was done
│   │   │                        before publication, whose view shaped it, and fit for the question. Unknown answers
│   │   │                        are "Open question", never guesses. Writes to the notes file's "Data biographies"
│   │   │                        section. Same layout as wonderings. Its README credits the data biography to Heather
│   │   │                        Krause and We All Count (questions written independently; not affiliated or
│   │   │                        endorsed) and Data Feminism
│   │   ├── SKILL.md
│   │   └── README.md
│   │
│   └── cityskills-framing/      (D-027) Helps users avoid deficit framing when they report on data, in any form of data
│       │                        story (no prescribed story structure). Guidance is written in general terms from
│       │                        widely shared strengths-based practice, person-first language, naming systems rather
│       │                        than blaming individuals, and Data Feminism; not from any single proprietary framework,
│       │                        and SKILL.md never names or echoes Asset-Framing (a registered trademark). Seven
│       │                        principles, led by accuracy first: facts, numbers and harms are never changed or
│       │                        softened. Same layout as wonderings. Its README credits strengths-based practice and
│       │                        Data Feminism as the basis, and Trabian Shorters' Asset-Framing® as an inspiration, with
│       │                        a line saying the skill is not affiliated with or endorsed by him or BMe Community
│       ├── SKILL.md
│       └── README.md
```

**Not in this version:** evals and CI (no `evals/`, no `.github/workflows/`). The rules they would have enforced are checked by hand before each release (note 3), and the GitHub release is made from the annotated tag, whose message is the CHANGELOG entry (CLAUDE.md release steps 6–7).

## Notes

### 1. Why there's no plugin

A Claude Code plugin was considered and dropped because it works against the main goal, which is users adapting the skills:

- Plugin updates install into a fresh cache folder, so users' own skills and profile couldn't live alongside the set.
- Users' skills would sit in a different location from the set, so they couldn't link to the hub with a relative path.
- Changing one of the set's skills would mean making a renamed copy and blocking the original.
- Plugins work only in Claude Code.

Copying the skills into the user's project solves all four. What's lost: Claude Code's prompt that asks for the token and stores it securely, and plugin-managed updates. Neither is worth the cost for a set meant to be adapted.

### 2. The ownership rule

| Owned by the user | Owned by me, the author (replaced on update) |
|---|---|
| Their own skill folders (anything without the `cityskills-` prefix) | Every `cityskills-*` folder, including the hub |
| `cityskills-profile.md` (D-021) and `cityskills-notes.md` (D-028, created by the skills) at their project root; both gitignored in my repo, so never shipped | `.mcp.json` entries for the two servers |

- **An update replaces only my files.** Users' folders are never touched, because `cp` writes only to folders with my names and never deletes.
- **Users' skills declare their own place** in their comes-after / goes-to sections. Nothing registers them in the hub or the profile (D-021).
- **Users may edit my files.** If they do, they commit before each update and reconcile those edits with `git diff` afterwards, or copy the skill to a name without the prefix to own it outright. ADAPTING.md says this plainly, as a warning, without teaching git (D-022).
- **Users must never use the `cityskills-` prefix for their own skills.** Otherwise an update could overwrite them.

### 3. Requirements for installing by clone and copy

The layout of the repo *is* the install, so check these rules by hand before every release (there's no CI in this version):

1. `skills/` holds only skill folders.
2. No skill links outside `skills/`. The only relative links allowed are one level up, to another skill (e.g. `../cityskills-core/references/mcp-tools.md`).
3. No build step: what's in `skills/` at a tag is exactly what users get.
4. Every release is a tag. The README always installs a tag, never `main`.
5. The license travels with the skills (`skills/cityskills-core/LICENSE` and `license:` in each SKILL.md's frontmatter).
6. The version travels with the skills (`skills/cityskills-core/VERSION`).
7. `.mcp.json` works unchanged in another project.
8. A filled-in `cityskills-profile.md` or `cityskills-notes.md` is never committed.
9. The user templates are named `SKILL.template.md` and `README.template.md`, in the hub's `assets/`.
10. Every skill uses the `cityskills-` prefix.
11. No symlinks anywhere in the repo, because they break when cloned on Windows.
12. Every skill folder has a `SKILL.md` and a `README.md`, and is listed in the root README, AGENTS.md and the hub's workflow map. When a skill's description changes, its AGENTS.md "When to use" text is updated to match.
13. `.mcp.json` pins exact server versions and has no `SOCRATA_APP_TOKEN` entry.
14. No `.gitkeep` files left in `skills/` (placeholders from development; everything in `skills/` is copied to users).
15. The version matches everywhere it appears: `skills/cityskills-core/VERSION`, the top CHANGELOG heading and the tag in README.md.

A quick manual install test before tagging: copy `skills/*` into an empty project's skills folder, open a few skills, and confirm their links resolve. Then, in another empty project, run the real install against the commit about to be tagged: `npx skills add davidwhitenyc/cityskills@<full-commit-sha> --copy -a <agent>` (the CLI pins to a full SHA, D-032). Also open that project in a desktop app's coding mode and check that it loads the project `.mcp.json` servers (unverified in the docs, D-031).

### 4. Contract files

Users' skills depend on some of my files, so changing them can break users' skills even though no user file changed:

- `skills/cityskills-core/SKILL.md`: how the workflow map and profile are read
- `references/handoff.md`
- `references/mcp-tools.md`
- `assets/profile.example.md`: section names and fields
- `assets/notes.example.md`: the working file's section names (D-028)

Changes to these follow the versioning promise in ADAPTING.md and are listed under "Affects custom skills" in the CHANGELOG. The release steps live in the committed `CLAUDE.md` (D-013), so they're public without being a separate guide. Add a fuller maintainer guide only if a co-maintainer joins or organizations start maintaining forks.

### 5. How the skills work together

- The hub's SKILL.md holds the workflow map. It covers the set's own skills; users' skills declare their place in their own comes-after / goes-to sections (D-021).
- Every skill opens by sending the agent to the hub and ends with comes-after / goes-to.
- The main path is wonderings → missingness → data-biography → framing, and any skill can be used alone (D-028, D-035).
- Skills pass work on through `cityskills-notes.md` at the project root, whose format `handoff.md` defines. Only its "Search terms" section is sent to the servers.
- MCP tool names appear only in `mcp-tools.md` (checked by hand before release; see note 3).

**Resolved by the portability rule (note 7):** the hub is a normal skill that can be loaded on its own, and serves as the entry point. `disable-model-invocation` is Claude Code-only, so it isn't used. The hub's description stays broad and the other skills' descriptions stay narrow, so they don't compete for the same requests.

### 6. Compatibility limits

- **Agent Skills spec:**
  - `name`: lowercase letters, digits and hyphens, 64 characters or fewer, matching the folder name.
  - `description`: 1,024 characters or fewer.
  - Keep each SKILL.md under 500 lines.
  - Portable frontmatter fields: `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`.
  - Source: https://agentskills.io/specification
- **Claude Code:** `description` plus `when_to_use` is cut off at 1,536 characters. It loads skills only from `.claude/skills/` (project), `~/.claude/skills/`, `--add-dir` folders, plugins and claude.ai. It does **not** read `.agents/skills/`, even as a fallback. Sources: https://code.claude.com/docs/en/skills and https://code.claude.com/docs/en/memory
- **npx skills:** finds `skills/<name>/SKILL.md`. Project installs default to the agent's project folder (`.claude/skills/` for Claude Code). `--copy` installs real files instead of symlinks. Source: https://github.com/vercel-labs/skills
- **Chat apps (Claude.ai and desktop chat):** one skill per ZIP upload, descriptions of 200 characters or fewer, and "skills can't explicitly reference other skills"; no project folder for the notes file or profile. Out of scope (D-031). Source: https://support.claude.com/en/articles/12512198-creating-custom-skills. A desktop app's coding mode loads project skills like any coding agent (https://code.claude.com/docs/en/desktop); whether it loads a project `.mcp.json` is checked in the install test (note 3).

### 7. Agent-neutral support policy

The author supports **one install sequence that works for any agent** and documents nothing specific to a single agent.

| The author maintains | Others maintain |
|---|---|
| The skills, written with portable features only | Where each agent keeps skills (the npx CLI's agent list, each agent's docs) |
| `.mcp.json`: the official record of server versions and settings | Server setup for each agent (the two servers' READMEs, each agent's MCP docs) |
| One agent-neutral install sequence (INSTALL.md, with the essentials in README.md) | Everything specific to one agent |

**Portable features only:**

- Frontmatter uses only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`.
- Instructions never name agent-specific mechanisms (e.g. "use the Skill tool"). Write "follow the `cityskills-core` skill" instead.
- No per-agent setup docs, per-agent folder tables or agent-specific commands in the repo. The install guide's one allowed hint: "Claude Code reads `.claude/skills/`; many other agents read `.agents/skills/`."

### 8. The Socrata app token

- **Optional.** Without it, portals apply their anonymous rate limit, and nothing else changes. Verified in the server source: `src/utils/api.ts` sends `X-App-Token` only when the variable is set and non-empty.
- **The shipped `.mcp.json` has no token entry.** It works anonymously in every agent, and there's no agent-specific syntax for referring to environment variables.
- **Users who want their own token:**
  - store it in an environment variable;
  - add an `env` block with `SOCRATA_APP_TOKEN` to the `socrata` server in their own MCP settings, referring to that variable (the shipped entry has no `env` block, D-015);
  - never commit the token itself; if their agent can't refer to environment variables in project settings, use user-level MCP settings instead.

  The steps are in INSTALL.md ("Using your own Socrata app token"). README.md links there.
- **Updating:** ADAPTING.md's update steps tell users to edit their MCP settings by hand rather than copying `.mcp.json` over them, so their token entry survives.
- **Server behavior** that goes in `mcp-tools.md`:
  - `get_data` with `type: "metrics"` fetches the row count with a direct, anonymous request, so that count always uses the anonymous rate limit.
  - The server sends the token exactly as given, so it must have no surrounding spaces.

### 9. What goes in a skill folder

The Agent Skills spec defines one required file and three optional folders. Source: https://agentskills.io/specification

| Kind | Required? | What it's for | When the agent loads it |
|---|---|---|---|
| `SKILL.md` | Yes (spec) | The instructions: frontmatter plus a body under 500 lines | Name and description at startup (~100 tokens); the body when the skill activates |
| `scripts/` | Optional | Code the agent runs instead of writing it each time | Only when SKILL.md says to run it |
| `references/` | Optional | Guidance the agent reads when a step needs more detail | Only when SKILL.md points to it, with a condition attached |
| `assets/` | Optional | Files the skill uses: templates, images, data files | Only when a step needs it |
| `README.md` | Yes (this set's rule, not the spec) | Context for people: what the skill does, what it needs, credits | Never; agents don't need it |

Rules:

- **SKILL.md is for agents; README.md is for people.** The same split as the layout exemplar, https://github.com/holtzy/dataviz-skills. Instructions never go in the README, and credits or promotion never go in SKILL.md.
- **File references stay one level deep** from SKILL.md, using relative paths from the skill root (spec). The one exception is the `../cityskills-core/` link to the hub.
- **Only include the optional folders a skill needs.** An empty `scripts/` or `assets/` folder tells users nothing.
- **Everything in a skill folder is copied to users**, because there's no build step. Nothing for development only (tests, scratch files) belongs there.
- **The READMEs in `cityskills-*` folders belong to me**, like every other file there, and are replaced on update. Users who want notes on their own skills write a README in those skills' folders.
- **The hub's `assets/` holds a `README.template.md`** next to `SKILL.template.md` (D-020), so users' own skills follow the same pattern. It isn't named README.md, so GitHub doesn't show it as the folder's README.
