---
name: send-to-kroger
description: Send a CookVerse grocery list to the user's own Kroger cart. Use only when the user asks to send, add or order their CookVerse grocery list at Kroger or a Kroger-family store (Ralphs, Fred Meyer, King Soopers, Harris Teeter and others).
---

# Send my grocery list to Kroger

This puts real products in the user's own Kroger cart, so confirm before sending. Nothing is bought:
the user checks out on Kroger, where prices and payment happen.

## 1. Get the list right first

1. If you don't have the list yet, call `make_my_grocery_list` with the `plan_id` or `recipe_ids`.
2. Ask which `pantry_check` items (salt, pepper, oil and so on) they need to buy. Only those go in
   `add_pantry_items`. Never add something they say they already have; if unsure, leave it out.
3. Show the list you're about to send, and ask them to confirm. Anything they don't want goes in
   `skip_items`.

## 2. Send it

Only after a clear yes, call `send_my_list_to_kroger` with the same `plan_id` or `recipe_ids`, `servings`
if they changed it, `add_pantry_items` and `skip_items`.

- **`connect_kroger`:** give them `connect_url` to link their Kroger account, then call again when they
  say it's done.
- **`need_zip_code`:** ask for their ZIP code and call again with `zip_code`.
- **`added_to_cart`:** show the store, what was added (product, size and quantity), anything
  `not_found` (specialty items are often easier to find at an Indian, Asian or Latin grocer: say so), the
  estimated total clearly labelled as an estimate, and `cart_url`. Say prices and checkout happen on
  Kroger.

## Don't

- Don't send the list twice; each call adds to the cart again.
- Don't claim prices or availability beyond what the tool returned.
