# Changelog

What changed in each cityskills release, for people who use the skills. The whole set shares one version number, stored in `skills/cityskills-core/VERSION`.

Before updating, read the entry for every version between yours and the new one, especially:

- **Affects custom skills**: changes to the files your own skills depend on, and whether those skills keep working.
- **Action required**: steps an update can't do for you, such as deleting a renamed skill's old folder or changing a server version in your MCP settings.

What the version numbers promise is in [ADAPTING.md](ADAPTING.md#what-version-numbers-mean). Why things changed is in [DEVLOG.md](DEVLOG.md).

## [1.0.1] - 2026-12-06

### Fixed
- American spelling throughout the skills and docs ("license", "behavior", "neighborhood", "labeled"). Wording only; nothing changes how the skills behave.

## [1.0.0] - 2026-12-06

### Added
- `cityskills-core`: the hub. Shared rules for both servers (what may be sent, citing sources, data that names individuals, places outside NYC), the project's notes file and profile, and the workflow map. Starting point for any request about NYC open data.
- `cityskills-wonderings`: an inquiry conversation that turns a concern, hunch or goal into exploratory data questions and approved search terms. Handles "help us figure out what to look into".
- `cityskills-missingness`: searches for data on each question, checks it live, and maps what is available, has gaps or isn't there, with how sure each finding is. Handles "what data is there on…, and where are the gaps?"
- `cityskills-data-biography`: describes where each chosen dataset came from and what it can support. Handles "where does this dataset come from?" and "can we rely on it?"
- `cityskills-framing`: reviews a draft or writes from findings without deficit framing, keeping every fact accurate. Handles "review this for deficit framing".
- `.mcp.json` with ny-data-registry-mcp 0.4.0 and socrata-mcp-server 0.9.2.

### Affects custom skills
- First release. The files your own skills can rely on are `cityskills-core/SKILL.md`, `references/mcp-tools.md`, `references/handoff.md`, `assets/profile.example.md` and `assets/notes.example.md`. From now on, changes that could break custom skills are major releases and are listed here.
