# cityskills devlog

How this skill set is being designed and built: current focus, the decisions behind it, and a dated log.
For what changed in each release, see CHANGELOG.md.

Conventions: ISO dates. Decisions are numbered permanently and never edited after acceptance; a changed mind is a new decision that supersedes the old one. Log entries are append-only: days newest first, entries within a day in the order they happened. Only "Now" is edited in place.

## Now

**Focus:** v1.0.1 is released (spelling fixes only; v1.0.0 has the same content otherwise). Next: the deferred checks (desktop coding mode loading `.mcp.json`, D-031; live trial requests), then the "After v1" list. Fixes from those go out as patch or minor releases.

**Road to v1:**
1. ~~Repo setup: git init, first commit, public GitHub repo.~~ Done 2026-12-06.
2. ~~**Author's decisions.**~~ Done 2026-12-06. Decided: chat apps out of scope (D-031); scope, NYC only (D-025); audience (D-026); the first three skills, wonderings, missingness and framing (D-027); how they connect, with a shared `cityskills-notes.md` working file (D-028); profile fields (D-029); server rules for the hub (D-030); no pre-release, VERSION 0.0.0 until 1.0.0 (D-032); hero image, one opaque PNG (D-033). All listed author decisions are made.
3. **Verification** (not blocked; can run now):
   - ~~Full tool parameter schemas for both servers from source, including what `how_to_query` returns.~~ Done 2026-12-06.
   - ~~`npx skills add`: whether `@<tag>` pinning works, and what `add` does when the folders already exist.~~ Done 2026-12-06 (D-024).
4. ~~**Hub and contract files**~~ Done 2026-12-06. In drafting order: hub SKILL.md → `mcp-tools.md` → `handoff.md` → in the hub's `assets/`: `profile.example.md`, `notes.example.md`, `SKILL.template.md`, `README.template.md` → the hub's README.md and LICENSE copy. Done already: `.mcp.json`, VERSION (`0.0.0`).
5. ~~**The skills:**~~ Done 2026-12-06: `cityskills-wonderings`, `cityskills-missingness`, `cityskills-data-biography` (D-035), `cityskills-framing`.
6. ~~**Root docs:**~~ Done 2026-12-06: README.md (with the hero image), INSTALL.md, ADAPTING.md, AGENTS.md, CHANGELOG.md.
7. **Release v1.0.0:** done 2026-12-06: pre-release checklist, copy-install test, npx install from the commit SHA. Deferred: the desktop coding-mode check (D-031) and trial requests with a live agent. Released 2026-12-06: tag `v1.0.0`, GitHub release, install from the tag verified.

**After v1 (not blocking the release):**
- Consider adding some of the six other BetaNYC servers the registry hands off to (D-034): NYC311 (`@betanyc/nyc-311-mcp`), NYC Council (`@betanyc/nyc-council-mcp`), NYS Senate (`@betanyc/nys-openlegislation-mcp`), NYC Comptroller (`@betanyc/nyc-checkbook-mcp`), NYC City Record (`@betanyc/nyc-record-mcp`) and MTA (`mta-mcp`). Each needs checking (package, version, keys, licence) and adds setup and testing; each addition is a minor release.

## Decisions

Decisions D-001 to D-008 were made in earlier planning sessions and recorded here retroactively on 2026-12-06. Decisions before D-018 write the set's name as the placeholder `<set>`; read it as `cityskills`.

### D-036 · Devlog rules: what earns a decision, amending, what the Log records · 2026-12-07 · Accepted
**Context:** after v1, a review of the devlog found three problems. Decisions of very different weight got the same treatment (D-025 scope, D-033 hero image). D-033's text no longer matches the repo (the file name and alt text changed during implementation), and only the Log and CLAUDE.md's summary say so. Many Log lines repeat what the commits already say.
**Decision:** a choice gets a D-number only when it would be costly to undo or someone would reasonably ask "why not X?"; smaller choices are Log lines. A change of direction is a new decision that supersedes the old one. A small change made during implementation is a Log line, plus "Amended by Log YYYY-MM-DD" on the old decision's status line. Log lines record findings and verification, not activity. The rules live in CLAUDE.md's "Start of every session".
**Rejected:** editing decisions in place when details change (loses the history D-014 protects); one file per decision now (too much ceremony at 36 decisions; raise it if Decisions passes about 50).
**Consequences:** refines D-014 and doesn't replace it. Earlier decisions aren't reclassified. D-033's status line gets "Amended by Log 2026-12-06" under the new rule.

