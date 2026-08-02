# SEO Superpowers

A skill for Claude Code, Grok, and similar agents that use the **[MarketingTracer](https://app.marketingtracer.com) MCP**.

It stops shallow SEO answers (keyword dumps, a single traffic %) and forces multi-source analysis: Search Console + Analytics + on-page scan → **what’s real, where, why, what to fix first**.

**Skill name:** `seo-superpowers`  
**Slash command:** `/seo-superpowers`  
**Requires:** [MarketingTracer MCP](https://app.marketingtracer.com/mcp) connected with a Personal API Key.

---

## Install

### Claude Code (this project)

```bash
mkdir -p .claude/skills/seo-superpowers
curl -fsSL https://raw.githubusercontent.com/corewebvitals/seo-superpowers/main/SKILL.md \
  -o .claude/skills/seo-superpowers/SKILL.md
```

### Claude Code (all projects)

```bash
mkdir -p ~/.claude/skills/seo-superpowers
curl -fsSL https://raw.githubusercontent.com/corewebvitals/seo-superpowers/main/SKILL.md \
  -o ~/.claude/skills/seo-superpowers/SKILL.md
```

### Grok (all projects)

```bash
mkdir -p ~/.grok/skills/seo-superpowers
curl -fsSL https://raw.githubusercontent.com/corewebvitals/seo-superpowers/main/SKILL.md \
  -o ~/.grok/skills/seo-superpowers/SKILL.md
```

### Grok (this project)

```bash
mkdir -p .grok/skills/seo-superpowers
curl -fsSL https://raw.githubusercontent.com/corewebvitals/seo-superpowers/main/SKILL.md \
  -o .grok/skills/seo-superpowers/SKILL.md
```

### Clone

```bash
git clone https://github.com/corewebvitals/seo-superpowers.git
# then copy SKILL.md into your client’s skills folder as above
```

Reload or restart the assistant after installing.

---

## Before you use it

1. Connect the MarketingTracer MCP (in-app **Settings → MCP Server**, or your client’s MCP config).
2. Install this skill.
3. Ask a real question, e.g. *Why is organic traffic down?* or *How do I improve the homepage?*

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

## License

MIT — use freely with MarketingTracer MCP.
