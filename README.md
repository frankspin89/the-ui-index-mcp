# The UI Index MCP & Agent Skill

Remote MCP server, Agent Skill, and Cursor rule for [The UI Index](https://theuiindex.com): what pages like yours contain, in what order and at what sizes, counted on 3,409 live websites (17,684 desktop and mobile screens).

This repository holds the public client configuration, Agent Skill (`skills/the-ui-index/SKILL.md`), Cursor rule (`rules/the-ui-index.mdc`), and MCP Registry manifest (`server.json`) for the hosted read-only endpoint at `https://theuiindex.com/mcp`.

Try a live JSON-RPC call in your browser without an account on [theuiindex.com/mcp](https://theuiindex.com/mcp?from=github), or paste your `:root` / Tailwind `@theme` CSS directly into the [live design checker](https://theuiindex.com/tools/design-check?from=github).

## Same Prompt, Two Runs

![Same SaaS pricing prompt checked by check_design against 787 live desktop pricing pages: Run A without MCP fails WCAG contrast at 2.4:1 with 84px hero and 14px body text; Run B with get_design_brief + check_design passes AAA at 7.2:1 with 52px hero, 16px body text, and plans above the fold](assets/cronlog-before-after-1600x900.png)

*Measured live against **787 desktop pricing pages** via `get_design_brief` + `check_design`. Grounding catches WCAG contrast failures and out-of-range defaults before review; it reports what live websites ship, never a guaranteed conversion lift.*

## Quick Start

### Agent Skill (`npx skills add`)

Install the skill into Claude Code, Cursor, Codex, or Antigravity:

```bash
npx skills add frankspin89/the-ui-index-mcp
```

### Claude Code

```bash
claude mcp add --transport http --scope user the-ui-index https://theuiindex.com/mcp
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "the-ui-index": {
      "url": "https://theuiindex.com/mcp"
    }
  }
}
```

Add the project Cursor rule:

```bash
mkdir -p .cursor/rules
curl -fsSL https://theuiindex.com/design-context.mdc -o .cursor/rules/the-ui-index.mdc
```

### VS Code / Copilot / Windsurf / Antigravity

Point your MCP client to Streamable HTTP `https://theuiindex.com/mcp` (no authentication required for public tools). For `AGENTS.md` or `CLAUDE.md`, append the rules file:

```bash
curl -fsSL https://theuiindex.com/design-context.md
```

## Available Tools

### Public (no key required)
- `get_design_brief`: What pages of a given type contain, in what order and at what sizes, counted on live sites across all sectors, with real examples.
- `get_screen`: First-view screenshot and measured height, typefaces, colours, and layout for one screen.
- `search_screens`: Plain-language search across 17,684 live website screens (5 results/call).
- `check_design`: Checks your sizes, section order, and colour contrast against the brief's middle half. Values are never stored.
- `get_design_context`: Compares measured properties across 1 to 3 chosen screens.
- `list_screen_types`: Lists screen types, sectors, and UI states with screen counts.

### Free API Key (`https://theuiindex.com/account?from=github`)
- Sector-specific briefs (2/week) and sector checks (3/week), 10 search results/call.
- `list_boards` and `get_board`: Read your curated boards, groups, and notes from `theuiindex.com`.

### Pro API Key (`https://theuiindex.com/pro`)
- Unlimited sector briefs and checks, 24 search results/call.
- `list_blueprints` and `get_blueprint`: Full raw counts behind each brief.
- `get_tokens`: Starting scale and spacing tokens as DTCG JSON, Tailwind preset, or shadcn/ui CSS variables.
- `get_screen_tokens`: Measured tokens of a single screen (CSS variables, Tailwind v4, Figma DTCG JSON, or React).
- `get_copy_patterns`: Counted UI copy wordings from live sites for any action or component.

## Scope & Limits

- Covers public desktop and mobile web pages only (no native iOS/Android apps, no behind-login dashboards, no bank login pages).
- A count reports what is usual on live websites, not what converts. In our 23 December 2026 blind test of 6 pages with a brief against 6 with no context, results were 2 wins, 2 ties, and 2 losses.

## Links

- Live MCP playground & docs: https://theuiindex.com/mcp
- Design briefs: https://theuiindex.com/briefs
- Live browser design checker: https://theuiindex.com/tools/design-check
- Raw public brief JSON: https://theuiindex.com/data/briefs/index.json
