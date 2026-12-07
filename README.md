# cityskills

<!-- HERO IMAGE (D-033): replace this comment with
     ![cityskills: Find NYC data, know its limits, tell your story.](images/hero.png)
     and delete images/.gitkeep in the same commit. -->

By **David White** · [david.white@changemakerdata.nyc](mailto:david.white@changemakerdata.nyc) · [changemakerdata.nyc](https://changemakerdata.nyc)

**Find NYC data, know its limits, tell your story.**

cityskills is a set of skills for AI agents. It's made for organizers, advocates and data teams working for civic change, from community groups to unions and nonprofits. The skills help them use public data to strengthen their communities and tell the story of the data to the public, stakeholders and officials.

> **Not released yet.** cityskills is in development and not ready to install. Setup instructions will appear here when v1.0.0 is tagged.

## Why

Searching for public data works from the words you type. Portal search pages, the Socrata server and BetaNYC's registry all match your words against dataset titles, descriptions and tags; the registry also helps with word stems, a list of synonyms and 24 topics. That works well when you already know what the data is called. Most people start somewhere else: with a concern on their block, a hunch, or a goal for their group.

cityskills starts where people start. It helps you work out what you want to know and why, translates that into questions and vocabulary a dataset search can act on, then helps you see what the data can and can't tell you, and tell the story well.

## What it helps you do

1. **Start from your questions, not from a dataset.** *Wonderings* is a short conversation that helps you work out what you want to know and why, then turns it into exploratory questions (what to count, where, over what period, compared with what) and the words datasets actually use.
2. **See what's there, and what isn't.** *Missingness* shows what data is available, where it has gaps and what is absent altogether. Often the story is in what isn't there.
3. **Know where your data comes from.** *Data-biography* describes each dataset you choose: who collected it and why, how, what it leaves out, and what it can and can't support.
4. **Tell the story without deficit framing.** *Framing* helps you report what you find without reducing communities to their problems.

Use them in that order or on their own. One more skill, *cityskills-core*, holds the rules they share; every skill starts there.

## How it works

cityskills runs inside an AI agent that supports skills and MCP, the standard way agents connect to outside tools. It uses two open-source tools:

- [BetaNYC's ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) finds datasets across New York's data portals.
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) reads live dataset details and runs queries on portals such as NYC Open Data.

As you work, the skills keep a notes file in your project, `cityskills-notes.md`, with your questions, the data they find, the history of the datasets you choose and your framing notes, so you can pick up where you left off. An optional profile, `cityskills-profile.md`, tells them about your organization's goals.

The skills are plain files you copy into your project. They're yours to use as they are, adapt, or build on with skills of your own.

## Privacy

Only the search terms listed in your notes file are sent to public data portals, and your agent asks before adding to that list. Your profile and the rest of your notes are never sent to the portals. Your AI agent does read them, so its own privacy terms apply.

## Following development

- [INSTALL.md](INSTALL.md): the full install guide (draft)
- [ADAPTING.md](ADAPTING.md): adding your own skills and updating (draft)
- [DEVLOG.md](DEVLOG.md): current focus, decisions and a dated log
- [STRUCTURE.md](STRUCTURE.md): the planned file layout

## Credits and licences

- cityskills: MIT licence, copyright (c) 2026 David White. See [LICENSE](LICENSE).
- [ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) by BetaNYC. Registry data is licensed CC BY-SA 4.0.
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) by npstorey, MIT licence.
- Project structure inspired by Yan Holtz's [dataviz-skills](https://github.com/holtzy/dataviz-skills).
- Influences: *Data Feminism* by Catherine D'Ignazio and Lauren F. Klein; *Democracy's Data* by Dan Bouk; *DataStory* by Nancy Duarte; the data biography, from Heather Krause and We All Count.
