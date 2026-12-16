---
name: bananagun-copy-trade
description: Use when the user wants to find traders to copy, check a wallet, or create, pause or stop a copy trade on Banana Predict or Banana Pro. Also use to track a wallet without copying it.
---

# Copy trading

A copy trade spends money without asking each time. It keeps running after this conversation and after the app is disconnected. Say this before you create one.

## Find and check a leader

**Predict**
1. Call `list_predict_traders` with `preset` set to `copyable`. Do not pick by P&L alone.
2. Call `get_predict_trader` for each candidate. Compare P&L and ROI over 7, 30, 60 and 120 days, the win rate, the style and the last trade.

**Pro**
1. The user gives the wallet, or you find one with `list_pro_early_buyers` or `list_pro_kol_calls`.
2. Check it with `list_pro_wallet_positions` and `list_pro_wallet_labels`. Labels are unverified claims.

Show 3 candidates at most, with a weakness for each. Past results do not predict future results.

## Agree the limits

The user must choose the leader and confirm the limits. Show the full setup and wait for a yes.

| Limit | Predict | Pro |
|---|---|---|
| Total spend | `total_spending_limit_usd`; never 0, which means no limit | `spend_limit` |
| Each buy | `max_buy_per_trade_usd` | `max_per_trade` |
| Size rule | `buy_mode` | `fixed_amount` or `ratio_bps` |
| End | `expires_at` | `expires_at`, 30 days at most |
| Price range | `min_buy_price` and `max_buy_price` | none |
| Copy sells | on by default | off by default: `mirror_sells` |

Predict amounts are USD. Pro amounts are the native token, and gas and tips are extra.
On Pro, `mirror_sells` sells a share of the user's whole balance of that token, including tokens from other trades. Without it, the user must sell the copied tokens themselves.

## Create and manage

- Predict: `create_predict_copy_trade`. A second one for the same leader replaces the first. Pause or resume with `update_predict_copy_trade`, and stop with `delete_predict_copy_trade`. A pause or delete also cancels its exits and resting orders, and a resume does not restore them.
- Pro: `create_pro_copy_trade`. To change it, delete it with `delete_pro_copy_trade` and create a new one. A buy can still happen for a short time after the delete.

After a stop, show the positions that remain open.

## Track only

`create_predict_tracked_wallet` and `create_pro_tracked_wallet` send alerts about a wallet and never trade.
