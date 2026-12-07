# Instant Domain Search — Skill + MCP

Find brandable domains with the official Instant Domain Search MCP, plus a
local stdio proxy so any MCP client can use it.

- Official MCP: `https://mcp.instantdomainsearch.com/mcp` (Streamable HTTP, no auth)
- Tools: `search_domains`, `generate_domain_variations`,
  `check_domain_availability` (≤50), `search_trademarks`, `get_trademark_details`
- Skill: see `SKILL.md` (naming → search → variations → trademark → shortlist)

## Use the official server directly
See `mcp.json` (`instant-domain-search-remote`).

## Use the local proxy (stdio, Python 3 stdlib only)
```bash
python3 server/server.py
```
Config example: `mcp.json` (`instant-domain-search-local`, adjust path).

## Tests
```bash
python3 -m unittest discover -s tests -v            # offline unit tests
INSTANT_LIVE=1 python3 -m unittest discover -s tests -v   # + live upstream
```

## Caveats
Domain status reflects a daily index built from registry zone files and DNS
observation feeds, not live registry queries. Confirm availability and price
at a registrar before purchase. Trademark search covers indexed USPTO records
and is not a legal clearance opinion.
