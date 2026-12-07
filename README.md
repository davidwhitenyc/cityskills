# cityskills

<!-- HERO IMAGE: insert here, e.g. ![cityskills](images/hero.png) (images live in images/, D-019) -->

By **David White** · [david.white@changemakerdata.nyc](mailto:david.white@changemakerdata.nyc) · [changemakerdata.nyc](https://changemakerdata.nyc)

Agent skills for New York City open data, built on two MCP servers: [BetaNYC's ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp), which finds datasets across New York's data portals, and [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server), which reads live metadata and runs queries on Socrata portals.

Made for organizers, advocates and data teams working for civic change, from community groups to unions and nonprofits. The skills help them use public data to strengthen their communities and tell the story of the data to the public, stakeholders and officials.

Each skill is a `SKILL.md` file in the open Agent Skills format, usable by any agent that supports skills and MCP. You copy them into your project, where they belong to you: use them as they are, adapt them, or add your own alongside them.

> **Not released yet.** cityskills is in development and not ready to install. Setup instructions will appear here when v1.0.0 is tagged.

## Skills

- **[cityskills-core](skills/cityskills-core/)**: the hub. Every other skill starts here; it holds the shared rules for using both servers.

More skills are in development.

## Privacy

The skills send search terms and queries to public data portals, so those requests leave your machine. Keep private details out of what you ask your agent to search for.

## Following development

- [INSTALL.md](INSTALL.md): the full install guide (draft)
- [DEVLOG.md](DEVLOG.md): current focus, decisions and a dated log
- [STRUCTURE.md](STRUCTURE.md): the planned file layout

## Credits and licences

- cityskills: MIT licence, copyright (c) 2026 David White. See [LICENSE](LICENSE).
- [ny-data-registry-mcp](https://github.com/BetaNYC/ny-data-registry-mcp) by BetaNYC. Registry data is licensed CC BY-SA 4.0.
- [socrata-mcp-server](https://github.com/npstorey/socrata-mcp-server) by npstorey, MIT licence.
- Project structure inspired by Yan Holtz's [dataviz-skills](https://github.com/holtzy/dataviz-skills).
