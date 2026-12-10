# SEO Superpowers

Skill for the **[MarketingTracer](https://app.marketingtracer.com) MCP**: pull live Search Console, Analytics and on-page scan data, **show the numbers**, and **how to fix specific SEO issues**.

**Requires:** [MarketingTracer MCP](https://app.marketingtracer.com/mcp) connected (Personal API Key).

---

## Install (Claude Code)

```text
/plugin marketplace add corewebvitals/seo-superpowers
```

```text
/plugin install seo-superpowers@seo-superpowers
```

```text
/reload-plugins
```

Or: **Browse and install plugins** → marketplace **seo-superpowers** → install **seo-superpowers**.

Optional: `/seo-superpowers`

---

## After install

1. Connect the MarketingTracer MCP.
2. Install the skill (commands above).
3. Ask e.g. *How do I improve the homepage?* or *What’s wrong with this URL?*

You should get **data + concrete fixes**, not generic SEO advice.

### Example questions

| You ask | Skill tends to use |
|---------|-------------------|
| How do I improve the homepage? | `page_brief` |
| Why did organic traffic drop? | `diagnose_traffic_drop` |
| What should we fix first? | `find_opportunities` |
| Are our pages competing for the same keywords? | `find_cannibalization` |
| Which queries do we almost rank for? | `find_content_gaps` |
| How many clicks do we get from Google's AI Overviews? | `get_searchconsole_ai_summary`, `get_searchconsole_ai_rows` |

---

## What it uses

`page_brief`, `diagnose_traffic_drop`, `find_opportunities`, `find_content_decay`, `find_content_gaps`, `find_cannibalization`, `cluster_performance`, `get_search_console`, `get_searchconsole_ai_summary`, `get_searchconsole_ai_rows`, `get_analytics`, `get_scan`, `list_sites`.

---

## Layout

```
.claude-plugin/marketplace.json
skills/seo-superpowers/SKILL.md
```

---

## License

MIT
