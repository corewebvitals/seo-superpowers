# SEO Superpowers

Deep SEO analysis skill for the **[MarketingTracer](https://app.marketingtracer.com) MCP**.

It stops shallow answers (keyword dumps, a single traffic %) and forces multi-source analysis: Search Console + Analytics + on-page scan → **what’s real, where, why, what to fix first**.

**Requires:** [MarketingTracer MCP](https://app.marketingtracer.com/mcp) connected (Personal API Key).

---

## Install (Claude Code)

In Claude Code, run:

```text
/plugin marketplace add corewebvitals/seo-superpowers
```

Then install the plugin from that marketplace:

```text
/plugin install seo-superpowers@seo-superpowers
```

Reload plugins if needed:

```text
/reload-plugins
```

You can also use the plugin UI: **Browse and install plugins** → marketplace **seo-superpowers** → install **seo-superpowers**.

Optional slash command once loaded: `/seo-superpowers`

---

## After install

1. Connect the MarketingTracer MCP first (in-app **Settings → MCP Server**, or your client MCP config).
2. Install this skill via the marketplace commands above.
3. Ask a real question, e.g. *Why is organic traffic down?* or *Highest-ROI work this sprint?*

The agent should call several tools and finish with priorities — not only a keyword list.

---

## What it does

| Instead of… | It pushes toward… |
|-------------|-------------------|
| Listing keywords | Trend, CTR, demand, what matters |
| “Traffic −18%” | Which pages, GSC vs Analytics, cause |
| Random SEO issues | Issues on pages that have search demand |
| Endless audit | **Do first / ignore for now** |

Uses MarketingTracer tools such as `page_brief`, `diagnose_traffic_drop`, `find_opportunities`, `find_content_decay`, `find_content_gaps`, `cluster_performance`, plus raw GSC / GA4 / scan when needed.

---

## Repo layout

```
.claude-plugin/marketplace.json   # Claude Code marketplace manifest
skills/seo-superpowers/SKILL.md   # The skill
```

---

## License

MIT
