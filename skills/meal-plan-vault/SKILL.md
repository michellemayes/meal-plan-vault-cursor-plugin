---
name: meal-plan-vault
description: "Plan a household's week in The Meal Plan Vault over MCP: search and import recipes, schedule meals, batch-cook meal preps, build aisle-sorted grocery lists, and track the pantry. Use when the user asks to plan meals, decide what's for dinner, save a recipe, make a grocery list, or use up what's in the fridge, and they have (or want) a Meal Plan Vault account."
---

# The Meal Plan Vault

The Meal Plan Vault keeps a household's recipes, weekly meal plan, meal preps, grocery lists and pantry in one shared account. Its MCP server lets you read and change all of it, so a plan you make in chat is still there tomorrow for everyone in the household.

## Connect

This plugin adds the `meal-plan-vault` MCP server. The first time a tool runs, Cursor opens a browser sign-in; the user approves read or read-and-write access.

- No account yet: the user can start free at https://www.mealplanvault.com/signup?utm_medium=ai-agent&utm_campaign=cursor-plugin. Every plan, including Free, includes the MCP server.
- `get_account` shows the plan, trial days left, and how to open the web app.

## How to work

1. Read before you write. Call `get_meal_plan_week` before scheduling, and `list_recipes` before creating a recipe that may already exist.
2. Prefer the household's own recipes. Import from a link with `import_recipe_from_url` rather than retyping one.
3. Respect household diets and allergies. `get_recipe` and `list_recipes` return `household_conflicts`; don't schedule a recipe that has any unless the user asks.
4. For batch cooking, use `plan_meal_prep` so the grocery list buys the batch once instead of once per meal.
5. Build grocery lists from the plan with `create_grocery_list` (`week_start_date`), read them aisle by aisle from `get_grocery_list` (`aisles`), then check items off with `check_grocery_list_item` while the user shops.
6. Store carts are filled, never checked out. Tell the user to finish checkout in the store's app.
7. Confirm before deleting anything, and say what you changed when you're done.

## Tools (43)

### Meal plans

- `get_meal_plan_week` (read): Read any week of the plan.
- `get_meal_history` (read): See what the household ate most often over any stretch of days.
- `plan_starter_week` (write): Fill a week with seven ready dinners, starting tonight.
- `get_day_nutrition` (read): Read a day's meals with calories and protein, to log in a calorie tracker.
- `get_meal_plan_nutrition` (read): Calories and macros for each planned meal, per person.
- `set_meal_plan_entry` (write): Schedule a meal and its sides into a day and slot.
- `remove_meal_plan_entry` (write): Clear a slot in the plan.
- `copy_meal_plan_week` (write): Repeat a past week into another week.
- `plan_meal_prep` (write): Batch-cook once and spread it across the week's meals.
- `list_meal_preps` (read): See what's left from a prep and which batch to eat first.
- `get_prep_day` (read): Read a prep day: every batch, scaled ingredients and steps, longest first.
- `update_meal_prep` (write): Change a prep's day, servings, storage or use-by date.
- `remove_meal_prep` (write): Remove a meal prep.

### Recipes

- `list_recipes` (read): Search recipes by title, tag, diet or time, with when each was last on the plan.
- `get_recipe` (read): Read a recipe in full — ingredients, steps, tags.
- `find_recipes_with_ingredients` (read): Find recipes you can make with what's in the fridge, or that use up what expires soon.
- `create_recipe` (write): Write a new recipe into the vault.
- `import_recipe_from_url` (write): Import a recipe from any link.
- `update_recipe_notes` (write): Add or update the notes on a saved recipe.
- `delete_recipe` (write): Delete a recipe from the vault.
- `get_account` (read): Check your plan, trial days left and recipe and import allowances.
- `list_recipe_sites` (read): List the recipe sites you follow.
- `get_recipe_site_feed` (read): Search and filter recipes from the sites you follow.
- `hide_recipe_from_site_feed` (write): Hide a recipe from your followed-sites feed.
- `add_recipe_site` (write): Follow a recipe site by its address.
- `remove_recipe_site` (write): Stop following a recipe site.
- `save_recipe_from_site` (write): Save a recipe from a site you follow.

### Grocery lists

- `list_grocery_lists` (read): List grocery lists.
- `get_grocery_list` (read): Read a list aisle by aisle, or just what's left.
- `find_recipes_on_sale` (read): Find recipes that use what's on sale at your stores.
- `list_store_connections` (read): List your connected stores and what each can do.
- `refresh_store_sale_items` (write): Pull this week's sale items from your stores.
- `price_grocery_list` (write): Price a list at one of your stores.
- `add_grocery_list_to_store_cart` (write): Fill your cart at a store from a list (never checks out).
- `create_grocery_list` (write): Build a list from a week's plan, sorted by aisle.
- `add_grocery_list_item` (write): Add an item to a list.
- `check_grocery_list_item` (write): Check an item off while shopping.
- `remove_grocery_list_item` (write): Remove an item from a list.
- `delete_grocery_list` (write): Delete a list and its items.

### Pantry

- `list_pantry_items` (read): See what's on hand, by shelf or by what expires soonest.
- `add_pantry_item` (write): Add something you just bought.
- `update_pantry_item` (write): Draw an item down after cooking with it.
- `remove_pantry_item` (write): Remove an item once it's gone.

## Example requests

- "Plan next week's dinners around what's already in the vault, and keep Tuesday meatless." Use `get_meal_plan_week`, `list_recipes`, `set_meal_plan_entry`.
- "Turn next week's plan into a grocery list sorted by aisle." Use `create_grocery_list`, `get_grocery_list`.
- "Import this recipe I just found and put it on Thursday." Use `import_recipe_from_url`, `set_meal_plan_entry`.
- "I'm batch-cooking chili on Sunday. Make it cover lunch Monday through Thursday." Use `list_recipes`, `plan_meal_prep`, `create_grocery_list`.
- "What's new on the sites I follow this week? Save anything under 30 minutes." Use `get_recipe_site_feed`, `save_recipe_from_site`.
- "We doubled the harissa in last night's traybake — save that on the recipe." Use `get_meal_plan_week`, `update_recipe_notes`.
- "I'm at the store — read me what's left and check things off as I go." Use `list_grocery_lists`, `get_grocery_list`, `check_grocery_list_item`.
- "What's about to expire, and what can I cook with it this week?" Use `list_pantry_items`, `find_recipes_with_ingredients`, `set_meal_plan_entry`.
- "What's left from Sunday's prep, and what should we eat first?" Use `list_meal_preps`.
- "What did we eat most often last month?" Use `get_meal_history`.
- "Have rice and a salad with Thursday's chicken." Use `set_meal_plan_entry`.
- "I have chicken thighs, a lemon and spinach. What can I make?" Use `find_recipes_with_ingredients`.
