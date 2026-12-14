---
name: find-in-my-cookbook
description: Find and cook from recipes the user saved in CookVerse. Use when the user asks about their own saved recipes, such as "what can I make with chicken and spinach", "my quick desserts", "that paneer reel I saved from Instagram", or wants the full ingredients and steps of a saved recipe, scaled to a number of servings.
---

# Find something in my CookVerse cookbook

Use this only for the user's own saved recipes. For general cooking questions, answer normally without
CookVerse.

## Steps

1. Call `search_my_cookbook` with what they said:
   - `query` for a dish, cuisine, creator or platform ("from instagram")
   - `ingredients` for what they have on hand; recipes using more of them rank first
   - `exclude_ingredients` for anything to leave out
   - `max_total_minutes` for "quick" or "under 30 minutes"
   - `diet_tags` and `chapter` when they name them
2. Show the top matches as a short list: name, creator credit, total time if known, and the `app_link`.
   If nothing matches, say so and suggest loosening one filter.
3. When they pick one, call `get_my_recipe` with its `recipe_id`, and `servings` if they want it
   scaled. Show the ingredients with quantities, then the steps, the creator credit and the source link.

## Always

- Credit the creator every time you show a recipe.
- Diet tags only match tags the recipe or user set. Never present a recipe as allergen-safe; for an
  allergy, point out the ingredients to check.
- Offer next steps when they fit: plan it into the week (`plan-my-week`) or make a grocery list.
