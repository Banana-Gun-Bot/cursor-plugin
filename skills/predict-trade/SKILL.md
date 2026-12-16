---
name: predict-trade
description: Use when the user wants to buy, sell, cancel, set take profit or stop loss, redeem, or place a combo (parlay) on a prediction market with Banana Predict.
---

# Trade prediction markets

If you have not read this market's rules in this conversation, use `predict-find-markets` first.

## Before the order

You need the market, the outcome, the side and the size. Ask once if one is missing.

- Market buy: `amount` is USD. Market sell and every limit order: `amount` is shares.
- `outcome_index` starts at 1: 1 is Yes, 2 is No.
- For a market order, call `get_predict_quote` first. Act on its `warning`: raise the size for `below_min_buy`, and use a smaller size or a limit order for `exceeds_slippage` or `insufficient_depth`.

Then call `create_predict_order`.

## Market or limit

- **Market** fills now and pays the spread and taker fees. `fok` fills all or nothing. `fak` accepts a partial fill.
- **Limit** can wait on the book at a better price, but might not fill. It can fill at once if the price crosses the book, so call `get_predict_order_book` just before you place it.

If the user did not choose and a limit order would save a clear amount, say how much, and let them decide. If they said "now", use a market order.

## After the order

- Report the fill price, the shares and the real cost with `fee_usd`. Do not report the limit price as the fill price.
- Status `pending`: the venue delayed the order. Check `list_predict_positions` in a few seconds. Do not place it again.
- Timeout or unknown result: check `list_predict_orders` and `list_predict_positions` before any retry.
- Offer a take profit and stop loss after a buy.

## Take profit and stop loss

`create_predict_exit_order` adds one or both to a position. With both, one cancels the other. For a new `fok` or `fak` buy, you can pass `exit_orders` in the same call.
Change one with `update_predict_exit_order`, and cancel it with `delete_predict_exit_order`. A stop loss does not guarantee the exit price, mainly in a thin book.

## Cancel and redeem

- Get the order from `list_predict_orders`, call `cancel_predict_order`, then list again. The cancel is done only when the order is gone.
- Redeem winning shares of a resolved market with `create_predict_redemption`.

## Combos

1. Find legs with `list_predict_markets` and `combo_only` set to true. Use one outcome per market.
2. Call `get_predict_combo_quote`. Show the price, the fee and the maximum payout. All legs must win.
3. Call `create_predict_combo` with a `max_price` near the quote, or the user's own limit.

A combo can sell for far less than it cost. Show the sell quote and the entry price before a sale. If the status is `pending` or unknown, do not send it again; check `get_predict_combo_order`.
