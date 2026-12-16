---
name: pro-trade
description: Use when the user wants to buy, sell or swap an on-chain token or tokenized stock with Banana Pro, or set a limit order, take profit, stop loss, trailing stop, DCA order or snipe.
---

# Trade on-chain tokens

Before a buy, check a new token with the `pro-research-token` skill.

## Choose the order

| The user wants | Tool |
|---|---|
| Buy or sell now | `create_pro_order` |
| Buy at a price, or sell at a target, stop or trailing stop | `create_pro_limit_order` |
| Split a buy or sell over time | `create_pro_dca_order` |
| Buy a token when it launches | `create_pro_snipe` |
| Set exits automatically after each buy | `create_pro_strategy`, then pass its `strategy_id` |

## Amounts

- A buy spends the native token, not USD. If the user gives USD, convert it with the native token price from `list_pro_chains` and show both amounts.
- A sell uses `amount_bps`, a share of the balance: 10000 is all, 5000 is half.
- Keep native token for gas. Never spend the whole balance on a buy.

## Swap now

1. Call `get_pro_quote`. Read `price_impact_bps` and `warning`.
2. Check `list_pro_presets`. The preset gives slippage, price impact and gas for each setting that you leave out, and its limits can be loose. If they are, pass tighter `slippage_bps` and `max_price_impact_bps`, and tell the user.
3. If the price impact is high, say so before you trade, and suggest a smaller size.
4. Call `create_pro_order`.
5. Confirm the result with `list_pro_positions` and the token.

On Solana the reply has no `tx_id`. The result arrives as a `swap` or `swap_failed` event in `list_pro_notifications`; pass `since_at`. Do not send the order again before that event. On every chain, check trades and positions after a timeout before you retry.

## Orders that run later

Limit, DCA, snipe and strategy orders keep running after this conversation, and after the app is disconnected. Tell the user that, with the total amount and the end time. Then say how to stop the order.

- **Limit:** expires after 30 days at most. A buy is stored even if the wallet cannot pay, and then fails when it fires. A trailing stop starts from the first price seen after it is stored, not from the buy price.
- **DCA:** state the total, the number of parts and the interval. Each part also pays gas. A failed part is not retried.
- **Snipe:** confirm the amount, the maximum taxes, the minimum liquidity and the expiry. Never set `degen_mode` unless the user asks for it and knows that it skips the safety checks. A `snipe_failed` event may not be final, so check `get_pro_snipe`.
- **Strategy:** it affects every order that uses it. Show the full setup before you create or change it.

Stop them with `delete_pro_limit_order`, `cancel_pro_dca_order`, `delete_pro_snipe` or `delete_pro_strategy`. Deleting a strategy does not cancel orders that it already made.

## Report

Give the token, the chain, the amount spent or received, the execution price and the transaction id when there is one. After a buy, offer a take profit and stop loss. Change a preset with `update_pro_preset` only when the user asks: it also changes their trades in the Banana Gun app.
