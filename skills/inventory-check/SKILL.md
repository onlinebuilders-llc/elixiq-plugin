---
name: inventory-check
description: Compare the user's own ElixIQ inventory with current trade prices and show which items are priced above or below the market. Use when the user asks to review their stock, find overpriced or underpriced watches, or decide what to reprice.
---

# Inventory check

Goal: a short table that shows which items deserve a second look, with the most important ones first. Needs a connected ElixIQ account.

## Steps

1. **Read the inventory** with `list_my_inventory` (`status: available`, `limit: 100`). If `total` is higher than `shown`, continue with `offset`.
2. **Collect the distinct references.** Leave out items without a reference or price and list them separately at the end. Bags have no reference and are not covered by the price tools.
3. **Look up each reference once** with `get_price_range`, or with `get_reference_price` if that tool is not available. Neither counts towards the searches of the account. With more than 40 references, ask the user where to start; the server allows 60 calls per minute.
4. **Compare in US dollars.** Convert other currencies and name the rate once.

## What to flag

| Situation | Note |
|---|---|
| More than 10% above the median | may sell slowly |
| Below the lower end of the range | possibly too cheap, or a typo in the price |
| Fewer than ten offers | figure is weak, no recommendation |
| No price range found | not enough offers |

Take condition, year and full set into account before you suggest anything: a new full set may well cost more than the median.

## Answer

Start with one sentence, for example: "3 of 18 watches are clearly above the market." Then a table with item, own price, median, difference in percent and number of offers, sorted by the size of the difference. Items within 10% of the median only get a count.

These are asking prices, not sold prices. The plugin cannot change prices; the user edits them at https://www.elixiq.io/dashboard/inventory
