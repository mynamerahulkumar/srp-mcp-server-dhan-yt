# MCP Architecture

This document describes the MCP server layout in this repository, the tool surface exposed by each server, and the shared runtime dependencies used to talk to the DhanHQ APIs.

## System Overview

```mermaid
flowchart TB
    User[User or MCP Client]
    Inspector[MCP Inspector or MCP Host]

    subgraph Repo[Repository MCP Servers]
        Portfolio[portfolio_server.py\nFastMCP: DhanHQ Portfolio]
        OrderPlacement[order_placement_tool.py\nFastMCP: DhanHQ Order Placement]
        AfterMarket[after_market_order_tool.py\nFastMCP: DhanHQ After Market Order]
        SuperOrder[super-order.py\nFastMCP: DhanHQ Super Order]
        FundBalance[fund_balance_tool.py\nFastMCP: DhanHQ Fund Balance]
        Holdings[holdings_positions_tool.py\nFastMCP: DhanHQ Holdings & Positions]
        Margin[margin_calculator_tool.py\nFastMCP: DhanHQ Margin Calculator]
        OrderBook[order_book_tool.py\nFastMCP: DhanHQ Order Book]
    end

    Config[config.py\nClient ID, access token, API base URL]
    Stocks[stocks.json\nStock name to security ID mapping]
    Dhan[(DhanHQ REST API)]

    User --> Inspector
    Inspector --> Portfolio
    Inspector --> OrderPlacement
    Inspector --> AfterMarket
    Inspector --> SuperOrder
    Inspector --> FundBalance
    Inspector --> Holdings
    Inspector --> Margin
    Inspector --> OrderBook

    Portfolio --> Config
    OrderPlacement --> Config
    AfterMarket --> Config
    SuperOrder --> Config
    FundBalance --> Config
    Holdings --> Config
    Margin --> Config
    OrderBook --> Config

    OrderPlacement --> Stocks
    AfterMarket --> Stocks
    SuperOrder --> Stocks
    Margin --> Stocks

    Portfolio --> Dhan
    OrderPlacement --> Dhan
    AfterMarket --> Dhan
    SuperOrder --> Dhan
    FundBalance --> Dhan
    Holdings --> Dhan
    Margin --> Dhan
    OrderBook --> Dhan
```

## Shared Design

- Every runtime entrypoint creates its own `FastMCP(...)` instance and runs independently.
- Authentication and base URL are shared through `config.py`.
- Stock-symbol resolution is file-based for order-oriented tools and uses `stocks.json`.
- All business actions ultimately call DhanHQ REST endpoints with `requests`.
- Most servers expose only tools; `after_market_order_tool.py` also exposes one MCP resource for AMO help text.

## Server Inventory

| File | FastMCP Name | Primary Responsibility | Shared Inputs |
| --- | --- | --- | --- |
| `portfolio_server.py` | `DhanHQ Portfolio` | Holdings, positions, position conversion | `config.py` |
| `order_placement_tool.py` | `DhanHQ Order Placement` | Standard order placement and stock lookup | `config.py`, `stocks.json` |
| `after_market_order_tool.py` | `DhanHQ After Market Order` | AMO order placement and AMO help resource | `config.py`, `stocks.json` |
| `super-order.py` | `DhanHQ Super Order` | Bracket or super-order placement and management | `config.py`, `stocks.json` |
| `fund_balance_tool.py` | `DhanHQ Fund Balance` | Fund balance and low-level margin calculation | `config.py` |
| `holdings_positions_tool.py` | `DhanHQ Holdings & Positions` | Holdings, positions, position conversion with richer error handling | `config.py` |
| `margin_calculator_tool.py` | `DhanHQ Margin Calculator` | Margin estimation by stock name | `config.py`, `stocks.json` |
| `order_book_tool.py` | `DhanHQ Order Book` | Orders, trades, status lookup, cancellation | `config.py` |

## Detailed Component Diagram

```mermaid
flowchart LR
    subgraph Shared[Shared Files]
        CFG[config.py]
        STK[stocks.json]
    end

    subgraph PortfolioServer[portfolio_server.py]
        P1[get_holdings]
        P2[get_positions]
        P3[convert_position]
    end

    subgraph PlacementServer[order_placement_tool.py]
        O1[place_order]
        O2[list_available_stocks]
    end

    subgraph AfterMarketServer[after_market_order_tool.py]
        A1[place_after_market_order]
        A2[amo_help resource]
    end

    subgraph SuperOrderServer[super-order.py]
        S1[place_super_order]
        S2[list_super_orders]
        S3[cancel_super_order]
    end

    subgraph FundServer[fund_balance_tool.py]
        F1[check_fund_balance]
        F2[calculate_margin]
    end

    subgraph HoldingsServer[holdings_positions_tool.py]
        H1[get_holdings]
        H2[get_positions]
        H3[convert_position]
    end

    subgraph MarginServer[margin_calculator_tool.py]
        M1[calculate_margin_by_stock_name]
    end

    subgraph OrderBookServer[order_book_tool.py]
        B1[get_order_book]
        B2[get_order_status]
        B3[get_trade_book]
        B4[get_order_trades]
        B5[cancel_order]
    end

    P1 --> CFG
    P2 --> CFG
    P3 --> CFG

    O1 --> CFG
    O1 --> STK
    O2 --> STK

    A1 --> CFG
    A1 --> STK
    A2 --> A1

    S1 --> CFG
    S1 --> STK
    S2 --> CFG
    S3 --> CFG

    F1 --> CFG
    F2 --> CFG

    H1 --> CFG
    H2 --> CFG
    H3 --> CFG

    M1 --> CFG
    M1 --> STK

    B1 --> CFG
    B2 --> CFG
    B3 --> CFG
    B4 --> CFG
    B5 --> CFG
```

