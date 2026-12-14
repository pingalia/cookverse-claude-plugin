---
name: plan-my-week
description: Plan a week of meals with CookVerse, using the user's saved recipes first, then make the grocery list. Use when the user asks to plan their meals or dinners for the week or a few days, wants quick weeknights or more of a cuisine, or asks for the shopping list for their plan.
---

# Plan my week with CookVerse

Plan only when the user asks. A plan is saved to Plan history in the CookVerse app and uses one Pepper
credit, like the app's Plan a Week.

## 1. Ask only what's missing

How many days (default 7), which meals (default dinner), how many people (default 2), and anything to
avoid this week. Pass their own words, such as "quick weeknights, more fish", as `brief`. Don't ask
about allergies: CookVerse checks every dish against the diets and allergies saved in their preferences.

## 2. Make the plan

Call `plan_my_week` with `days`, `meals`, `servings`, `brief` and `avoid`. Keep `use_saved_recipes` and
`allow_new_dishes` on unless they say otherwise.

Show it day by day:
- the dish and its side
- which dishes come from their own cookbook (with creator credit)
- prep reminders for anything that needs starting ahead
- any saved recipes that were skipped, and why (usually a saved allergy or diet)

If it fails with `out_of_pepper_credits`, tell them when their credits reset. Never mention prices, plans
or upgrades.

## 3. Grocery list

Offer it, or make it straight away if they asked: call `make_my_grocery_list` with the plan's `plan_id`.
This costs no Pepper credits.

- Show it grouped by aisle.
- Items marked `likely_staple` (salt, oil, sugar) may already be in their kitchen: say so rather than
  dropping them.
- Remind them to add the `sides` listed without quantities (rice, naan, salad).
- If they want to order, use the `send-to-kroger` skill. CookVerse never places orders or sees prices.
