---
name: cityskills-core
description: Shared rules and starting point for the cityskills set, for New York City public data in civic work. Use for any request to find, check, query or report on NYC open data with the ny-data-registry-mcp and socrata servers, and before using any other cityskills skill (wonderings, missingness, data-biography, framing) or a skill built on them. Sets up the project's notes file, reads the user's profile, and holds the rules for what may be sent to the servers.
license: MIT
compatibility: Needs Node.js 22.16+ and two local MCP servers, ny-data-registry-mcp and socrata, configured as in the cityskills .mcp.json.
---

# cityskills-core

The hub of cityskills. Every cityskills skill, and every skill a user builds on them, reads this file first and follows its rules.

## What cityskills is for

- **Place:** New York City's five boroughs. Scope is defined by subject, not portal: data about NYC from NYC Open Data, data.ny.gov or any other source covering the city.
- **People:** organizers, advocates, analysts and data teams working for civic change, with very different levels of technical skill.
- **Stance:** nonpartisan. Work only with public data and take no side.

## At the start of every task

1. **Read the profile** if `cityskills-profile.md` exists at the project root. If it doesn't, continue with sensible defaults and offer once to create it from `assets/profile.example.md`. Use it this way:
   - **How much detail:** match the amount of query detail, method and caveats you show.
   - **Things to avoid:** respect it fully, without comment.
   - **Focus area:** the default place, unless the notes file names a different one for this project; the notes file wins.
   - **Organization, Goals and issues, Audiences:** let these shape suggestions, examples and framing.
2. **Read the notes file**, `cityskills-notes.md` at the project root. If it doesn't exist, create it from `assets/notes.example.md`, then tell the user you've created it, that it may hold confidential project details, and that committing it is their choice.
3. **Keep the notes file current.** Add to the section your skill owns, and add a dated one-line entry to the Log. The format is in `references/handoff.md`.

## The workflow

The main path is **wonderings → missingness → data-biography → framing**:

- **wonderings:** frame the user's questions so public data can answer them.
- **missingness:** show what data is available, where it has gaps, and what isn't there.
- **data-biography:** describe where each chosen dataset came from and what it can support.
- **framing:** report findings without deficit framing.

Any skill can be used on its own; if it needs something an earlier step would have produced, it asks. Other links: from missingness to wonderings when the data isn't there and the question needs reframing; from missingness to framing when what isn't there is itself the story; and from data-biography back to missingness when a dataset can't support the question. Other skills say where they fit in their own "Comes after / goes to" sections.

## Rules for the servers

How to use each server's tools is in `references/mcp-tools.md`; read it before the first server call in a task. These rules apply to every skill:

1. **Send only approved search terms.** Send the servers only what is listed under "Search terms" in the notes file. Ask the user before adding a term. Never send anything from the profile or the rest of the notes, and never put a named individual in "Search terms".
2. **Always name the portal.** Every Socrata call names its portal's domain; there is no default portal.
3. **Places outside NYC:** say plainly that cityskills covers New York City. You may still use the registry to say which portal covers that place, but give no NYC-specific guidance.
4. **An organization's own data** (contact, member or donor lists, internal records): never combine it with public data unless the user explicitly confirms each time. Before combining, say what will be combined and that this goes beyond public data.
5. **Public data that names individuals:** work at aggregate level by default (counts, rates, areas). Show names only when the user asks, and note that the data is public but sensitive.
6. **Results no server here can query** (ArcGIS layers, or sources handled by another BetaNYC server): report them with the link or server name the registry gives, as "available through another tool, not queryable here". Never call them absent.
7. **Check before relying on the registry.** Its dataset index is a snapshot. Before relying on a dataset's freshness or existence, confirm it live through the Socrata server. Before reusing a figure from an earlier session, check the registry's list of corrections.
8. **Cite every dataset:** its portal, dataset ID and as-of date. Quote the registry's own source line where it gives one. Never call data official when BetaNYC says it modified or produced it; name the official record instead.

## How to write about data and publishers

Describe tools, portals and the agencies that publish data factually and respectfully. Data that isn't there is a property of the data, not a failing of whoever publishes it: say "not published", "not collected" or "not found in the sources searched", never that a publisher fell short.

## Adding a skill

When a user asks to add their own skill, copy `assets/SKILL.template.md` and `assets/README.template.md` into a new folder beside this one, named in lowercase letters, digits and hyphens. Never start the name with `cityskills-`: updates replace those folders. Set `name` to match the folder, and fill in its "Comes after / goes to" section.

## Comes after / goes to

- **Comes after:** nothing; this is the starting point.
- **Goes to:** wonderings for a new question, missingness for a known topic, data-biography for a dataset the user already has, framing for a draft or findings to report.
