# Triad Audit Skill

A Claude Code skill for systematic code reduction using the Subtractive Triad framework.

## What's Included

- **SKILL.md** — Claude Code skill with YAML frontmatter for automatic activation
- **TEMPLATE.md** — Blank audit report template

## Quick Install

```bash
# Clone to your project's skills directory
git clone https://github.com/createsomethingtoday/triad-audit-skill .claude/skills/triad-audit

# Or to your personal skills (available across all projects)
git clone https://github.com/createsomethingtoday/triad-audit-skill ~/.claude/skills/triad-audit
```

## Requirements

Install **Ground MCP** for automated duplicate/dead code detection:

```bash
npm install -g @createsomething/ground-mcp
```

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "ground": {
      "command": "ground-mcp"
    }
  }
}
```

## Usage

The skill activates automatically when you ask Claude to:

- "Run a triad audit on src/"
- "Audit this codebase for dead code"
- "Review this PR through the Subtractive Triad"
- "Does this code earn its existence?"

Or invoke directly:

```
/triad-audit
```

## The Framework

The Subtractive Triad applies three levels of scrutiny:

1. **DRY (Implementation)** — "Have I built this before?" → Unify
2. **Rams (Artifact)** — "Does this earn its existence?" → Remove  
3. **Heidegger (System)** — "Does this serve the whole?" → Reconnect

## Case Study

This framework reduced 155 scripts to 13 (92% reduction) in a production system.

Read the full case study: [Kickstand Triad Audit](https://createsomething.io/papers/kickstand-triad-audit)

## Links

- [Ground MCP on npm](https://www.npmjs.com/package/@createsomething/ground-mcp)
- [CREATE SOMETHING Agency](https://createsomething.agency)
- [Agent Skills Documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)

## License

MIT

---

*From [CREATE SOMETHING](https://createsomething.agency) — The canon for "less, but better."*
