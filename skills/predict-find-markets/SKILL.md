---
name: predict-find-markets
description: Use when the user looks for prediction markets, asks for ideas or odds on an event, or wants a market checked before a trade, including its resolution rules.
---

# Find and check prediction markets

## Find

- Topic: `list_predict_markets` with `q`, or `tag` to browse.
- One event with all its markets: `get_predict_event`.
- Sports: `list_predict_sports_leagues`, then `list_predict_sports_games`.
- Ideas for this user: `list_predict_recommendations`. Explain each with its `top_reason`.

Prices are 0 to 1. A price of 0.62 is about a 62% chance.

## Read the rules first

Call `get_predict_market` before you suggest or trade a market. The title can mislead; the description decides the result. Check:

- the resolution source, and what happens if it is late or disagrees with the news
- the deadline and its time zone
- words that decide the result: "by" or "on", "announced" or "happened", thresholds, ties, overtime, postponed events
- ways to resolve early or on a technicality
- for crypto up or down markets: the window, the time to close and the price to beat

Tell the user only what needs attention, in one or two lines.

## Check the price

- `get_predict_order_book`: spread and depth at the user's size.
- `list_predict_price_points`: how the price moved.
- `list_predict_event_news`: recent posts about the event.
- `list_predict_market_trades` with `min_usd`, and `list_predict_market_holders`: large trades and holders.
- `get_predict_fed_rates`: for Fed markets.

## Present a pick

Give the question, the price, the end date, the depth at the user's size and any rule risk. If you think the price is wrong, give your estimate, the gap and one dated source. The gap must be larger than the spread and fees. If nothing qualifies, say so.

A pick is an idea. Trade it only after the user says yes, with the `predict-trade` skill.
Link to a market with a link that a tool returned. Do not build the URL by guessing.
