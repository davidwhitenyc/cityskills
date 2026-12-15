# CLAUDE.md: cityskills

A set of agent skills (Agent Skills / `SKILL.md` format) built on two MCP servers, published as a starter kit. Users **keep the two servers** and **write or adapt their own skills** on top of them. One maintainer. First release: v1.0.0.

## Start of every session

1. Read the **"Now"** section of `DEVLOG.md`: current focus, next steps, blockers, things still to verify.
2. For structural questions, `STRUCTURE.md` is the reference (file tree, design notes, pre-release checklist in note 3).
3. When I make a decision or finish a step, draft the `DEVLOG.md` entry (next D-number: context, decision, rejected, consequences; or a dated Log line) for me to approve. Update "Now" in place.
   - **Decision or Log line?** A D-number only when the choice would be costly to undo or someone would reasonably ask "why not X?". Smaller choices are Log lines.
   - **Changing a decision:** never edit an accepted decision's text. A change of direction gets a new decision that supersedes the old one. A small change made while implementing it (a file name, a wording) gets a Log line, plus "Amended by Log YYYY-MM-DD" on the old decision's status line. Update CLAUDE.md's summary in the same change.
   - **Log lines record what was learned or verified** (findings, sources checked, test results, with versions and file paths), not what was done; commits already say that.
   - **Order:** days newest first; entries within a day in the order they happened.
   - If Decisions passes about 50 entries, raise splitting them into one file each; don't do it unasked.

## Repo files right now

- `CLAUDE.md` (this file): current rules only. Keep it under 200 lines; reasoning goes in the devlog.
- `DEVLOG.md`: Now / Decisions (D-001…) / Log.
- `STRUCTURE.md`: the tree and design notes. Update it when a decision changes the structure.
- `README.md`: landing page with the setup steps; the only file that holds the real release tag.
- `INSTALL.md`, `ADAPTING.md`: user guides; each header comment says `<tag>` stays as written.
- `AGENTS.md`: fallback index (D-023). `CHANGELOG.md`: one entry per release, newest first.
- `.mcp.json`: both servers, pinned and verified.
- `skills/cityskills-core/`: the hub, complete (SKILL.md, README.md, LICENSE, VERSION (the released version), four assets, `references/mcp-tools.md` and `handoff.md`).
- `skills/cityskills-wonderings/`, `cityskills-missingness/`, `cityskills-data-biography/`, `cityskills-framing/`: SKILL.md and README.md each.
- `images/`: `cityskills-hero-image.png`, the README banner (D-033); its `.ai` source stays local (gitignored).
- `.gitignore`, `LICENSE` (MIT).

## How to work with me

1. **Don't decide what the skills do.** I decide their nature, names and scope. Keep structural advice structural and use placeholders (`<skill-a>`, `<skill-b>`) until I've defined something.
2. **Don't add infrastructure I didn't ask for.** When offering a mechanism, say what it costs relative to the goal (users adapting the skills; me not maintaining agent-specific options).
3. **Explain before producing files.** Recommend an option, but leave the choice to me.
4. **Verify before writing syntax.** Check official docs (Claude Code, MCP, npx skills, Agent Skills spec) or the server source before writing commands or config, and cite the page.
5. **Keep the tree comments in `STRUCTURE.md` detailed.** Shortening them reduces their usefulness.
6. **Keep it simple for now.** No evals and no CI in the first version (D-010).

## The servers

| Server | Role | Notes |
|---|---|---|
| [BetaNYC ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) | Discovery across 224 NY data portals, from a harvested metadata index | v0.4.0 · `npx -y @betanyc/ny-data-registry-mcp@0.4.0` · Node 22.16+ · named `ny-data-registry-mcp` in `.mcp.json` · no key · registry data CC BY-SA 4.0 · tools include `find_sources`, `list_sources_for_place`, `how_to_query`, `check_source`, `registry_info`, `search_datasets`, `list_topics`, `get_dataset_columns`, `find_joinable`, `whats_new`, `whats_changed`, `about_betanyc`, `about_data` |
| [npstorey socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) | Live metadata, metrics and SoQL queries on Socrata portals | v0.9.2 · MIT · `npx socrata-mcp-server --stdio` · Node 22+ · tools `get_data` (`type`: catalog / metadata / query / metrics), `search`, `fetch` · named `socrata` in `.mcp.json`, no `env` block (D-015) · optional `SOCRATA_APP_TOKEN` |

