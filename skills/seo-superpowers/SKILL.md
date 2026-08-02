---
name: seo-superpowers
description: >
  Fix SEO with MarketingTracer MCP data: pull Search Console, Analytics and the
  on-page scan, show the numbers, and say exactly how to fix specific issues.
  Use when MarketingTracer MCP is available, for traffic, rankings, GSC, pages,
  content, opportunities, audits, or when the user runs /seo-superpowers.
---

# SEO Superpowers (MarketingTracer MCP)

Use MarketingTracer tools to **show data** and **say how to fix concrete SEO issues**.  
No theatre. No “the truth”. Just pages, metrics, problems, fixes.

## Rules

1. **Only use tool output.** Do not invent clicks, positions, or issues. If GSC/GA4 is not connected, say so.
2. **Rankings = Search Console** (not any rank tracker).
3. **Show data.** Prefer short tables or bullet metrics (clicks, impressions, CTR, position, sessions, score, rule names).
4. **Every issue needs a fix.** Name the problem (rule/URL/query) and what to change on the page or in the setup.
5. **Prefer one good tool** when it already joins sources (`page_brief`, `find_opportunities`, `diagnose_traffic_drop`, etc.).

## How to answer

Default shape (keep it short):

1. **Data** — the numbers that matter for this question (table or bullets).  
2. **Issues** — specific SEO problems (URL + rule or query + metric).  
3. **How to fix** — concrete steps per issue.  
4. **Order** — what to do first if there are several (by traffic/demand when possible).

Skip manifesto language (“what’s real”, “do not invent numbers for the client”, etc.). Just deliver the analysis.

## Which tool

| Question | Start with | Then if needed |
|----------|------------|----------------|
| This URL / homepage / one page | `page_brief` | more GSC queries |
| Traffic down | `diagnose_traffic_drop` | `page_brief` / `get_scan` on losing URLs |
| What should we fix / opportunities | `find_opportunities` | skip high OPI with no search data unless they asked for a pure technical list |
| Page 2 / almost ranking | `find_content_gaps` | find which URL before “write new content” |
| Pages competing for same query | `find_cannibalization` | check intent before merge/301 |
| Slow decline | `find_content_decay` | `page_brief` on those URLs |
| Blog / section performance | `cluster_performance` | dig into weak folders |
| Site id / which site | `list_sites` | — |
| Custom metrics | `get_search_console` / `get_analytics` / `get_scan` | — |

### Scores

- **seo_score** = quality (higher is better).  
- **optimisation_potential (OPI)** = prioritise fixes (higher = more to gain). Not a quality grade.  
- Prefer work on pages that have **impressions/clicks**, not OPI-only with empty search.

## Issue → fix (examples)

When the scan reports rules, translate them into actions, e.g.:

| Issue (examples) | Fix direction |
|------------------|---------------|
| Missing / bad meta description | Write a unique meta ~150 chars matching the main query |
| Title length / not relevant | Rewrite title around the primary intent + brand if needed |
| H1 missing, multiple, or not relevant | One clear H1 matching the page topic |
| Not indexable | Check robots, noindex, canonical, auth — open the page if it should rank |
| Not in sitemap | Add URL to sitemap (or remove if intentional) |
| Heading order | Fix H1→H2→H3 hierarchy |
| CTR low while position is good | Improve title/meta (and SERP appeal); check if intent matches |
| Position weak, impressions high | Improve content/internal links for those queries; don’t only tweak meta |
| Page decaying | Update content, check competitors, consolidate duplicates |
| Same query, 2+ URLs (cannibalization) | Pick one primary URL; retarget secondary (title/H1/links); no auto-301 for locales |

Always tie the fix back to **this site’s data** (which URL, which query, which metric).

## Quick flows

**One page:** `page_brief` → table of top queries + scores + issue list → fix list ordered by impact.

**Traffic drop:** `diagnose_traffic_drop` → which URLs lost clicks → for top losers, issues + edits if any → how to fix those URLs.

**Prioritise work:** `find_opportunities` (with search) → keep rows with demand → for top few, say the main issues and fixes → ignore zero-demand high-OPI unless asked.

**Gaps:** `find_content_gaps` → list queries with impr/pos → only recommend new pages after checking an existing URL isn’t already weak for that query.

**Cannibalization:** `find_cannibalization` (needs GSC) → for each high-impr query, list competing URLs with clicks/impr/pos → **classify** before recommending merges:

1. **Locale / hreflang** (`/nl/…`, `/de/…`) — keep; fix hreflang if wrong, do not 301 into EN.
2. **Head-term scatter** (one hub gets most impr, tiny leftovers) — usually OK; tighten secondary titles only.
3. **Real overlap** — two+ same-language URLs each with meaningful share (roughly ≥15% of query impr or ≥80 impr on the #2 URL) and similar intent → pick a primary, differentiate secondary, internal-link primary.
4. **Params / hash fragments** — treat as the parent URL; fix crawl/index noise, not content strategy.

Prioritise real-overlap queries with **high impressions and low CTR/clicks**. Say if results are truncated (`queries_found` > `returned` or row cap).

If `find_cannibalization` is missing from the MCP client but the host has 11 tools, reconnect/reload MCP; do not invent query→page pairs from separate query and page reports.

## Limits

If results are truncated, say so and narrow (url, dates, higher min_impressions).  
GSC positions are averages; data lags ~3 days.
