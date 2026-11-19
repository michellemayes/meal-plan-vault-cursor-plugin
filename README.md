# The Meal Plan Vault for Cursor

Plan your household's meals from Cursor. This plugin connects Cursor's agent to [The Meal Plan Vault](https://www.mealplanvault.com): your recipes, weekly meal plan, meal preps, grocery lists and pantry, shared with everyone in your household.

## What's included

| Component | What it does |
|-----------|--------------|
| `mcp.json` | The Meal Plan Vault MCP server (`https://www.mealplanvault.com/mcp`), 43 tools, OAuth sign-in |
| `skills/meal-plan-vault` | Teaches the agent how to plan a week, build a grocery list, batch-cook and use up the pantry |

## Install

1. In Cursor, open **Settings → Plugins**, search for **The Meal Plan Vault**, and choose **Add**.
2. Ask the agent something like "plan next week's dinners". Cursor opens a browser window to sign in; approve access and you're connected.

No API key is needed. If you don't have an account, signing in creates one with a free trial.

## Try it

- "Plan next week's dinners around what's already in the vault, and keep Tuesday meatless."
- "Turn next week's plan into a grocery list sorted by aisle."
- "Import this recipe and put it on Thursday: https://..."
- "What's about to expire, and what can I cook with it this week?"

## Test locally

```bash
git clone https://github.com/michellemayes/meal-plan-vault-cursor-plugin
mkdir -p ~/.cursor/plugins/local
cp -R meal-plan-vault-cursor-plugin ~/.cursor/plugins/local/meal-plan-vault
```

Restart Cursor. Copy rather than symlink: Cursor skips symlinks that point outside the plugins folder.

Validate the manifest with `node scripts/validate-template.mjs`.

## Links

- Setup for other assistants: https://www.mealplanvault.com/help/mcp
- Terms of Service: https://www.mealplanvault.com/terms
- Privacy Policy: https://www.mealplanvault.com/privacy
- Support and feedback: https://mealplanvault.featurebase.app

## License

MIT