## Decisions in force (reasoning in DEVLOG.md)

- **D-001** The skills install as one set. Shared material lives in the hub, `skills/cityskills-core/`: a normal skill and the entry point (no `disable-model-invocation`).
- **D-002** `skills/cityskills-core/references/mcp-tools.md` is the only file that names MCP tools, and covers which server to use for what. Don't split it.
- **D-004** Server configs ship as a project-level `.mcp.json`: the official record of versions and settings for every agent.
- **D-005** No plugin. Users copy `skills/*` at a release tag into their project and commit; updates are opt-in re-copies reviewed with `git diff`.
- **D-006** Agent-neutral: one install sequence for any agent; portable frontmatter only (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`); no per-agent folder tables, setup docs or commands. The one allowed hint: "Claude Code reads `.claude/skills/`; many other agents read `.agents/skills/`."
- **D-007** The Socrata token is optional; `.mcp.json` has no token entry. Users who want one follow INSTALL.md.
- **D-009** Every skill folder has `SKILL.md` (for agents) and `README.md` (for people). `scripts/`, `references/`, `assets/` only when used.
- **D-010** No evals or CI yet. Rules are checked by hand before release.
- **D-011** README.md has the essentials and is the only file with the real release tag; INSTALL.md is the full setup guide; ADAPTING.md covers adding your own skills and updating.
- **D-013** This file is committed and public; no CLAUDE.local.md.
- **D-014** DEVLOG.md records focus, decisions and a dated log.
- **D-015** No default Socrata portal; every Socrata call passes `domain`. The server is named `socrata`.
- **D-016** This repo grew out of the planning folder; STRUCTURE.md is committed.
- **D-017** MIT license, copyright David White. `license: MIT` in every SKILL.md; the hub carries a copy of LICENSE. Quoted BetaNYC registry content stays CC BY-SA 4.0 with its own `LICENSE.txt` in that folder.
- **D-018** The set is named cityskills: the repo name and the prefix on every skill folder (`cityskills-core`, `cityskills-<name>`). Fixed after v1.
- **D-019** README images live in a root `images/` folder, referenced with relative links. In v1, only the root README has images.
- **D-020** The templates for users' skills (`SKILL.template.md`, `README.template.md`) live in the hub's `assets/`, so they travel with every install. No root `templates/` folder.
- **D-021** The profile holds the user's organization or project goals, nothing else. Users copy `assets/profile.example.md` in the hub to `cityskills-profile.md` at their project root. Users' skills aren't registered anywhere; each declares its place in its comes-after / goes-to section. The profile's contents never go into a server query.
- **D-023** AGENTS.md is a fallback index for tools that don't load `SKILL.md` and work from this repo: read `cityskills-core` first, then one row per skill.
- **D-024** npx is documented only as `npx skills add <owner>/cityskills@<tag> --copy -a <agent>` (install and re-install; `-g` for personal), linking to the CLI's agent list; users check the summary shows `@ <tag>`; `skills-lock.json` is mentioned. The git route stays. Tags keep the `vX.Y.Z` form. ADAPTING.md's update section opens with a warning (commit first; updating replaces every `cityskills-*` folder); no git tutorials.
- **D-025** Scope: New York City's five boroughs, defined by subject not portal (NYC Open Data, data.ny.gov and other sources covering the city). Place-specific guidance and release testing are NYC only.
- **D-026** Audience: people doing data work for civic change (data staff, analysts, organizers, advocates and trainers at community groups, advocacy organizations, nonprofits, unions and their vendors), with varied technical skill. The skills are nonpartisan: public data only, no side taken. Public-facing wording stays neutral.
- **D-027** v1 skills besides the hub: `cityskills-wonderings` (frame project questions to locate data), `cityskills-missingness` (what data is available, has gaps, or is absent), `cityskills-framing` (avoid deficit framing in reporting; general asset-based guidance, not a proprietary framework; its README credits Trabian Shorters' Asset-Framing®, not affiliated, and *Data Feminism*). No querying skill: the agent queries, guided by the hub.
- **D-028** Main path (as amended by D-035) wonderings → missingness → data-biography → framing; any skill can be used alone. Every skill reads and updates `cityskills-notes.md` at the project root (one per project, created automatically; sections Questions, Search terms, Data map, Data biographies, Framing notes, Log; format in `handoff.md`, starter in `assets/notes.example.md`). Only "Search terms" is sent to the servers.
- **D-029** Profile sections (each optional, plain prose): Organization, Goals and issues, Focus area (the notes file wins on place), Audiences, How much detail, Things to avoid. The hub adjusts detail and respects "Things to avoid".
- **D-030** Hub rules for every skill: (a) outside NYC, say so and offer only general registry help; (b) never combine with an organization's own data without explicit confirmation each time; (c) aggregate by default, names only on request, never in "Search terms"; (d) ArcGIS results reported with their FeatureServer link, "available but not queryable here"; (e) confirm freshness or existence live through Socrata before relying on the registry's snapshot; (f) cite portal, dataset ID and as-of date.
- **D-031** Supported: agents that load skills from a project folder and run local MCP servers (terminal or desktop). Chat apps, web or desktop, are out of scope.
- **D-032** No pre-release: the first tag is v1.0.0. Before tagging, test with `npx skills add davidwhitenyc/cityskills@<full-commit-sha> --copy -a <agent>`. VERSION is `0.0.0` until the release commit.
- **D-033** Hero image: one opaque PNG, `images/cityskills-hero-image.png` (1280 × 640, under ~500 KB, no transparency), showing the wordmark only; alt text "cityskills". Its Illustrator source is gitignored. Tagline (README bold line): "Find NYC data, know its limits, tell your story."
- **D-034** v1 ships with the two servers only. When `how_to_query` names another BetaNYC server (NYC311, Council, NYS Senate, Comptroller, City Record, MTA), the hub says it's a separate install; missingness labels it "available through another tool, not queryable here". Adding them is post-v1 (DEVLOG "After v1").
- **D-035** A fourth skill, `cityskills-data-biography`: main path wonderings → missingness → data-biography → framing; notes file adds `## Data biographies` between Data map and Framing notes (six sections). Nine biography questions written independently; unknowns are "Open question". README credits Heather Krause and We All Count (not affiliated or endorsed) and *Data Feminism*.
- **D-036** Devlog rules (refines D-014): D-numbers only for choices costly to undo or likely to prompt "why not X?"; small implementation changes are Log lines plus "Amended by Log" on the decision; Log lines record findings. Details in "Start of every session".
## Design rules

**Ownership.** Users own their own skill folders (anything without the `cityskills-` prefix) and `cityskills-profile.md` and `cityskills-notes.md` at their project root. I own every `cityskills-*` folder and the server entries in `.mcp.json`. Updates replace only my files. Users' skills declare their place in their own comes-after / goes-to sections, never by editing the hub.

**Clone-and-copy requirements** (checked by hand before each release; full checklist in `STRUCTURE.md` note 3):

- `skills/` holds only skill folders, and nothing for development only.
- No link leaves `skills/`, apart from `../` links between skills.
- No build step. No symlinks.
- Releases are tags; never install from `main`.
- LICENSE and VERSION live in the hub.
- `.mcp.json` works unchanged in another project.
- `cityskills-profile.md` and `cityskills-notes.md` are gitignored.
- The user templates are named `SKILL.template.md` and `README.template.md`, in the hub's `assets/`.
- Every skill uses the `cityskills-` prefix.

**Contract files** (users' skills depend on them): `skills/cityskills-core/SKILL.md`, `references/handoff.md`, `references/mcp-tools.md`, `assets/profile.example.md`, `assets/notes.example.md`.

**How the skills connect:** every skill opens with "read the `cityskills-core` skill first" and ends with a comes-after / goes-to section.

## Release process

**Versioning.** One version for the set, in `skills/cityskills-core/VERSION`, matching the top CHANGELOG entry. Never move or reuse a tag.

| Bump | When |
|---|---|
| **Major** | A skill was renamed or removed; a contract file changed in a way that can break users' skills; or a server change requires users to change their setup |
| **Minor** | A new skill, new guidance, newly documented tools, or a server version bump that needs no other change |
| **Patch** | Wording fixes and corrections that don't change behavior |

**CHANGELOG entry format.** Leave out empty sections, but always include "Affects custom skills" and "Action required" when they apply.

```markdown
## [X.Y.Z] - YYYY-MM-DD
### Added
- `cityskills-<skill>`: what it covers and what requests it handles (so users can spot overlap with their own skills)
### Changed
### Fixed
### Affects custom skills
- contract-file changes and whether existing custom skills keep working
### Action required
- e.g. delete `<skills-folder>/cityskills-<old-name>/` (re-copying never removes folders)
- e.g. in your MCP settings, change `socrata-mcp-server@0.9.2` to `@0.9.3`
```

**Steps.**

1. Branch and make the change. **Keep the diff small:** no reformatting, rewrapping or reordering of text you aren't changing. Users read every release as a `git diff`.
2. Run the pre-release checklist (`STRUCTURE.md` note 3), including the manual install test: copy `skills/*` into an empty project and confirm the links resolve.
3. Try a few requests on the changed skills to confirm they still trigger and work.
4. Merge to `main`.
5. Release commit: bump `VERSION`, add the CHANGELOG entry, and update the tag in README.md (the only file with the real tag; other docs say `<tag>`), all in one commit, so the tagged README shows the right install command. Only when I explicitly ask for a release.
6. Create an annotated tag locally whose message is that version's CHANGELOG entry: `awk '/^## \[X\.Y\.Z\]/{f=1;next} /^## \[/{f=0} f' CHANGELOG.md > /tmp/tagmsg.txt && git tag -a vX.Y.Z --cleanup=verbatim -F /tmp/tagmsg.txt` (`--cleanup=verbatim` keeps the `###` headings).
7. I publish with two short commands: `git push --follow-tags`, then `gh release create vX.Y.Z --verify-tag --notes-from-tag -t vX.Y.Z`. Keep commands handed to me short enough not to wrap when pasted.

**Bumping an MCP server version.**

1. Read the server's changes since the pinned version.
2. Bump the version in `.mcp.json`.
3. Check every tool in `mcp-tools.md` against the new version.
4. Try requests that use each changed tool, across more than one skill.
5. Major release if tools were renamed or removed or users must change their setup; otherwise minor.
6. Always add an "Action required" line telling users to update their MCP settings.

## Server behavior to document (for `mcp-tools.md`)

- `get_data` with `type: "metrics"` fetches its row count anonymously, without the token.
- The token is sent exactly as given, so it must have no surrounding spaces.
- The registry's index is a harvested snapshot. Confirm freshness live through Socrata.
- The registry downloads its index (~19 MB, ~110 MB unzipped) to `~/.cache/betanyc/ny-data-registry/` on first start and refreshes it from BetaNYC's nightly build when it's over 5 days old. Pinning the package version doesn't pin the index, so search results can differ between users on the same cityskills version.
- No default portal (D-015): pass `domain` on every `get_data` call, or a `dataset:<host>:<id>` ID to `fetch`. `search` is refused; use `get_data` with `type: "catalog"` and a `domain`, or the registry's `search_datasets`. Explain in `mcp-tools.md` why my config differs from the server README's NYC example.
- `get_data` also accepts `portal` as an alias for `domain`; `mcp-tools.md` names only `domain`. Queries return at most 10,000 rows per call, with `next_offset`.
- The registry's own instructions: cite each answer's `data_source`, use `about_data` for provenance, and never call data official when BetaNYC modified or produced it. The hub follows these exactly.
- Registry → Socrata handoff: `search_datasets` with `detail: "full"` and `how_to_query` give the domain and 4x4 for "the `socrata` MCP"; results carry `query_with`.
- The registry notes that no MCP server queries ArcGIS services yet, and returns the FeatureServer URL instead. The rule is D-030 (d); `mcp-tools.md` documents the detail.

## Data and privacy

- Public open data only. Ask before combining it with any non-public source.
- Search queries sent to the servers leave the user's machine. The skills tell the agent to keep private details out of search terms.
- The maintainers of both servers, BetaNYC and other data publishers may read this repo. Describe their tools and data factually and respectfully, as behavior to know, never as faults or gaps in their work. Absence in public data is a property of the data, not a failing of whoever publishes it.
- This repo is public: no tokens, personal paths, personal details or client information in any file, including this one and DEVLOG.md. The one exception is the author credit at the top of README.md (name, work email, website).

## Reference

- Agent Skills spec: https://agentskills.io/specification
- Claude Code: https://code.claude.com/docs/en/skills, https://code.claude.com/docs/en/mcp, https://code.claude.com/docs/en/memory
- npx skills CLI: https://github.com/vercel-labs/skills (`docs/creating-skills.md` for discovery rules)
- Layout exemplar: https://github.com/holtzy/dataviz-skills (MIT)
