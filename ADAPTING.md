# Adapting and updating cityskills

<!-- DRAFT, not yet ready for users.
     <tag> stays as written: README.md is the only file with the real release tag (D-011).
     TODO: describe the templates' contents once skills/cityskills-core/assets/ exists.
     TODO: describe the comes-after / goes-to format once references/handoff.md is designed. -->

Once installed, the skills belong to your project. This guide covers adding your own skills, changing mine, and taking updates. For installing, see [INSTALL.md](INSTALL.md).

Wherever this guide says `<tag>`, use the release tag shown in the [README](README.md).

## Who owns what

| Yours | Mine (replaced on every update) |
|---|---|
| Your own skill folders: anything not starting with `cityskills-` | Every `cityskills-*` folder, including `cityskills-core` |
| `cityskills-profile.md` and `cityskills-notes.md` in your project root | The two server entries in your MCP settings |

An update writes only to `cityskills-*` folders. It never touches your own folders, your profile or your working file.

## Adding your own skill

1. **Create a folder** in your skills folder, next to mine. Name it in lowercase letters, digits and hyphens, and **never start it with `cityskills-`**: an update could overwrite it.
2. **Copy the templates** from `cityskills-core/assets/` into it, renaming `SKILL.template.md` to `SKILL.md` and `README.template.md` to `README.md`.
3. **Fill in `SKILL.md`.** Set `name` to exactly the folder name. Write a `description` that says narrowly what your skill handles, so it doesn't compete with mine for the same requests. Keep the parts the template fills in for you:
   - the opening line telling the agent to read `cityskills-core` first;
   - the pointer to `cityskills-core/references/mcp-tools.md`. Refer to that file rather than naming server tools yourself, so a server update I document doesn't break your skill;
   - the comes-after / goes-to section at the end. This is how your skill declares where it fits in the workflow. There's nothing to register anywhere else.

   Your skill can also read the working file, `cityskills-notes.md`, and add a section of its own below the standard ones. `cityskills-core/references/handoff.md` describes the format. Send the servers only what's under "Search terms".
4. **Fill in `README.md`** for the people who'll use or maintain the skill.
5. **Try it** with a few requests, then commit.

You can also ask your agent to do this: the `cityskills-core` skill knows where the templates are.

## Changing the cityskills skills

For each of my skills you want to change, choose one:

- **Edit it in place.** You keep getting my updates, but each update overwrites your edits, and you put them back by hand from `git diff`. Best for small changes.
- **Copy it to your own name** (a folder without the `cityskills-` prefix, with `name` changed to match), then edit the copy. It's yours outright and is never overwritten, but it no longer gets my updates. Best for substantial changes. If you keep my original too, narrow one of the two descriptions so they don't compete.

## Updating to a new version

> **Updating replaces every `cityskills-*` folder.** Commit your work before you start. Any edits you made to my skills will be overwritten; you'll see them in `git diff` afterwards and can put them back.

Updates are never automatic. To hear about new releases, use **Watch → Custom → Releases** on GitHub.

1. **Commit your work.**
2. **Read the entries in [CHANGELOG.md](CHANGELOG.md) for every version since yours**, especially "Affects custom skills" and "Action required".
3. **Install again at the new tag**, the same way you installed: re-run the npx command with the new tag, or clone the new tag and copy `skills/` again ([INSTALL.md, step 1](INSTALL.md#1-copy-the-skills)).
4. **Run `git diff`.** Put back any edits you'd made to my skills that you want to keep.
5. **Do any "Action required" items.** For example:
   - **Delete a renamed or removed skill's old folder.** Neither npx nor `cp` removes folders, so the old one stays behind until you delete it.
   - **Update a server version in your MCP settings.** Edit them by hand rather than copying my `.mcp.json` over yours, so your own entries (such as a Socrata token) stay put.
6. **Try a request for each of your own skills** to check they still work, then commit.

## What version numbers mean

cityskills has one version number for the whole set, in `cityskills-core/VERSION`.

| Change | What it means for you |
|---|---|
| **Major** (2.0.0) | Something may break your own skills or require you to change your setup: a skill renamed or removed, a change to a file your skills depend on, or a server change you must act on. Read "Affects custom skills" and "Action required" carefully. |
| **Minor** (1.1.0) | New skills, new guidance or a server version bump. Nothing you rely on breaks. |
| **Patch** (1.0.1) | Wording fixes and corrections. Nothing changes how the skills behave. |

The files your own skills depend on are `cityskills-core/SKILL.md`, `references/mcp-tools.md`, `references/handoff.md` and `assets/profile.example.md`. Changes that could break your skills are always major, and every change to these files is listed under "Affects custom skills".
