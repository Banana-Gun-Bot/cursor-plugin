---
name: bananagun-portfolio-review
description: Use when the user asks about their Banana Gun positions, balances, P&L, open orders, recent activity or failed trades, or wants a daily or weekly review.
---

# Portfolio review

This skill only reads. Do not trade, cancel, redeem or move funds during a review.
Use each server that is signed in. If one is not, review the other and say what is missing.

## Collect

| | Predict | Pro |
|---|---|---|
| Wallets and cash | `list_predict_wallets` | `list_pro_wallets`, `list_pro_balances` |
| Positions | `list_predict_positions`, `list_predict_combo_positions` | `list_pro_positions` |
| History | `list_predict_activity` | `list_pro_trades` |
| Open orders | `list_predict_orders`, `list_predict_exit_orders` | `list_pro_limit_orders`, `list_pro_dca_orders`, `list_pro_snipes` |
| Runs on its own | `list_predict_copy_trades` | `list_pro_copy_trades`, `list_pro_strategies` |
| Events and failures | `list_predict_notifications` | `list_pro_notifications` |

- Always pass `since_at` to the notification tools: 24 hours ago for a daily review, 7 days ago for a weekly one. Never call the notification cursor update tools here, because an alerts routine can depend on that cursor.
- Read every page while `next_cursor` is set.
- If `unavailable_chains` or `degraded` is set, say that the data is incomplete. Do not treat missing data as zero.

## Report

1. **Needs action:** failed trades, failed exits, positions to redeem, and markets or orders that end within 24 hours.
2. **Total:** cash, position value and P&L. Keep Predict and Pro separate, then add them.
3. **Positions:** largest first, with cost, value and change.
4. **Still running:** limit orders, DCA, snipes, copy trades and strategies, with their limits and end dates.

Include fees and gas in P&L when the tools return them. If they do not, say that they are missing.

For a weekly review, add the best and worst trade, and say honestly if the sample is too small to show skill. End with 3 suggestions at most, and wait for the user.

For a closed winning position, you can offer an image to share with `get_predict_pnl_card` or `get_pro_pnl_card`. Never post it for the user.
