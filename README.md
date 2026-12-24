# Hunter Smith

Pre-law political science student at the **University of Pittsburgh** building open-source tools that make public records, genealogy, and government data usable by AI agents — and by people.

I build an interconnected **public-records ecosystem**: MCP servers, Claude skills, and libraries that search archives, courts, census data, and historical records with citations and honest confidence labels. Never a fake "proven match."

## Flagship

**[public-records-mcp](https://github.com/hunnerchristian4-rgb/public-records-mcp)** — 18 public-records & open-data APIs for Claude (Library of Congress, NARA, CourtListener, SEC EDGAR, Census, FRED, Congress.gov, Smithsonian, Europeana, and more). 9 tools need no API key. Zero dependencies.

```bash
npx -y public-records-mcp
```

Hosted (Streamable HTTP): `https://public-records-mcp.playfirsties.workers.dev/mcp`

Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.hunnerchristian4-rgb) as `io.github.hunnerchristian4-rgb/public-records-mcp` and on [Glama](https://glama.ai/mcp/servers/hunnerchristian4-rgb/public-records-mcp).

## The ecosystem

| Project | What it does | Install |
|---|---|---|
| [public-records-mcp](https://github.com/hunnerchristian4-rgb/public-records-mcp) | 18 public-records APIs as MCP tools for Claude | `npx -y public-records-mcp` |
| [profrank](https://github.com/hunnerchristian4-rgb/profrank) | RateMyProfessors rankings for any college — MCP server, Chrome extension, Claude skill/plugin, weighted PittRank scoring | `npx -y profrank-mcp` |
| [agent-skills](https://github.com/hunnerchristian4-rgb/agent-skills) | 6 free Claude skills: public records, genealogy brick wall, FOIA, census, profrank, viral launch | `npx skills add hunnerchristian4-rgb/agent-skills` |
| [search-person](https://github.com/hunnerchristian4-rgb/search-person) | Search a historical figure across 11–18 archive sources; clickable HTML/MD/PDF report | `./search-person.sh --all "Frederick Douglass" --open` |
| [wall1870-lib](https://github.com/hunnerchristian4-rgb/wall1870-lib) | Evidence-scoring library for pre-1870 genealogy: rank candidate households, never claim proof | `npm i wall1870-lib` |
| [foia-mcp](https://github.com/hunnerchristian4-rgb/foia-mcp) | FOIA agency search, MuckRock lookup, deterministic request drafting | `npx -y foia-mcp` |
| [census-explorer](https://github.com/hunnerchristian4-rgb/census-explorer) | ACS demographics with margins of error, honest 1-yr vs 5-yr handling | `npx -y census-explorer` |
| [genealogy-records](https://github.com/hunnerchristian4-rgb/genealogy-records) | LOC newspapers + DPLA + Europeana, unified genealogy search | `npm i genealogy-records` |
| [category-check](https://github.com/hunnerchristian4-rgb/category-check) | Answer normalization, typo tolerance, and split-scoring library (powers [firsties.app](https://firsties.app)) | `npm i category-check` |
| [mcp-http-wrappers](https://github.com/hunnerchristian4-rgb/mcp-http-wrappers) | Hosted Streamable HTTP MCP wrappers (Cloudflare Workers) | — |
Live demo: [Try public-records-mcp on Hugging Face Spaces](https://huggingface.co/spaces/findsapientia/public-records-mcp) — no install, no API key for the demo tools.
Also live: **[PittRank](https://pittrank.me)** — Spring 2027 Pitt classes ranked by weighted professor score. **[Firsties](https://firsties.app)** — daily word game: one letter, every category, say what nobody else says.

## Skills on Agensi (free)

- [Public Records](https://www.agensi.io/skills/public-records) · [Genealogy Brick Wall](https://www.agensi.io/skills/genealogy-brick-wall) · [FOIA Request](https://www.agensi.io/skills/foia-request) · [Census Research](https://www.agensi.io/skills/census-research) · [Profrank](https://www.agensi.io/skills/profrank) · [Viral Launch](https://www.agensi.io/skills/viral-launch)
- Packs: [Public Records Pack](https://www.agensi.io/skills/public-records-pack) · [Genealogy Pack](https://www.agensi.io/skills/genealogy-pack)

## Principles

- **$0 and open source.** MIT, zero-dependency where possible, free tiers only.
- **Citations over summaries.** Primary sources, margins of error, negative evidence.
- **Honest labels.** Probable is not proven; thin evidence gets flagged.
- **Privacy.** Historical/public-figure research only; living people stay private.

Good first issues are open in every repo — contributions welcome.
