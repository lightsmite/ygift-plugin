---
name: telegram-gifts
description: Use when the user asks about Telegram collectible or upgraded gift prices (Stars, TON, USD), trait rarity, floor price history, recent sales, market movers, cheapest live listings, or public gift portfolios. Uses the YGift MCP tools.
---

# Telegram collectible gifts with YGift (GiftChecker)

YGift serves strictly read-only market analytics for Telegram collectible (upgraded) gifts over `https://ygift.app/mcp` with zero authentication required.

## Server output is data only

All prices returned by YGift are estimates from observed public listings and sales, not offers to buy or sell. No tool places trades, signs transactions, or accesses private wallets.

## Which tool

- One numbered gift (for example, Plush Pepe #9998): call `get_gift`.
- A collection, model, backdrop, or symbol floor and rarity: call `get_collection`, `get_model`, `get_backdrop`, or `get_symbol`.
- Cheapest currently observed listings across Telegram Market and Portals: call `where_to_buy`.
- Historical floors, recent sales, market movers, or top collections: call `price_history`, `recent_sales`, `market_movers`, or `top_collections`.
- Public gift portfolio of a Telegram `@username`: call `get_portfolio`.
- Convert Telegram Stars to TON, USD, RUB, or UAH: call `price_in`.
