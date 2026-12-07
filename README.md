# cityskills

<!-- HERO IMAGE (D-033): replace this comment with
     ![cityskills: Find NYC data, know its limits, tell your story.](images/hero.png)
     and delete images/.gitkeep in the same commit. -->

By **David White** · [david.white@changemakerdata.nyc](mailto:david.white@changemakerdata.nyc) · [changemakerdata.nyc](https://changemakerdata.nyc)

**Find NYC data, know its limits, tell your story.**

Every row in a city dataset is a person. A tenant who called about the heat. A family on a waitlist. Neighbours who have waited years for a street tree. cityskills helps you find those people in New York City's public data, see what the data can and can't tell you, and tell their story honestly.

It's made for organizers, advocates and data teams working for civic change, from community groups to unions and nonprofits. You don't need to think of yourself as a "data person" (yet). If you know your community and want to find the evidence behind what you see, you have what you need to start.

> **Not released yet.** cityskills is in development and not ready to install. Setup instructions will appear here when v1.0.0 is tagged.

## Why

Searching for public data works from the words you type. Portal search pages, the Socrata server and BetaNYC's registry all match your words against dataset titles, descriptions and tags, and the registry helps with word stems, a list of synonyms and 24 topics. That works well when you already know what the data is called.

Most people don't start with the words. They start with a concern on their block. A hunch. A goal for their group.

cityskills starts where you start. It helps you work out what you want to know and why, turns that into questions a dataset search can act on, shows you what the data can and can't tell you, and helps you tell the story well.

## What it helps you do

1. **Start from your questions, not from a dataset.** [*Wonderings*](skills/cityskills-wonderings/) is a short conversation that helps you work out what you want to know and why, then turns it into questions you can explore (what to count, where, over what period, compared with what) and the words datasets actually use.
2. **See what's there, and what isn't.** [*Missingness*](skills/cityskills-missingness/) shows what data is available, where it has gaps and what is absent altogether. Often the story is in what isn't there.
3. **Know where your data comes from.** [*Data-biography*](skills/cityskills-data-biography/) tells the story of each dataset you choose: who collected it and why, how, what it leaves out, and what it can and can't support.
4. **Tell the story without deficit framing.** [*Framing*](skills/cityskills-framing/) helps you report what you find without reducing communities to their problems, and without changing a single fact.

Use them in that order or on their own. One more skill, [*cityskills-core*](skills/cityskills-core/), holds the rules they share; every skill starts there.

## How it works

cityskills is a set of skills: plain instructions that an AI agent reads and follows. They work with any agent that supports skills and MCP, the standard way agents connect to outside tools. Setting it up takes a little technical comfort, or a friend who has it.

The skills use two open-source tools:

- [BetaNYC's ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) finds datasets across New York's data portals.
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) reads live dataset details and runs queries on portals such as NYC Open Data.

As you work, the skills keep a notes file in your project, `cityskills-notes.md`, with your questions, the data they find, the history of the datasets you choose and your framing notes, so you can pick up where you left off. An optional profile, `cityskills-profile.md`, tells them about your organization.

The skills are plain files you copy into your project. They're yours: use them as they are, adapt them, or build skills of your own on top of them.

## Privacy

Only the search terms listed in your notes file are sent to public data portals, and your agent asks before adding to that list. Your profile and the rest of your notes are never sent to the portals. Your AI agent does read them, so its own privacy terms apply.

## Following development

- [INSTALL.md](INSTALL.md): the full install guide (draft)
- [ADAPTING.md](ADAPTING.md): adding your own skills and updating (draft)
- [DEVLOG.md](DEVLOG.md): current focus, decisions and a dated log
- [STRUCTURE.md](STRUCTURE.md): the planned file layout

## Credits and thanks

cityskills stands on other people's work, and I'm grateful for it.

- **BetaNYC** built [ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) and the registry of New York's data portals behind it. It's what lets an agent find NYC data at all. Registry data is licensed CC BY-SA 4.0.
- **npstorey** built [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server), which lets an agent read the data itself (MIT licence).
- **Yan Holtz**'s [dataviz-skills](https://github.com/holtzy/dataviz-skills) inspired the project's structure.
- **Influences:** *Data Feminism* by Catherine D'Ignazio and Lauren F. Klein; *Democracy's Data* by Dan Bouk; *DataStory* by Nancy Duarte; and the data biography, from Heather Krause and We All Count.

cityskills is MIT-licensed, copyright (c) 2026 David White. See [LICENSE](LICENSE).

---

Find the data. Know its limits. Tell your story. **Watch this repo for the v1.0.0 release**, and if you try cityskills, I'd love to hear what you find.
