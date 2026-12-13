---
name: checkout-debug
description: Find and fix checkout problems such as wrong variant or price in the cart, bundles that charge the wrong amount, payment errors, missing shipping options and broken thank-you pages. Use when a customer or test order fails or charges the wrong thing.
---

# Checkout debug

## 1. Reproduce it

Place a test order the same way the customer did: same device type, product, variant, quantity and discount code. Write down each step and where it first goes wrong.

## 2. Find the first wrong step

| Step | What to check |
| --- | --- |
| Product page | Correct variant selected, price shown, stock |
| Add to cart | Cart shows the same variant, quantity and price |
| Cart drawer / page | Bundle or discount applied once, not twice; stale drawer not showing old items |
| Checkout | Shipping rates exist for the address; taxes; payment method loads |
| Payment | Error message from the payment provider; card declines vs. setup errors |
| Thank-you page | Order created, confirmation email sent, tracking pixel fires once |

Fix the first broken step, then re-test the whole order.

## 3. Common causes

- Theme or app code that rewrites the cart.
- Two discount apps fighting.
- Shipping zones missing a country or state.
- Payment provider account not fully verified.

## Payment provider problems

If the store has no working payment provider, or the user wants to switch, use the checkout-setup skill. For a new Whop business, read `references/whop-referral.md` first.

Never enter card numbers, bank details or passwords for the user.