## Tool Surface By Server

### `portfolio_server.py`

- `get_holdings`: fetches `/holdings`
- `get_positions`: fetches `/positions`
- `convert_position`: posts to `/positions/convert`

This is the portfolio-focused entrypoint and is the main server currently used in the inspector examples.

### `order_placement_tool.py`

- `place_order`: resolves a stock name from `stocks.json`, then posts to `/orders`
- `list_available_stocks`: lists stock names and security IDs from `stocks.json`

This server depends on local symbol mapping before it can construct the Dhan order payload.

### `after_market_order_tool.py`

- `place_after_market_order`: validates AMO-specific inputs and posts to `/orders` with `afterMarketOrder=True`
- `amo_help`: exposes a resource at `dhan://amo/help`

This is the only file in the repo that currently exposes an MCP resource in addition to tools.

### `super-order.py`

- `place_super_order`: computes target and stop-loss values, then posts to `/super/orders`
- `list_super_orders`: fetches `/super/orders`
- `cancel_super_order`: deletes `/super/orders/{order_id}/{leg_name}`

This server contains the most order-strategy-specific logic in the repository.

### `fund_balance_tool.py`

- `check_fund_balance`: fetches `/fundlimit`
- `calculate_margin`: posts direct security-based requests to `/margincalculator`

This server is account-focused and uses raw security IDs instead of stock-name lookup.

### `holdings_positions_tool.py`

- `get_holdings`: fetches `/holdings`
- `get_positions`: fetches `/positions`
- `convert_position`: posts `/positions/convert`

This overlaps functionally with `portfolio_server.py`, but returns more structured success and error payloads.

### `margin_calculator_tool.py`

- `calculate_margin_by_stock_name`: resolves stock name from `stocks.json`, then posts to `/margincalculator`

This is the stock-name-oriented wrapper around the same margin API used more directly in `fund_balance_tool.py`.

### `order_book_tool.py`

- `get_order_book`: fetches `/orders`
- `get_order_status`: fetches `/orders/{order_id}`
- `get_trade_book`: fetches `/trades`
- `get_order_trades`: fetches `/trades/{order_id}`
- `cancel_order`: deletes `/orders/{order_id}`

This is the post-order lifecycle and trade-history server.

## External API Mapping

| MCP Tool | Dhan Endpoint | Method |
| --- | --- | --- |
| `place_order` | `/orders` | `POST` |
| `place_after_market_order` | `/orders` | `POST` |
| `get_order_book` | `/orders` | `GET` |
| `get_order_status` | `/orders/{order_id}` | `GET` |
| `cancel_order` | `/orders/{order_id}` | `DELETE` |
| `get_trade_book` | `/trades` | `GET` |
| `get_order_trades` | `/trades/{order_id}` | `GET` |
| `place_super_order` | `/super/orders` | `POST` |
| `list_super_orders` | `/super/orders` | `GET` |
| `cancel_super_order` | `/super/orders/{order_id}/{leg_name}` | `DELETE` |
| `get_holdings` | `/holdings` | `GET` |
| `get_positions` | `/positions` | `GET` |
| `convert_position` | `/positions/convert` | `POST` |
| `check_fund_balance` | `/fundlimit` | `GET` |
| `calculate_margin` | `/margincalculator` | `POST` |
| `calculate_margin_by_stock_name` | `/margincalculator` | `POST` |

## Runtime Notes

- To inspect a server in the MCP Inspector UI, run one file at a time with `mcp dev <file>.py`.
- `portfolio_server.py` and `holdings_positions_tool.py` overlap. The former is a smaller portfolio entrypoint, while the latter is a more explicit holdings and positions server.
- The order-centric tools repeat stock-lookup helpers locally rather than importing a shared utility module.
- `config.py` is a hard dependency for every server and is the single configuration bottleneck in the current design.

## Suggested Consolidation Opportunities

- Extract shared stock lookup into one module to remove repeated `load_stocks_data` and `find_stock_code` implementations.
- Extract a shared Dhan client wrapper for common headers, error handling, and request execution.
- Consolidate overlapping portfolio functionality between `portfolio_server.py` and `holdings_positions_tool.py` if a single public MCP surface is preferred.
- Move credentials from `config.py` to environment variables or a settings layer for safer deployment.