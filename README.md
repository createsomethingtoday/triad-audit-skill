# Triad Audit Skill

A Claude Code skill for systematic code reduction using the Subtractive Triad framework.

## What's Included

- **SKILL.md** — Instructions for Claude Code to run systematic audits
- **TEMPLATE.md** — Blank audit report template

## Quick Install

```bash
# Copy to your project's Claude skills directory
mkdir -p .claude/skills
cp -r . .claude/skills/triad-audit
```

Or clone directly:

```bash
git clone https://github.com/createsomethingtoday/triad-audit-skill .claude/skills/triad-audit
```

## Usage

Ask Claude:

```
Run a Subtractive Triad audit on src/
```

Or for a specific focus:

```
Apply the Subtractive Triad to src/components/
Focus on: unused exports and dead code
```

## The Framework

The Subtractive Triad applies three levels of scrutiny:

1. **DRY (Implementation)** — "Have I built this before?" → Unify
2. **Rams (Artifact)** — "Does this earn its existence?" → Remove  
3. **Heidegger (System)** — "Does this serve the whole?" → Reconnect

## Case Study

This framework reduced 155 scripts to 13 (92% reduction) in a production system.

Read the full case study: [Kickstand Triad Audit](https://createsomething.io/papers/kickstand-triad-audit)

## License

MIT — Use freely.

---

*From [CREATE SOMETHING](https://createsomething.agency) — The canon for "less, but better."*
