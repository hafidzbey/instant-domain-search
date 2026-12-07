---
name: instant-domain-search
description: Find and vet brandable domain names with Instant Domain Search MCP — search a label across extensions, generate .com variations, check up to 50 domains, and screen USPTO trademarks before shortlisting. Use for naming a startup, product, app, or campaign domain.
---

# Instant Domain Search

Use the official free MCP server `https://mcp.instantdomainsearch.com/mcp`
(Streamable HTTP, no auth), or the bundled local stdio proxy in `server/`.

## Tools
- `search_domains(name, tlds?, limit?)` — one label across extensions.
- `generate_domain_variations(name, limit?)` — .com prefix/suffix alternatives.
- `check_domain_availability(domains[<=50])` — full domain names.
- `search_trademarks(query, mode?, limit?)` / `get_trademark_details(serial_number)` — indexed USPTO records.

## Workflow
1. **Naming brief**: audience, tone, keywords, must-avoid words, preferred TLDs (.com first, then .io/.ai/.co/.app as relevant), max length.
2. **Generate candidates**: 10–20 labels (short, pronounceable, no hyphens/numbers unless requested). Avoid famous-brand lookalikes.
3. **Search**: `search_domains` per top label with chosen `tlds`. Note `isRegistered`, `research_url`, aftermarket listings/prices.
4. **Variations**: if .com is taken, `generate_domain_variations` and re-check finalists with `check_domain_availability` (batch ≤50).
5. **Trademark screen**: `search_trademarks` (fuzzy, then exact) for each finalist; inspect live marks in relevant classes via `get_trademark_details`.
6. **Shortlist**: table — domain, status, TLD fit, length, trademark flags, research_url, next step. Recommend top 3 with reasoning.

## Caveats (always state)
- Status comes from a **daily index** (registry zone files + DNS observation), **not a live registry query**. A domain shown available may be taken, premium, or reserved — **confirm at a registrar before purchase or announcing**.
- `isRegistered: null`/uncovered extensions mean unknown, not available.
- Trademark results are indexed USPTO records, **not a legal clearance opinion**; recommend counsel for serious launches.
- Never claim a domain is "yours" or purchased; this skill only searches.

## Quality checks
- Label-only input to `search_domains` (no dot/space); full domains to `check_domain_availability`.
- Don't present aftermarket/premium listings as standard registration price.
- Keep shortlist diverse (not 10 near-identical spellings).
