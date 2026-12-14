---
name: save-a-recipe
description: Save a recipe to the user's CookVerse cookbook from a link or pasted text. Use when the user shares an Instagram, TikTok, YouTube, Pinterest, Facebook or X post or a recipe web page and asks to save it, or pastes recipe text and asks to keep it in CookVerse.
---

# Save a recipe to CookVerse

Save only when the user asks to save a specific recipe. Never save on your own, and never save more than
the recipes they asked for.

## Steps

1. Call `save_recipe_from_link` with the `url` they shared. Add `chapter` if they named one (for example
   "Weeknight"), and `note` if they want their own note kept with it.
2. If they pasted recipe text instead of a link, pass it as `text`.
3. Handle the outcomes:
   - **Saved:** show the dish name, the creator credit (who made it and where it came from), a one-line
     summary, and the `app_link` so they can open it in CookVerse.
   - **`already_saved`:** say it's already in their cookbook and give the `app_link`. Don't save it again.
   - **`needs_dish_name`:** ask what the dish is, then call again with the same `url` and `dish_name`.
   - **`not_public` or `no_recipe_found`:** ask them to paste the recipe text (ingredients and steps),
     then call again with `text`.
   - **Out of Pepper credits:** tell them when their credits reset. Never mention prices, plans or upgrades.

## Always

- Credit the creator every time you show a saved recipe.
- Don't rewrite or embellish the recipe; show what was saved.
- Allergen and diet details come from ingredient names and saved tags. Never call a recipe guaranteed
  safe for an allergy.
