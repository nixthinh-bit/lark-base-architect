# Install — lark-base-architect

## 1. Prerequisites
- **Claude Code** (CLI, desktop, or IDE).
- **lark-cli**, installed and authenticated with a **user** identity.

**Never set up lark-cli before?** Send this one message to Claude Code — it installs the CLI, wires up
token auto-refresh, and walks you through the QR login:
```
Pull repo https://github.com/nixthinh-bit/lark-cli-onboarding giúp tôi, rồi kết nối lark-cli theo hướng dẫn trong đó.
```
(Or run the **lark-cli-setup** skill — it walks you through app init + OAuth login + token auto-refresh.)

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
2. Take your requirement — a filled `references/requirement-template.md`, a one-line description it
   interviews you from, or a **Lark Doc** you point it at (goal/KPI, department structure, recurring
   problems, current workflow).
3. Design the Base and show you a plan + ERD to **confirm** (it won't build until you approve).
4. Build the Base + views + dashboard via lark-cli after you approve.
5. Offer to seed **~20 sample records** so you can see it populated (only if you say yes).
6. Propose reminders/automations and — **after you approve** — build & switch on the ones you picked.
7. Publish a Lark Doc with the ERD, a usage guide, and how each automation works.

Don't need everything? Say so at the start ("only the Base, no dashboard/automations/doc"), or trim
it at either approval gate (step 3 or step 5).

## Troubleshooting
- **"not logged in" / tokenStatus not valid** → run **lark-cli-setup** to (re)authenticate.
- **`lark-cli: command not found`** → ensure it's on `PATH` (the skill also checks `~/bin/lark-cli`).
- **link/lookup/formula field errors** → these depend on other tables/fields existing; the skill
  builds in order (tables → links → lookups/formulas). Read `references/schema-conventions.md`.
- **dashboard block errors** → `data_config` must use real table/field **names** and follow the
  `dashboard-block-data-config.md` SSOT shipped with the `lark-base` skill.
