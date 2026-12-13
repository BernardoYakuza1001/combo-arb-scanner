# MEXC carry — ORDER TICKET for $1,000 (2026-12-13 23:55 UTC)

You place these orders yourself in the MEXC app. Spot and futures are separate accounts:
put about $500 in Spot and $500 in Futures (USDT-M).
Futures settings for every coin: **Isolated margin, 1x leverage, Short**.

## Do today

- **CLOSE JCT_USDT**: sell ALL your spot JCT and close ALL of the JCT_USDT short (reason: rotation)
- **CLOSE AGT_USDT**: sell ALL your spot AGT and close ALL of the AGT_USDT short (reason: rotation)
- **OPEN BULLA_USDT**: Spot BUY 26,880.0000 BULLA with a limit at most 0.00623063 USDT  |  Futures SHORT 2,688 contracts (26,880.0000 BULLA), limit at least 0.00616502
- **OPEN FIGHT_USDT**: Spot BUY 4,420.0000 FIGHT with a limit at most 0.0378523 USDT  |  Futures SHORT 442 contracts (4,420.0000 FIGHT), limit at least 0.0375473

## What you should be holding

Starting fresh? Open exactly this table (spot buy + futures short per coin), at the current market.

| Coin | Spot qty | Short contracts | Margin | Mark (spot / perp) |
|---|---|---|---|---|
| BROCCOLIF3B | 34,560.0000 | 3,456 | $167 | 0.00393833 / 0.003967 |
| BULLA | 26,880.0000 | 2,688 | $167 | 0.00618 / 0.006198 |
| FIGHT | 4,420.0000 | 442 | $167 | 0.0375421 / 0.03774 |

## Safety rules (check daily)
- Close a coin if the ticket says so (its 7-day funding turned negative).
- Close EVERYTHING if total equity is down 5% from what you started with.
- If a short is ever near liquidation (MEXC shows the price), add margin or close both legs.
- Never use leverage above 1x on the short.
