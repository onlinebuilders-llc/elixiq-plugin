---
name: price-check
description: Judge the price of a luxury watch by its reference number, using trade offers from ElixIQ. Use when the user asks what a watch is worth, whether an offer is good, what to ask for a watch, or how the price of a reference has moved.
---

# Price check for one watch

Goal: tell the user where a price stands among current trade offers, and how solid that statement is.

## Steps

1. **Get the full reference.** `126610LN` and `126610LV` are different watches with different prices. If the user only gives a model name, ask for the reference, or name the likely ones and let them choose. Do not guess the suffix.
2. **Convert the price to US dollars** if it is in another currency, and say which rate you used. A plain `$` in a message from a Hong Kong seller usually means HKD.
3. **Look up the figures.**
   - With a connected account: `get_price_range` with `reference` and `price_usd`.
   - Without one, or if that tool is not available: `get_reference_price`.
4. **If the user wants examples**, use `search_watches`. It needs no sign-in and does not count. Use `search_live_listings` only if the user wants the very latest messages, because each new term counts towards their searches.

## How to read the result

- The median is the middle of all asking prices of the last 90 days. The range covers 80 percent of the offers.
- Fewer than about ten offers: say that the figure is weak.
- A price far below the range is a reason to ask questions (condition, box and papers, replaced parts, service), not proof of a good deal.
- The figures mix years, conditions and full or incomplete sets. A new full set belongs in the upper half, a worn watch without papers in the lower half.

## Answer

Lead with the result in one sentence, for example: "21,500 USD is 6% below the median of 22,900 USD, based on 412 offers." Then the range, the trend if you have it, one or two points to check, and the link from the tool.

Always say that these are asking prices, not sold prices. Do not call it an appraisal, and do not judge whether a watch is genuine.

If a tool reports that the searches of the account are used up, pass on the date it names and continue with the tools that do not count.
