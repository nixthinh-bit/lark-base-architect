# lark-base-architect

A Claude Code skill that turns a **plain-language business requirement** into a **live Lark
(Feishu) Base** — with the tables, fields, and (the hard part) the **relationships** designed
correctly, reviewed by you before anything is built.

You write what your department does. The skill does the data modelling, shows you an **ERD to
confirm**, builds the Base + views + dashboard through `lark-cli`, and hands back **one Lark Doc**
containing the ERD and a usage guide.

## Why
Most requirement-gathering captures *pain points* but never the *data model* — especially how
tables relate (one-to-many? many-to-many? what's the join key?). That gap is where auto-generated
Bases go wrong. This skill forces those decisions out into a template and an ERD, so a human can
catch a wrong arrow in seconds instead of discovering it after the Base is built.

## Flow
```
requirement.md ─▶ extract entities/keys/relationships ─▶ PLAN + ERD ─▶ ✅ you confirm
      └─▶ refine/optimize ─▶ build Base+Views+Dashboard (lark-cli) ─▶ Lark Doc: ERD + usage guide
```

1. **You fill** `references/requirement-template.md` — no Base knowledge needed. Parts B & C
   (the "things" you manage and how they connect) drive the relationships.
2. **The skill designs** the schema and presents a plan + Mermaid ERD. **It stops for your approval.**
3. **You correct** anything; it optimizes and re-confirms.
4. **It builds** the Base via `lark-cli` in the correct order (tables → links → lookups/formulas →
   views → dashboard).
5. **It publishes** one Lark Doc with the ERD and a how-to-use guide.

## Requirements
- [Claude Code](https://claude.com/claude-code)
- `lark-cli` installed and authenticated (user identity). First time? Use the **lark-cli-setup**
  skill.

## Install
See [INSTALL.md](INSTALL.md). Short version:
```bash
git clone https://github.com/<you>/lark-base-architect.git \
  ~/.claude/skills/lark-base-architect
```
Then in Claude Code: `/lark-base-architect`.

## Layout
```
lark-base-architect/
├── SKILL.md                         # the 6-step flow Claude follows
├── references/
│   ├── requirement-template.md      # the .md you fill
│   ├── schema-conventions.md        # field types, link/lookup/formula, build order, ERD pattern
│   └── build-recipes.md             # verified lark-cli command patterns
├── scripts/
│   └── preflight.sh                 # auth/environment check
└── assets/
    └── example-requirement.md       # a worked example (retail, anonymized)
```

## Notes
- Reads/writes Lark **only** through `lark-cli` (never WebFetch — Lark URLs need auth).
- Destructive operations always ask first; the skill prefers additive changes.
- Anonymized by design: no real company/tenant/team names or tokens are published.

## License
MIT — see [LICENSE](LICENSE).
