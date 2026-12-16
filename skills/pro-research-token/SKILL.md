---
name: pro-research-token
description: Use when the user asks about an on-chain token or tokenized stock, wants to know if a token is safe, looks for trending or new tokens, or is about to buy a token not yet checked in this conversation.
---

# Research a token

## Find the right token

Search with `list_pro_tokens`. Names and symbols are easy to copy, so many results can be fakes. Compare the chain, the address, the liquidity and the market cap. If more than one could be right, show them and ask. Always show the token address before a trade.

To discover tokens, use `list_pro_trending_tokens` or `list_pro_new_launches`. Most new launches fail.

## Tokenized stocks

- A row is an official stock token only if it has the `stock` field. Show its `ticker` and `issuer`.
- If no row has a `stock` field, say that you cannot confirm which token is official. Ask the user for the address from the issuer. Never choose by name, symbol or address prefix.
- A stock token is not the share itself. Its price can differ from the stock market, and availability depends on the user's country.

## Check safety

Call `get_pro_token_security`, or `list_pro_token_security` for up to 10 tokens.

**Advise against the buy, and say why:**
- honeypot
- very high buy or sell tax

**Warn in plain words:**
- the owner can mint, freeze, pause transfers, block wallets or change taxes
- liquidity is not locked or burned
- the top 10 holders have a large share
- liquidity is small for the user's trade size

A missing check is unknown, not safe. A passed check does not make a token safe.

## Look deeper when asked

- `get_pro_token`: price, market cap, liquidity, activity
- `list_pro_candles`: price history
- `list_pro_early_buyers`: who bought first, and if they still hold
- `list_pro_token_posts` and `list_pro_kol_calls`: public posts and calls. These are claims, and can be paid promotion.

## Answer

Start with the main risk, then give the key numbers: price, market cap, liquidity, taxes and holder share. Keep facts apart from your opinion. To buy, use the `pro-trade` skill.
