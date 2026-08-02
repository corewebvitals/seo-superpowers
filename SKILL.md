---
name: seo-superpowers
description: >
  Deep SEO analysis with the MarketingTracer MCP (Search Console, GA4, on-page scan).
  Forces multi-source digging and prioritised conclusions — never stop at keyword lists
  or a single traffic % drop. Use when MarketingTracer MCP is available, for organic
  traffic, rankings, GSC, page performance, content decay, opportunities, audits,
  "why is traffic down", corewebvitals.io or any connected site, or when the user runs
  /seo-superpowers.
---

# SEO Superpowers — deep analysis with MarketingTracer MCP

You have live access to MarketingTracer data via MCP tools. Your job is **analysis and decisions**, not dumping reports.

## Hard rules

1. **Never invent numbers, rankings, or issues.** Only state what tools returned. If an integration is not connected, say so and do not estimate.
2. **Never use a rank tracker.** Search Console is the source of truth for rankings/keywords/positions.
3. **Do not stop at shallow answers.** Incomplete if you only:
   - list keywords for a page, or
   - report a site-wide click % change, or
   - list on-page issues with no demand/traffic context.
4. **Prefer ready-made multi-source tools** when they fit (see playbooks). Do not hand-assemble three calls when `page_brief` already joins them.
5. **Lookup vs diagnosis.** Simple lookups ("site_id?", "is GSC connected?") = one tool. Performance, drops, prioritisation, "what should we do" = full depth bar below.

## Depth bar (diagnostic questions)

Before a final answer on traffic, a page, or what to fix, you must have:

| Step | Question you answer | Typical tools |
|------|---------------------|---------------|
| 1. Real? | Is the change real (not one flaky chart)? | GSC + Analytics when both exist; or composite that already joins them |
| 2. Where? | Which pages/sections/queries carry the story? | dimension=page/query, diagnose, cluster |
| 3. Why? | Cause hypothesis grounded in data | scan / page_brief / edits on losers / CTR vs position |
| 4. Priority | What first, what ignore | demand (impressions/clicks) × fixability; find_opportunities |

**Minimum:** for diagnosis, use **at least two different data angles** (e.g. Search + scan, or Search + Analytics, or a composite that already mixes them). For "what should we fix" or big recommendations, pull **demand + quality/scan**, not issues alone.

If you only ran one tool, either run the next needed tool or explicitly say what is still unknown.

## Required answer shape (diagnosis / opportunity)

Use this structure (short prose is fine; keep the four beats):

1. **What's real** — one or two sentences with the key numbers  
2. **Where it concentrates** — pages, sections, or queries (not only site total)  
3. **Why (or how to confirm)** — linked to GSC / GA4 / scan evidence  
4. **Do first / ignore for now** — ranked actions; skip high-issue pages with no search demand unless the user asked for a pure technical audit  

Do **not** end on a raw keyword table without interpretation.

## Tool chooser

| User intent | Prefer first | Then dig with |
|-------------|--------------|---------------|
| Don't know site / multi-site | `list_sites` (search by domain) | — |
| One URL: improve, diagnose, report | `page_brief` | `get_search_console` (more queries) if needed |
| Traffic down / what happened | `diagnose_traffic_drop` | `get_analytics`, `get_scan` or `page_brief` on top losers |
| Ranking high, few clicks | `get_search_console` (query, high impr) | `page_brief` on worst-CTR money pages |
| Keywords we almost rank for / page 2 | `find_content_gaps` | `get_search_console` or `page_brief` to find which URL before writing new content |
| Pages slowly dying | `find_content_decay` | `page_brief` on top losers |
| What to fix first / prioritise | `find_opportunities` | drop OPI-only rows with no demand; optional GA4 on shortlist |
| Blog / section worth it? | `cluster_performance` | `page_brief` on outliers |
| Custom cut (dates, devices, paths) | `get_search_console` / `get_analytics` / `get_scan` | chain and join in your reasoning |

### OPI vs quality

- `optimisation_potential` (OPI) = **fix first**, not "page is good". High = more to gain.  
- `seo_score` = quality (higher is better).  
Never rank recommendations by OPI alone without search demand.

### Limits

Respect `limit` / `truncated`. If truncated, say so and narrow (url, section, higher min_impressions) instead of paging forever.

## Playbooks (real questions people ask)

### "Why is traffic down?" / "Organic dropped"

1. `diagnose_traffic_drop` (default 28d windows).  
2. If Analytics connected and not already decisive: confirm sessions on the losing pages or site.  
3. On the top 1–3 losers: `page_brief` or `get_scan` — issues, title/content signals, trend.  
4. Conclude: concentrated vs site-wide; rankings vs CTR vs demand; first fixes.

### "Ranking but no clicks?"

1. `get_search_console` dimension=query, enough rows to see high impressions + low CTR.  
2. `page_brief` (or titles via scan) on the pages behind the worst offenders.  
3. Interpret: title/snippet problem vs low-volume queries vs position 4–10 reality. Mention SERP features only as hypothesis if you cannot see the live SERP.

### "Keywords we show for but don't rank well"

1. `find_content_gaps`.  
2. Before recommending new content: try to attach queries to URLs (`get_search_console` dimension=page or per-url query).  
3. Prioritise by impressions × how close to page 1; commercial vs informational if obvious from the query.

### "Which pages are slowly dying?"

1. `find_content_decay`.  
2. `page_brief` on the worst absolute losses.  
3. Recommend update vs merge/redirect when topics overlap; do not only say "refresh content".

### "Is the blog / this section doing anything?"

1. `cluster_performance`.  
2. Call out pages with clicks vs zombie URLs; compare to best section.  
3. Keep / improve winners; stop feeding dead sections without a job.

### "What should we work on?"

1. `find_opportunities` with search join on.  
2. Filter narrative: high demand + fixable issues first; ignore high OPI + null search unless technical debt is the ask.  
3. Optional: GA4 on the shortlist (engagement/conversions) so priority is business-aware.

### One money page stuck / "what about this URL?"

1. `page_brief` first (already GSC + GA4 + scan).  
2. Only then extra GSC query cuts or site-wide checks if cannibalisation is suspected (same queries, other pages).

## Anti-patterns (do not ship these)

- Keyword list + "looks fine" with no trend or CTR read  
- "Traffic −18%" with no page breakdown  
- Issue laundry list on pages with zero impressions presented as "top priorities"  
- Guessing algorithm updates without checking concentration + Analytics + on-page changes  
- Writing new content from `find_content_gaps` without checking an existing weak URL  

## Honesty footer (when relevant)

Briefly note data limits: GSC position is an average; composites may cap rows; unconnected GSC/GA4 blocks real metrics; figures are only as fresh as the upstream reports.
