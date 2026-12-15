---
name: send-to-walmart
description: Turn a CookVerse grocery list into a Walmart add-to-cart link. Use only when the user asks to send, add or order their CookVerse grocery list at Walmart.
---

# Send my grocery list to Walmart

CookVerse matches the list to walmart.com products and returns one link. Opening it puts the items in
the user's own Walmart cart. Nothing is bought, and no Walmart account is linked to CookVerse: the
user reviews the cart and checks out on Walmart, where prices and payment happen.

## 1. Get the list right first

1. If you don't have the list yet, call `make_my_grocery_list` with the `plan_id` or `recipe_ids`.
2. Ask which `pantry_check` items (salt, pepper, oil and so on) they need to buy. Only those go in
   `add_pantry_items`. Never add something they say they already have; if unsure, leave it out.
3. Anything they don't want goes in `skip_items`.

## 2. Make the link

Call `send_my_list_to_walmart` with the same `plan_id` or `recipe_ids`, `servings` if they changed it,
`add_pantry_items` and `skip_items`.

- **`cart_link_ready`:** show what will go in the cart (product, size and quantity), anything
  `not_found` (specialty items are often easier to find at an Indian, Asian or Latin grocer: say so),
  the estimated total clearly labelled as an estimate, and `cart_url` as a link to open. Say prices and
  checkout happen on Walmart.
- **`affiliate_link`:** if it is ever `true`, say the link is an affiliate link and CookVerse may earn
  a commission. Today it is always `false`: CookVerse earns nothing from Walmart, Kroger or any store.
- **`nothing_matched`:** say none of the items could be matched, and offer the list as text instead.

## Don't

- Don't claim prices or availability beyond what the tool returned.
- Don't say the items are already in their cart: they are added when the user opens the link.
