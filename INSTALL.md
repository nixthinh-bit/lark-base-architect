# Install — lark-base-architect

## 1. Prerequisites
- **Claude Code** (CLI, desktop, or IDE).
- **lark-cli**, installed and authenticated with a **user** identity. If you have never set this
  up, run the **lark-cli-setup** skill first — it walks you through app init + OAuth login + token
  auto-refresh.

Verify auth:
```bash
lark-cli auth status
# expect identities.user.tokenStatus == "valid"
```

## 2. Install the skill
As a personal skill:
```bash
git clone https://github.com/nixthinh-bit/lark-base-architect.git \
  ~/.claude/skills/lark-base-architect
```
Or copy the folder into `~/.claude/skills/` (personal) or a plugin's `skills/` directory.

## 3. Use it
In Claude Code:
```
/lark-base-architect
```
The skill will:
1. Run a preflight check.
2. Give you `references/requirement-template.md` to fill (in your language).
3. Design the Base and show you a plan + ERD to **confirm**.
4. Build the Base + views + dashboard via lark-cli after you approve.
5. Publish a Lark Doc with the ERD and usage guide.

## Troubleshooting
- **"not logged in" / tokenStatus not valid** → run **lark-cli-setup** to (re)authenticate.
- **`lark-cli: command not found`** → ensure it's on `PATH` (the skill also checks `~/bin/lark-cli`).
- **link/lookup/formula field errors** → these depend on other tables/fields existing; the skill
  builds in order (tables → links → lookups/formulas). Read `references/schema-conventions.md`.
- **dashboard block errors** → `data_config` must use real table/field **names** and follow the
  `dashboard-block-data-config.md` SSOT shipped with the `lark-base` skill.
