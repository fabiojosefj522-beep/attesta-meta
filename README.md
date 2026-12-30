# Attesta

![Attesta seal](icon.png)

**The canon your agents must follow — checked before they speak; on the Cofre plan, recorded after.**

Attesta is the trust record of a company in the assistant era: the one place where what your agents may say is written down, attested by the owner, checked before an agent speaks and, on the Cofre plan, recorded after it.

Three readings of a single record:

- **Canon** — the portable, owner-attested set of rules, limits and approved claims your agents must follow. Written once, readable by every AI assistant, and exportable in an open format (JSON + Markdown) at any time, free. The canon is the door: it is never locked in.
- **Check** — before an agent speaks, it asks "may I say this?" and gets back allowed, forbidden, or allowed-with-condition, with the exact canon rule cited. The check runs inside the agent's own loop, through MCP.
- **Trail** — on the Cofre plan, each final text the agent records is tied to the version of the canon that governed it, hash-chained and kept for 10 years, so a dispute can be read back rule-by-rule, utterance-by-utterance.

Attested by the owner, not by us: the company owner signs the canon with their own key. Attesta keeps the record; the record states only what was attested, checked and said — never anything else.

## Connect

- MCP endpoint: `https://mcp.attesta.tools/mcp` (Streamable HTTP, API key required — the key is generated in your account)
- Website: https://attesta.tools/
- Guides: [Claude](https://attesta.tools/guias/claude) · [Grok Build (Cursor)](https://attesta.tools/guias/cursor)

## Tools

- `read_canon` — read the canon (whole, by part, or by topic)
- `get_official_limit` — the official limit for a topic
- `check_text` — check a draft utterance against the canon before it is sent
- `record_final_text` — record the final utterance in the trail (Cofre plan)

## This repository

Public metadata only — `server.json` and documentation for directories and the MCP Registry. The Attesta server is hosted; there is no server code in this repository.

- MCP Registry: `tools.attesta/attesta`
- Glama: https://glama.ai/mcp/connectors/tools.attesta.mcp/attesta
