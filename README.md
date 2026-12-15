# CookVerse for Claude

CookVerse is your personal cookbook: the recipes you save from Instagram, TikTok, YouTube, Pinterest,
Facebook, X and recipe websites, all in one place. This plugin brings your CookVerse cookbook into
Claude. It connects to the CookVerse server (`https://mcp.cookverse.ai/mcp`) and adds skills for the
things people do most.

## What you can do

| Skill | Ask Claude things like |
|---|---|
| `save-a-recipe` | "Save this to my CookVerse cookbook: (Instagram link)" · "Keep this recipe in my Weeknight chapter" |
| `find-in-my-cookbook` | "What can I make tonight with chicken and spinach?" · "Show me that paneer reel I saved, for 4 people" |
| `plan-my-week` | "Plan five quick dinners for two this week, more fish" · "Make the grocery list for it" |
| `send-to-kroger` | "Send my grocery list to my Kroger cart" |
| `send-to-walmart` | "Make a Walmart cart for this list" |

## Tools

- `search_my_cookbook` and `get_my_recipe`: find and open your saved recipes (read-only)
- `save_recipe_from_link`: save one recipe you asked for, from a link or pasted text
- `plan_my_week`: plan a week from your saved recipes first, checked against the diets and allergies in
  your CookVerse preferences; the plan is saved to Plan history in the app
- `make_my_grocery_list`: one list for a plan or chosen recipes, grouped by aisle (read-only)
- `send_my_list_to_kroger`: add the list to your own Kroger cart, only when you ask. Nothing is bought;
  you check out on Kroger.
- `send_my_list_to_walmart`: turn the list into one Walmart add-to-cart link, only when you ask. Opening
  it fills your own Walmart cart; you check out on Walmart.

## Getting started

1. Install the plugin, then connect CookVerse when Claude asks.
2. Sign in with your CookVerse account (Google, Apple, phone or email), or create one on the sign-in
   page, and allow Claude.
3. Recipes you save from Claude go into your CookVerse cookbook, and week plans go into Plan history
   in the CookVerse app.

More: https://cookverse.ai/assistants

## Safety and privacy

- Claude only saves a recipe, plans a week or sends a list to Kroger or Walmart when you ask.
- Every saved recipe keeps the creator's credit and a link back to the original post.
- Allergen and diet matches come from ingredient names and saved tags. They are not a guarantee; check
  labels for anyone with a severe allergy.
- You can disconnect Claude at any time from Claude's settings or from Connected assistants in the
  CookVerse app.
- Privacy policy: https://cookverse.ai/privacy

## Support

cookverse.support@foodtalesllc.com · https://cookverse.ai/support

## Store links and commissions

CookVerse does **not** earn a commission on anything you buy. It is not enrolled in any store's
affiliate program, and no result carries affiliate tracking.

- **Walmart:** the cart link uses Walmart's own add-to-cart address (`affil.walmart.com/cart/addToCart`),
  which is the address Walmart provides for adding items to a cart. It carries no CookVerse publisher
  ID or tracking, so CookVerse earns nothing from it.
- **Kroger:** items are added to your own Kroger cart through Kroger's API. No commission.
- CookVerse adds no promotions or sponsored products to results.

If this ever changes, the tool result will say so (`affiliate_link: true`), the assistant will tell you,
and this section will be updated before it happens.

## License

MIT. See [LICENSE](LICENSE).