### D-035 · A fourth skill: data-biography · 2026-12-06 · Accepted
**Context:** once users have chosen datasets, knowing where each came from (who collected it, why, how, what it leaves out) helps them use it fairly and explain it honestly. The data biography comes from Heather Krause and We All Count, and fits *Data Feminism*'s attention to how data is made. A web search found no trademark on the term, and the author checked We All Count's course page: no mark.
**Decision:** v1 adds `cityskills-data-biography`. The main path becomes wonderings → missingness → data-biography → framing, with a new link from data-biography back to missingness when a dataset can't support the question. The notes file gains a sixth section, `## Data biographies`, between Data map and Framing notes. Each biography answers nine questions written independently for cityskills (who, why, how, coverage, definitions, changes, before publication, whose view, fit), cites a source for each answer, and records unknowns as "Open question". Its README credits Heather Krause and We All Count, says the skill is not affiliated with or endorsed by them, and credits *Data Feminism*.
**Rejected:** a separate biography file per dataset (more files and a naming scheme); reproducing a published biography template (written independently instead); shipping it after v1 (it completes the path, and the notes file's contract is free to change before v1).
**Consequences:** amends D-027 (four skills) and D-028 (six notes sections). `handoff.md`, `notes.example.md`, the hub's SKILL.md and README, missingness, the root README, INSTALL.md, AGENTS.md and STRUCTURE.md updated to match.

### D-034 · v1 ships with two servers; other BetaNYC servers come later · 2026-12-06 · Accepted
**Context:** the registry's `how_to_query` can hand off to six other BetaNYC servers (`data/handoffs.json` at v0.4.0): NYC311, NYC Council, NYS Senate, NYC Comptroller, NYC City Record and MTA. Several fit the NYC civic audience, but each adds setup (some need API keys), testing and an `.mcp.json` entry.
**Decision:** v1 ships with the two servers only. When `how_to_query` names another server, the hub tells the user it exists and is a separate install; missingness labels that data "available through another tool, not queryable here". Adding any of the six is listed under "After v1".
**Rejected:** adding them before v1 (delays the release for unverified setup work).
**Consequences:** each later addition is a minor release with an "Action required" line for the new MCP settings.

### D-033 · Hero image: one opaque PNG · 2026-12-06 · Accepted · Amended by Log 2026-12-06
**Context:** D-019 left open whether the README image needs separate light and dark versions. The planned image is large text on a solid or simple background, in a cutout style.
**Decision:** one fully opaque PNG, `images/hero.png`, about 1280 × 640 px and under about 500 KB, with no transparency (including inside cutout letters). Its text is the tagline, and its alt text repeats it: "cityskills: Find NYC data, know its limits, tell your story."
**Rejected:** separate light and dark images with `<picture>` (two files to keep in step; an opaque banner reads correctly in both themes); transparent backgrounds or letters (text can disappear in dark mode).
**Consequences:** when the image is added, the README placeholder comment becomes the image line and `images/.gitkeep` is deleted. The same file may serve as the repo's social preview image. The README's bold line uses the same tagline.

### D-032 · No pre-release; VERSION is 0.0.0 until 1.0.0 · 2026-12-06 · Accepted
**Context:** the first public run of the tag-pinned install could happen under the versioning promise. The skills CLI also pins to a full commit SHA (`isVersionPin` in `src/sources/parser.ts`, skills 1.10.1), so the real install can be tested without a tag.
**Decision:** the first release is v1.0.0, with no release candidates or 0.x tags. Before tagging, the manual install test runs `npx skills add davidwhitenyc/cityskills@<full-commit-sha> --copy -a <agent>` against the commit to be tagged. `skills/cityskills-core/VERSION` holds `0.0.0` (unreleased) until it becomes `1.0.0` in the release commit.
**Rejected:** `v0.x` tags (look like real releases and blur the versioning promise); release candidates `v1.0.0-rc.N` (extra release rounds; the commit-SHA test covers the main risk).
**Consequences:** no pre-release steps in the release process. Problems found after v1.0.0 are fixed under the normal promise (patch or minor).

### D-031 · Chat apps are out of scope · 2026-12-06 · Accepted
**Context:** Claude.ai and the chat side of desktop apps install skills one at a time as uploads (descriptions of 200 characters or fewer), and "skills can't explicitly reference other skills" (support.claude.com, "Creating custom skills"). They also have no project folder. Desktop apps that include a coding agent load project skills like any coding agent (code.claude.com/docs/en/desktop).
**Decision:** cityskills supports agents that load skills from a project folder and run local MCP servers, whether in a terminal or a desktop app. Chat apps, on the web or desktop, are out of scope.
**Rejected:** a separate chat edition (self-contained skills with short descriptions and no hub, notes file or profile: a second product to maintain).
**Consequences:** INSTALL.md's "Not supported" section names chat apps and gives the reasons in one line. Coding agents with a desktop interface are covered by the general instructions, which lowers the setup floor for less technical users (D-026) without naming a specific app (D-006). Unverified: whether a desktop coding mode loads a project `.mcp.json`; check in the manual install test before release.

### D-030 · Server rules the hub enforces · 2026-12-06 · Accepted
**Context:** every skill shares the same standing rules for using the servers and handling what they return. They follow from scope (D-025), audience (D-026), the notes file (D-028) and known server limits.
**Decision:** the hub's SKILL.md sets six rules for every skill:
- **a. Places outside NYC:** say plainly that cityskills covers NYC; offer the registry's general help (which portal covers that place) without NYC-specific guidance; don't refuse outright.
- **b. Combining with an organization's own data** (e.g. voter, member or donor lists): never without the user's explicit confirmation each time; when asked, say what will be combined and that it leaves the public-data scope.
- **c. Public data that names individuals:** work at aggregate level by default (counts, rates, areas); show names only when the user asks, noting that the data is public but sensitive; never put named individuals in "Search terms".
- **d. ArcGIS results:** report them with the FeatureServer link the registry gives; missingness labels them "available but not queryable here", not "absent".
- **e. Freshness:** the registry's index is a snapshot; before relying on a dataset's freshness or existence, confirm it live through the Socrata server (last updated, row count). Missingness always confirms before calling something stale or absent.
- **f. Citing sources:** every dataset mentioned names its portal, dataset ID and as-of date.

**Rejected:** refusing out-of-scope places (the servers still work there); combining or naming individuals by default (conservative defaults suit an audience with mixed compliance obligations; users can still ask).
**Consequences:** the rules live in the hub's SKILL.md (a contract file); tool-level detail for d and e lives in `mcp-tools.md`. Users' own skills inherit them by reading the hub first. Closes the ArcGIS question noted in CLAUDE.md's server quirks.

### D-029 · Profile fields · 2026-12-06 · Accepted
**Context:** D-021 made the profile hold the user's organization or project goals; D-028 moved project work into `cityskills-notes.md`. The profile keeps only what is stable and shapes every session.
**Decision:** `profile.example.md` has six headed sections, each optional, in plain prose:
- **Organization:** who you are or your role, in a sentence.
- **Goals and issues:** what you work on.
- **Focus area:** a standing place focus, if any. A project-specific area goes in the notes file's Questions section, and the notes file wins when the two differ.
- **Audiences:** who you report to (e.g. the public, members, officials, funders).
- **How much detail:** how much query detail, method and caveats you want to see.
- **Things to avoid:** topics, data or framings that are off-limits for your organization.

**Rejected:** a strict form (more predictable for the skills, but more work and off-putting for less technical users, against D-026); places only in the profile, or only in the notes (a standing focus and a project area are different things); "Technical level" as a heading (asks users to label themselves; "How much detail" describes what they want).
**Consequences:** the six headings are a contract (note 4); renaming one is a major release. The hub adjusts detail to "How much detail" and respects "Things to avoid". Like everything outside "Search terms", the profile is never sent to the servers. "Things to avoid" may be the most sensitive field, so the template says so beside it. Narrows D-021's "nothing else" to these six fields.

### D-028 · How the skills connect: a main path and a shared working file · 2026-12-06 · Accepted · Path and sections amended by D-035
**Context:** with the three skills defined (D-027), they need a shape and a way to pass work on. The work spans sessions, and the agent needs a guide for what it may send to the servers.
**Decision:**
- **Shape:** wonderings → missingness → framing is the main path, but each skill also works alone and asks for what it's missing. Two backward links: missingness → wonderings (reframe when data is absent) and missingness → framing (when absence is the story).
- **Working file:** every skill reads and updates one file per project, `cityskills-notes.md` at the project root, created automatically by the first skill that needs it. It has fixed sections: Questions, Search terms, Data map, Framing notes and Log. Users' own skills may add sections below these. `handoff.md` defines the format; a starter copy lives at `assets/notes.example.md` in the hub.
- **Search terms:** the agent sends the servers only what's listed under "Search terms" and asks before adding to it. Everything else in the file stays local.
- When a skill creates the file, it tells the user, and says the file may hold confidential project details, so committing it is their choice.

**Rejected:** a strict pipeline (forces every user through every step); independent tools with no order (loses the arc); handoffs in the conversation only (lost between sessions); saving only when the user asks (the file is what guides the servers, so it should always exist); one file per investigation (a folder and a choice each time; can come later).
**Consequences:** the user owns the file; updates never touch it. Its section names join the contract files (via `handoff.md` and `assets/notes.example.md`), so changing them is a major release. This repo's `.gitignore` ignores `cityskills-notes.md`, so a test file is never committed. The profile holds who the user is; the notes file holds what they're working on.

### D-027 · The first three skills · 2026-12-06 · Accepted · A fourth added by D-035
**Context:** with scope (D-025) and audience (D-026) settled, the author defined the skills for v1.
**Decision:** v1 has three skills besides the hub:
- `cityskills-wonderings`: helps users frame questions about their project in a way that helps them locate data.
- `cityskills-missingness`: shows what data is available, what data has gaps and what is absent altogether; often the story of the data is that it is absent.
- `cityskills-framing`: helps users avoid deficit framing when they report on data. Its guidance is written in general terms, from the broad asset-based approach, not from any single proprietary framework.

Querying and analysing data is left to the agent's general ability, guided by the hub's server rules; there is no querying skill in v1.
**Rejected:** naming the third skill `asset-framing`: Asset-Framing® is a registered trademark of Trabian Shorters, and naming a public tool after it would suggest affiliation with a method he licenses.
**Consequences:** three new folders, each with SKILL.md and README.md, plus rows in the README, AGENTS.md and the hub's workflow map. `cityskills-framing`'s README credits two influences: Trabian Shorters' Asset-Framing® (with a line saying the skill is not affiliated with or endorsed by him or BMe Community) and *Data Feminism* by Catherine D'Ignazio and Lauren F. Klein. What missingness distinguishes (e.g. not found, not published, not collected) is settled when the skill is designed. How the skills connect, and whether users can start at any of them, is decision 4.

### D-026 · Audience: people doing data work for civic change · 2026-12-06 · Accepted
**Context:** the skills' purpose, tone and profile fields depend on who uses them. Using them requires a coding agent with MCP and Node 22.16+, which sets a technical floor.
**Decision:** cityskills is for people doing data work for civic change: data staff, analysts, organizers, advocates and trainers at community groups, advocacy organizations, nonprofits, unions and the vendors who support them, who use public data to understand their communities, plan their work and tell the story of the data to the public, stakeholders and officials. Technical skill varies across this group, so the skills must serve experienced data staff and less technical users alike. The skills are nonpartisan: they work only with public data and take no side.
**Rejected:** a general open-data audience (journalists, researchers, the public), because a focused audience lets the skills speak to real practitioner tasks.
**Consequences:** the setup (coding agent, MCP, Node) suits data staff more than organizers; less technical users will often depend on a data person to install it. The profile's organization and project goals may be confidential, which raises the stakes of D-021's privacy rule.

### D-025 · Scope: New York City only · 2026-12-06 · Accepted
**Context:** both servers are statewide: the registry covers all 224 New York portals, and the Socrata server works on any portal named with `domain`. Scope therefore decides where the skills carry place-specific knowledge (identifiers, boundaries, agencies, portal quirks) and what is tested before each release, not what the tools can reach.
**Decision:** cityskills covers New York City's five boroughs. Scope is defined by subject, not portal: data about NYC, from whichever portal publishes it (NYC Open Data, data.ny.gov and other registry sources covering the city). Place-specific guidance and release testing are NYC only.
**Rejected:** all of New York State (heterogeneous portals, shallow place guidance, a far larger testing promise, and a name that needs explaining); statewide mechanics with NYC-depth guidance (two levels of quality to label and explain); NYC Open Data alone (misses NYC data published on data.ny.gov, against D-015's reasoning).
**Consequences:** the name fits without explanation (closes D-018's open point). Widening scope later is a minor release; narrowing would have been breaking. How the skills handle requests about places outside NYC is a hub rule, decided with the other server rules (decision 6). D-015 stands: NYC data spans more than one portal, so there's still no default portal.

### D-024 · The npx command names the agent · 2026-12-06 · Accepted
**Context:** D-022 documented `npx skills add <owner>/cityskills@<tag> --copy`. Testing skills 1.10.1 showed that without `-a` the CLI always includes the `.agents/skills` agents, so with `--copy` a Claude Code user gets two independent copies of every skill. Re-running `add` replaces each skill folder entirely (edits and stray files are deleted; other folders are untouched). Every project install also writes `skills-lock.json`.
**Decision:** INSTALL.md documents `npx skills add <owner>/cityskills@<tag> --copy -a <agent>`, linking to the CLI's agent list for names (repeat `-a` for more than one agent; add `-g` for a personal install). It tells users to check that the summary shows `@ <tag>`, and mentions `skills-lock.json`. Updates re-run the same command, after the commit-first warning from D-022. `update`, `--prune` and `check` stay undocumented.
**Rejected:** omitting `-a` (duplicate copies); pinning the CLI version, e.g. `skills@1.10.1` (another version to maintain; the `@ <tag>` check catches the old-CLI case).
**Consequences:** tags must keep the `vX.Y.Z` form; a single-number tag would be read as a skill name. Supersedes D-022.

### D-023 · AGENTS.md is a fallback index · 2026-12-06 · Accepted
**Context:** in the copy model, a root AGENTS.md never reaches users' projects. The layout exemplar (holtzy/dataviz-skills) uses its AGENTS.md as an index for tools that don't load `SKILL.md` on their own.
**Decision:** AGENTS.md is that index: read `cityskills-core` first, then a table of the skills (when to use, link to each SKILL.md). Its audience is tools working from this repo (a clone or the GitHub URL), not users' projects.
**Rejected:** dropping it (loses a cheap fallback); using it for maintainer instructions aimed at non-Claude agents (CLAUDE.md holds those; two rule files would drift).
**Consequences:** one row per skill, already required by checklist item 12. A non-Claude agent working on this repo reads it as an index, not as rules.

### D-022 · npx for installing only; updates come with a warning, not git guidance · 2026-12-06 · Superseded by D-024
**Context:** D-005 allows installing with git or `npx skills add … --copy`. How `npx skills update`, `--prune` and `check` behave is unverified, and teaching users git is out of scope.
**Decision:** npx is documented only as `npx skills add <owner>/cityskills@<tag> --copy`, for installing and, at a new tag, re-installing. `update`, `--prune` and `check` are not documented. The git route stays. ADAPTING.md's update section opens with a warning: updating replaces every `cityskills-*` folder; commit first; put edits to our skills back from `git diff`; or copy a skill to a name without the prefix to own it outright (it then gets no updates).
**Rejected:** dropping npx (users would have to find their agent's skills folder themselves, and Node 22 is required anyway); documenting the full npx command set (unverified, and more to keep current); a vendor-branch update route (teaches git).
**Consequences:** the npx verification narrows to two questions: whether `@<tag>` pinning works, and what `add` does when the folders already exist.

### D-021 · The profile holds the user's context and lives at the project root · 2026-12-06 · Accepted
**Context:** D-003 made `profile.md`, inside the hub, a register of users' skills plus an undefined "context" section. That put a user's file inside a folder that updates replace. The register also duplicated each skill's own comes-after / goes-to section and would drift.
**Decision:** the profile holds information about the user's organization or project goals, and nothing else. Users copy `skills/cityskills-core/assets/profile.example.md` to `cityskills-profile.md` at their project root. The hub reads it if it exists, continues with defaults if not, and offers to create it. Users' skills aren't registered anywhere: each declares its place in its comes-after / goes-to section. The profile shapes the work; its contents never go into a server query.
**Rejected:** keeping it in the hub (needs an exception to "updates replace every `cityskills-*` folder", and is lost if a user deletes the folder before re-copying); a non-prefixed folder in the skills directory (a folder with no SKILL.md); a "my skills" section, required or optional (duplicates each skill's own section and drifts).
**Consequences:** no update can touch the profile, and it's committed with the user's project. One profile per project, even with global installs. The hub's workflow map lists only the set's own skills. Contract files change: `profile.example.md` moves to `assets/`, and the hub's SKILL.md defines how the profile is read. This repo's `.gitignore` ignores `cityskills-profile.md`, so a test profile is never committed. Supersedes D-003.

### D-020 · Templates for users' skills live in the hub's `assets/` · 2026-12-06 · Accepted
**Context:** the planned root `templates/skill/` folder sat outside `skills/`, so neither copying `skills/*` nor npx delivered it. The Agent Skills spec names templates as an example of `assets/`.
**Decision:** `SKILL.template.md` and `README.template.md` move to `skills/cityskills-core/assets/`, and the root `templates/` folder is dropped. The hub's SKILL.md points agents there when a user asks to add a skill.
**Rejected:** a root `templates/` folder (never reaches users, so ADAPTING.md would need a "fetch them from GitHub at `<tag>`" step); a separate templates skill (a skill with nothing for agents to do).
**Consequences:** the templates travel with every install and are replaced on update like the rest of the hub. Their `.template.md` names keep tools from treating them as a skill or a README.

### D-019 · README images live in a root `images/` folder · 2026-12-06 · Accepted
**Context:** the README needs images, and no planned folder fits: `skills/` is copied to users, the spec reserves a skill's `assets/` for files the skill uses, and `.github/` suggests the CI that D-010 ruled out.
**Decision:** a root `images/` folder, referenced from README.md with relative links. In v1, images appear only in the root README.
**Rejected:** inside `skills/` (copied to every user); `.github/` (looks like CI); `docs/images/` (a folder tree for one purpose).
**Consequences:** images never reach users and render at any tag. Separate light and dark images (`<picture>`) mean two files per image, so decide before making one. Images in a skill's README would have to live in that skill's folder and would be copied to every user.

### D-018 · The set is named cityskills · 2026-12-06 · Accepted
**Decision:** the project, the repo and the skill-folder prefix are all `cityskills`. The hub is `cityskills-core`; every other skill is `cityskills-<name>`.
**Rejected:** using cityskills only as the project name and choosing a separate, shorter prefix (two names to explain, and the connection between repo and skills less obvious).
**Consequences:** the prefix is fixed once v1 ships, because renaming it breaks every install. `cityskills-core` is 15 characters, well within the spec's 64. The name suggests a city focus; the NYC-only vs all-NY scope decision is still open, and an all-NY set would need to explain the name.

### D-017 · MIT licence, copyright held personally · 2026-12-06 · Accepted
**Context:** users copy the skills into their own (often private) projects, adapt them and commit them. The licence should make that frictionless and keep credit on the copies.
**Decision:** MIT, "Copyright (c) 2026 David White". `LICENSE` at the root; a copy in `skills/<set>-core/LICENSE` when the hub is created, so it travels with every install; `license: MIT` in every SKILL.md's frontmatter. Any file that quotes BetaNYC registry content stays CC BY-SA 4.0, with its own `LICENSE.txt` and credit in that folder.
**Rejected:** Apache-2.0 (its patent grant adds length and a NOTICE convention for no benefit to prose instructions); CC BY 4.0 or an MIT + CC BY dual licence (Creative Commons advises against CC for software; two licences means a rule for which applies where); CC BY-SA 4.0 (share-alike on distribution adds friction and uncertainty for organizations adapting the skills).
**Consequences:** the only condition on users is keeping the notice, which the hub's LICENSE copy already satisfies.

### D-016 · The planning folder becomes the repo · 2026-12-06 · Accepted
**Context:** D-012 planned a separate product repo built from private planning files. With the example project removed and CLAUDE.md and the devlog public (D-013, D-014), nothing private remains in the planning folder.
**Decision:** the planning folder is renamed and becomes the repo. The structure plan is kept as a committed root `STRUCTURE.md` (the reference for structural questions and home of the pre-release checklist). The install draft becomes `INSTALL.md` in place, marked as a draft. `.gitignore` covers `skills/*/profile.md`, `.claude/settings.local.json`, `.env` and `.DS_Store`.
**Rejected:** a separate repo seeded by copying (more steps, and the planning history wouldn't be public); `docs/structure.md` (a folder for one file, as with D-014).
**Consequences:** the whole design history is public from the first commit. Supersedes D-012.

### D-015 · No default Socrata portal; the server is named `socrata` · 2026-12-06 · Accepted
**Context:** in socrata-mcp-server 0.9.2, `DATA_PORTAL_URL` only sets a default portal for calls that name none. `get_data` takes `domain` and `fetch` accepts `dataset:<host>:<id>`; `search` has no portal argument and is refused without a default. The registry's handoff always names the portal (`query_with: { mcp: "socrata", domain, dataset_id }`; `how_to_query` says "use the socrata MCP's get_data tool with domain='…'").
**Decision:** the shipped `.mcp.json` leaves `DATA_PORTAL_URL` unset, so the Socrata entry has no `env` block at all. The entry is named `socrata`, matching the registry's handoff text. Every Socrata call in the skills passes `domain` explicitly.
**Rejected:** defaulting to `data.cityofnewyork.us` (the server README's example). A call that forgets `domain` would silently go to NYC, return "not found" for another portal's dataset, and the agent might conclude the data doesn't exist; the tool descriptions would also steer agents toward NYC. Defaulting to `data.ny.gov` has the same flaw. Holds for either scope: NYC-relevant data also lives on data.ny.gov.
**Consequences:** a forgotten `domain` fails loudly, with an error saying how to fix it. The `search` tool is unavailable; skills use `get_data` with `type: "catalog"` and a `domain` (the server's own suggestion) or the registry's `search_datasets`. People using the Socrata server outside the skills can set `DATA_PORTAL_URL` in their own MCP settings. `mcp-tools.md` explains why our config differs from the server README.

### D-014 · Adopt a devlog · 2026-12-06 · Accepted
**Context:** the project is developed in public, and decisions and next steps need a home that Claude and readers can both find.
**Decision:** one `DEVLOG.md` at the repo root with three sections: Now (edited in place), Decisions (numbered, never edited after acceptance), Log (dated, append-only). Started in the planning folder and moved into the new repo as one of its first files.
**Rejected:** a folder of decision records (too much ceremony for a solo, simple project); GitHub Issues for next steps (outside the repo and `git diff`; may be added later for public feedback); keeping history in CLAUDE.md (would push it past the recommended 200 lines).
**Consequences:** the devlog is public, so it never holds tokens, personal details or client information. CLAUDE.md states current rules and cites decision numbers; the reasoning lives here.

### D-013 · CLAUDE.md is committed; no CLAUDE.local.md · 2026-12-06 · Accepted
**Context:** the author wants to use CLAUDE.md while developing and to show the work.
**Decision:** the new repo has a committed root `CLAUDE.md` holding current, project-level rules only, under 200 lines (Claude Code memory docs). There is no `CLAUDE.local.md`; personal preferences stay in the author's user-level instructions.
**Consequences:** the release process becomes public (supersedes D-008). Claude Code reads CLAUDE.md instead of the root AGENTS.md in this repo; AGENTS.md still serves other agents.

### D-012 · This planning work is separate from the product repo · 2026-12-06 · Superseded by D-016
**Decision:** the planning folder holds plans and drafts; the skill set is built in a new repo created from them. The planning folder is not published as-is.

### D-011 · Install docs: README essentials, INSTALL.md, ADAPTING.md · 2026-12-06 · Accepted
**Context:** the draft install guide was ~110 lines and overlapped with ADAPTING.md.
**Decision:** README.md carries the essentials (requirements, one install command, links) and is the only file holding the real release tag; other docs write `<tag>`. INSTALL.md is the full setup guide. Adding your own skills and updating move to ADAPTING.md.
**Rejected:** everything in the README (pushes the skill list and credits far down); a separate guide that repeats the real tag (two places to update per release, and they drift).

### D-010 · No evals or CI in the first version · 2026-12-06 · Accepted
**Decision:** no `evals/` and no `.github/workflows/`. The clone-and-copy rules become a manual pre-release checklist, and the GitHub release is made by hand with `gh release create`.
**Consequences:** checks depend on discipline. Revisit if releases become frequent or a co-maintainer joins.

### D-009 · Every skill folder has a README.md · 2026-12-06 · Accepted
**Decision:** SKILL.md is for agents; README.md is for people (what the skill does, what it needs, credits). The spec's optional `scripts/`, `references/` and `assets/` folders appear only when a skill uses them. Users get a `README.template.md` alongside `SKILL.template.md`.
**Consequences:** one more file per skill to keep consistent; it is copied to users and replaced on update like the rest of a `<set>-*` folder.

### D-008 · No public maintainer guide · ≤ 2026-12-06 · Superseded by D-013
**Decision:** the release process lives in a private maintainer file; the versioning promise to users lives in ADAPTING.md.

### D-007 · The Socrata app token is optional · ≤ 2026-12-06 · Accepted
**Context:** the server sends `X-App-Token` only when `SOCRATA_APP_TOKEN` is set and non-empty (verified in `src/utils/api.ts`, v0.9.2).
**Decision:** the shipped `.mcp.json` has no token entry and works anonymously. Users who want a higher rate limit add their own, following INSTALL.md.

### D-006 · Agent-neutral support policy · ≤ 2026-12-06 · Accepted
**Decision:** one install sequence for any agent; portable frontmatter only; no per-agent folder tables, setup docs or commands. One allowed hint: "Claude Code reads `.claude/skills/`; many other agents read `.agents/skills/`."
**Consequences:** each agent's own docs cover agent-specific setup.

### D-005 · Install by copying, not a plugin · ≤ 2026-12-06 · Accepted
**Context:** users must be able to adapt the skills and add their own next to them.
**Decision:** users copy `skills/*` at a release tag into their project (git or `npx skills add … --copy`), add the servers to their MCP settings, and commit. Updates are opt-in: re-copy at a new tag and review `git diff`.
**Rejected:** a Claude Code plugin. Updates install into a cache folder, so users' skills and profile can't sit alongside ours or link to the hub; changing one of our skills would mean a renamed copy; plugins work only in Claude Code.
**Consequences:** no token prompt and no managed updates.

### D-004 · Server configs ship as a project-level `.mcp.json` · ≤ 2026-12-06 · Accepted
**Decision:** `.mcp.json` is the official record of server versions and settings for every agent: exact versions pinned, no token, no paths specific to this repo.

### D-003 · One user template: the profile · ≤ 2026-12-06 · Superseded by D-021
**Decision:** `profile.example.md` in the hub; users copy it to `profile.md` and list their own skills in its "my skills" section, never by editing the hub.

### D-002 · One file for all MCP details · ≤ 2026-12-06 · Accepted
**Decision:** `skills/<set>-core/references/mcp-tools.md` is the only file that names MCP tools, and covers which server to use for what.

### D-001 · The skills install as one set, with a hub · ≤ 2026-12-06 · Accepted
**Decision:** the skills work together. Shared material lives in `skills/<set>-core/`, a normal skill that is the entry point. Every skill opens by pointing to the hub and ends with comes-after / goes-to.

## Log

### 2026-12-14
- STRUCTURE.md didn't describe CHANGELOG.md's part in the release: its `## [X.Y.Z] - YYYY-MM-DD` heading is extracted by `awk` into the annotated tag message, which becomes the GitHub release notes (CLAUDE.md release steps 6–7). Its "Not in this version" paragraph still described the manual release used before `a5f090f`, and note 3 had no check that VERSION, the top CHANGELOG heading and the README tag match.
- `v1.0.0` is a lightweight tag and `v1.0.1` is annotated (`git cat-file -t`), because the tag-message step was added after v1.0.0. Left as is: released tags are never moved.
- Several maintainer-file descriptions still described the pre-v1 state after v1.0.0 shipped: CLAUDE.md's "Repo files right now" (README "pre-v1", INSTALL and ADAPTING "drafts", CHANGELOG "no entries until 1.0.0", VERSION `0.0.0` though it is `1.0.1`), and STRUCTURE.md's status line and its README, INSTALL.md and VERSION tree comments.

### 2026-12-07
- Fixed ADAPTING.md's "What version numbers mean": its list of files custom skills depend on left out `assets/notes.example.md`, which CLAUDE.md and the 1.0.0 CHANGELOG include. Patch-level wording fix, on `main` until the next release.
- Reworded the Log convention to match how entries are written: days newest first, entries within a day in the order they happened. The 2026-12-06 entries run in order, and some refer to the one before ("Reversed that release commit…").

### 2026-12-06
- Reviewed both servers' source at their pinned versions (socrata-mcp-server 0.9.2, ny-data-registry-mcp 0.4.0).
  - Socrata: `DATA_PORTAL_URL` is optional. `get_data` takes a `domain` per call; `search` takes none and is refused when no default portal is set. Open: whether `.mcp.json` sets it.
  - Registry: also harvests ArcGIS, GeoBlackLight and other non-Socrata sources, so some results can't be queried through the Socrata server. It has more tools than first noted (`list_sources_for_place`, `how_to_query`, `check_source`, `registry_info`, `list_topics`, `whats_changed`, `about_betanyc`, `about_data`). `how_to_query` not yet read.
- Compared the draft structure with a published skill repo (holtzy/dataviz-skills) as an exemplar for layout. Adopted its README-per-skill pattern (D-009); kept our tag-pinned, agent-neutral install.
- Simplified the first version: dropped evals and CI (D-010); split the install docs (D-011).
- Separated planning from the product repo (D-012); chose a committed CLAUDE.md with no local file (D-013); started this devlog (D-014).
- Read the registry's handoff code. It always passes the Socrata domain and 4x4 explicitly, and refers to the Socrata server as "the `socrata` MCP". Settled `DATA_PORTAL_URL`: unset, server named `socrata` (D-015).
- ArcGIS answered: the registry says "No MCP queries ArcGIS services yet" and returns the layer's FeatureServer URL instead. `mcp-tools.md` needs a rule for those results.
- Removed the local copy of the example project; it remains public at github.com/holtzy/dataviz-skills. Turned the planning folder into the repo (D-016): renamed the drafts to `STRUCTURE.md` and `INSTALL.md`, added `.gitignore`, rewrote CLAUDE.md for the repo.
- Pre-publication check: tested `.gitignore` against simulated future files (added `.env.*`); scanned every file for personal or sensitive content (none found). Chose the licence (D-017) and added `LICENSE`.
- Named the project cityskills, also used as the skill prefix (D-018).
- Created the public GitHub repo and pushed the first commit. Drafted the road to v1 in "Now".
- Reviewed the file tree against the copy-install model and the exemplar's README and AGENTS.md. Added `images/` (D-019); moved the templates and profile example into the hub's `assets/` (D-020); redefined the profile and moved it to the project root (D-021); narrowed npx to installing (D-022); kept AGENTS.md as an index (D-023).
- Compared the maintainer's repo with a user's installed project. The hub README is the only doc for people that reaches users, so it carries the update reminder and links to ADAPTING.md on `main`. Corrected the `.mcp.json` note: skills don't load in this repo, so testing needs a separate test project.
- Checked `npx skills` 1.10.1 (source at commit `71e158f`, plus test installs of dummy skills with telemetry off). `@vX.Y.Z` pins a tag (`isVersionPin` in `src/sources/parser.ts`); without `-a`, `--copy` writes duplicate copies to `.claude/skills/` and `.agents/skills/`; re-running `add` replaces each skill folder entirely and leaves other folders alone (`cleanAndCreateDirectory` in `src/agents/installer.ts`); project installs write `skills-lock.json`. The command now names the agent (D-024).
- Wrote the pre-v1 README (no setup steps until v1 is tagged) and revised INSTALL.md to match D-019 to D-024: profile at the project root, npx with `-a` and the `@ <tag>` check, git clone outside the project, adapting and updating moved to ADAPTING.md.
- Drafted ADAPTING.md and switched the docs to a singular author voice. Wrote AGENTS.md (D-023) with the hub's row, a pointer to `.mcp.json`, and a one-line pointer to CLAUDE.md for agents maintaining the repo (a pointer, not a second rule file, so within D-023).
- Added CHANGELOG.md (no entries until 1.0.0). Wrote `.mcp.json` after launching both servers with the pinned commands and listing their tools (registry 0.4.0: all 13 tools; socrata 0.9.2: `get_data`, `search`, `fetch`). The registry entry is named `ny-data-registry-mcp`, matching BetaNYC's README; renaming it after v1 would break users' setups. Found that the registry needs Node 22.16+ and downloads a nightly-refreshed index to `~/.cache`, so the pinned version doesn't pin the data; updated the docs and server quirks.
- Listed the remaining author decisions in dependency order: scope, audience, the skills, how they connect, profile fields, server rules, Claude.ai, pre-release, hero image. Decided scope: NYC only, defined by subject rather than portal (D-025).
- Decided the audience: people doing data work for civic change, with varied technical skill; the skills are nonpartisan (D-026). Rewrote the README's audience lines in neutral terms.
- Defined the first three skills: wonderings, missingness and framing (D-027). Checked trabianshorters.com: the term appears as "Asset-Framing®", so the third skill is named `framing` and its guidance is written from the general asset-based idea, with Shorters and *Data Feminism* credited as influences.
- Decided how the skills connect (D-028): a main path that any skill can join, and a shared `cityskills-notes.md` working file, created automatically, whose "Search terms" section is the only thing sent to the servers. Updated STRUCTURE.md, CLAUDE.md, `.gitignore`, INSTALL.md and ADAPTING.md to match.
- Rewrote the README to lead with the project's goals, audience and three skills; corrected the privacy wording in the README and INSTALL.md (the agent reads the profile and notes; only search terms go to the portals); added *Data Feminism*, *Democracy's Data* and *DataStory* as influences.
- Decided the profile's six fields (D-029), with "How much detail" in place of a technical-level label.
- Decided the six server rules the hub enforces (D-030): places outside NYC, combining with an organization's own data, data naming individuals, ArcGIS results, freshness checks and citing sources.
- Checked Claude's docs on desktop apps. The chat side uploads skills one at a time (200-character descriptions) and skills "can't explicitly reference other skills"; a desktop coding mode loads project skills like any coding agent. Chat apps are out of scope (D-031); whether a desktop coding mode loads `.mcp.json` goes on the install test.
- Decided no pre-release (D-032): the first tag is v1.0.0, tested beforehand by installing from the commit SHA with npx. Added the hub's VERSION file (`0.0.0`).
- Decided the hero image (D-033) and the tagline "Find NYC data, know its limits, tell your story.", chosen over "see what's missing", which could read as blaming the agencies that publish the data.
- Reworded the public docs so the servers and data publishers are described factually, never as at fault ("quirks" became "behaviour to document"; "what's missing" became "what isn't there"), and added that as a rule in CLAUDE.md. Brought CLAUDE.md's file list and this "Now" section up to date.
- Checked both servers' full tool schemas from their own `tools/list` replies at the pinned versions, and the registry's return shapes from source (v0.4.0, `e56e2a3`). Confirmed: only `search_datasets` with `detail: "full"` returns `query_with` (domain and 4x4); the Socrata server rewrites its tool descriptions to require `domain`. New: `portal` is an alias for `domain`; queries return at most 10,000 rows per call with `next_offset`; the registry's own instructions ask agents to cite `data_source`, use `about_data` for provenance and never call data official when BetaNYC modified or produced it; `list_sources_for_place` separates "no portal exists" from "not in the registry" (unchecked, not absent); `find_joinable` covers NYC keys (BBL, BIN, community and council district, tract, ZIP); `whats_changed` lists corrections. The registry also hands off to six other BetaNYC servers, deferred to after v1 (D-034).
- Wrote the hub's SKILL.md: scope and stance, the start-of-task steps (profile, notes file), the main path, eight server rules (D-015, D-028, D-030, D-034 and the registry's provenance rules), respectful wording, adding a skill. It names no tools (D-002) and names the other skills without linking to them, so it stays valid if a user removes one.
- Wrote `references/mcp-tools.md` from the schema check: which server for what, every tool on both servers, common sequences, and what counts as a search term (free text sent to a server must come from "Search terms"; public identifiers such as domains, dataset IDs, topics, NYC place names and dates need not).
- Wrote `references/handoff.md`: the notes file's five sections and who writes each, numbered questions (Q1, Q2…) that tie the sections together, the Search terms rules, Data map lines that carry their own citation, and where users' skills add sections. The Data map's status values are left to the missingness skill's design.
- Wrote the hub's four assets: `profile.example.md` (the six D-029 headings), `notes.example.md` (the five D-028 headings), `SKILL.template.md` and `README.template.md`. Guidance sits in comments, so an unfilled section can't be mistaken for real content.
- Wrote the hub's README.md (for people: the two project-root files, ownership, the update reminder, the ADAPTING.md link) and copied LICENSE into the hub. The hub is complete.
- Wrote `cityskills-wonderings` (SKILL.md and README.md): an inquiry conversation in five moves (story, wonder, why, shape and translate, choose and hand on) that ends with exploratory data questions and approved search terms in the data's own vocabulary. Extended `handoff.md`'s question format (Why, Data question, Measure, Compare with, Likely publishers). Checked the claim that dataset search is keyword-based against the servers' source: the registry adds stems, a 32-entry synonym list and 24 topics, so the README says search "works from the words you type" and credits that help. Added a "Why" section to the README and wonderings' row to AGENTS.md.
- Wrote `cityskills-missingness` (SKILL.md and README.md): six statuses (Available, Available elsewhere, Has gaps, Not found, and two leads: Not published, Not collected) with how sure each can be; six kinds of gap; metadata checks plus aggregate summary queries; respectful wording about absence; a single neutral mention of asking the agency or a public records request. Its README credits *Data Feminism*. `handoff.md` now lists the statuses, completing the notes file's contract.
- Added a fourth skill, `cityskills-data-biography` (D-035). A web search found no trademark on "data biography"; We All Count's site refused automated fetches, so the author checked its course page directly (no mark). Wrote its SKILL.md and README.md, added the "Data biographies" section to the notes file, and updated the main path everywhere.
- Wrote `cityskills-framing` (SKILL.md and README.md): reviews a draft or writes from the findings, in any form of data story; seven principles led by accuracy first (facts, numbers and harms never changed or softened). Its guidance is drawn from widely shared strengths-based practice, person-first language, naming systems rather than blaming individuals, and *Data Feminism*; SKILL.md avoids Asset-Framing's wording, which stays only in the README's credit and trademark notice. All four skills are written.
- Rewrote the README in the author's voice (human stakes first, an inviting audience line, specific credits and thanks, a closing invitation), still neutral; linked the skill names. Added one example request per skill to INSTALL.md, removed ADAPTING.md's resolved TODOs, and refreshed the status lines in STRUCTURE.md and CLAUDE.md. Checking the Socrata token steps against Socrata's docs is still open (the fetch was blocked).
- Verified INSTALL.md's Socrata token section against https://dev.socrata.com/docs/app-tokens.html: the rate-limit description holds (shared IP pool without a token; "we do not throttle API requests that are using an application token, unless … abusive or malicious"), and `X-App-Token` is the preferred method. "Free" and "developer settings" weren't on the page, so step 1 now says to register in your Socrata profile and links Socrata's own "Generating an App Token" article (which refused automated fetches).
- Ran the pre-release checks without bumping the version. Automated checks on the committed files (STRUCTURE.md note 3, frontmatter rules, D-002, privacy) all pass; the one flag, the template's `../cityskills-core/` links, is by design. Copy-install test: the committed `skills/` plus a user skill made from the templates, in an empty project; every link resolves. npx test (D-032): `npx skills add davidwhitenyc/cityskills@eae2d37 --copy -a claude-code` installed all five skills, one copy each, every file, nothing from outside `skills/`, plus `skills-lock.json`. Deferred by the author: the desktop coding-mode check (D-031) and trying live requests. Hero image size confirmed from GitHub's docs: 1280 × 640 px, under 1 MB (D-033 aims under ~500 KB).
- Added the hero image as `images/cityskills-hero-image.png` (1280 × 640, 23 KB, solid black background) in place of D-033's planned `hero.png`. It shows the wordmark only, so its alt text is "cityskills" and the README's bold line carries the tagline; this avoids a screen reader reading the tagline twice. The Illustrator source (`images/*.ai`) is gitignored. Removed `images/.gitkeep`.
- Final check before v1: pre-release checks, root-doc links and anchors, outdated wording, neutrality and respectful wording, sizes. All pass. Fixed two items: CLAUDE.md's outdated "most planned files don't exist yet", and the hub's rule 4 example "voter … lists", now "contact, member or donor lists" so the hub reads as neutral.
- Release commit for v1.0.0: VERSION 1.0.0, the CHANGELOG 1.0.0 entry, the README's "Get started" with the real tag (replacing "Not released yet"), and the draft notes removed from INSTALL.md and ADAPTING.md. For this first release only, the README's real tag goes in before tagging (CLAUDE.md's step 7 puts it after), so the tagged README shows the install command.
- **Released v1.0.0.** Tag `v1.0.0` on `e113922`; GitHub release https://github.com/davidwhitenyc/cityskills/releases/tag/v1.0.0, with the CHANGELOG entry as its notes (a wrapped paste first created it without a title or notes; fixed with `gh release edit`). Verified as a user would: `npx skills add davidwhitenyc/cityskills@v1.0.0 --copy -a claude-code` pinned to the tag and installed all five skills, VERSION 1.0.0.
- Release commit for v1.0.1 (patch): American spelling throughout the skills and docs (license, behavior, neighborhood, labeled), 29 wording changes in 14 files. This log's earlier entries keep their original spelling. VERSION 1.0.1, CHANGELOG entry, README tag updated.
- Reversed that release commit before any tag was made: the author meant the spelling fixes to be committed as a patch-level change, not released. VERSION back to 1.0.0, the README back to `@v1.0.0`, the unreleased 1.0.1 CHANGELOG entry removed. The spelling fixes stay on `main` and go out with the next release.
- The author then chose to release the spelling fixes as v1.0.1 after all, so new installs get them. Release commit (VERSION, CHANGELOG, README tag) plus a local annotated tag `v1.0.1` whose message is the CHANGELOG entry, so publishing takes two short commands: `git push --follow-tags`, then `gh release create v1.0.1 --verify-tag --notes-from-tag -t v1.0.1`.
- **Released v1.0.1.** GitHub release https://github.com/davidwhitenyc/cityskills/releases/tag/v1.0.1, created from the annotated tag with `--notes-from-tag`; the title and the CHANGELOG entry, including its `### Fixed` heading, came through correctly on the first try.
- Rewrote CLAUDE.md's release steps to match how v1.0.1 went out: one release commit (VERSION, CHANGELOG entry, README tag), then a local annotated tag whose message is the CHANGELOG entry (`--cleanup=verbatim` keeps the `###` headings), then two short commands for the author to publish. The README tag now goes into the release commit for every release, not only v1.0.0, so the tagged README always shows its own install command. A release happens only when the author asks for one.
