# Project Idea: Market Making Algorithm for Emerging Crypto Pairs on Binance

**Status:** Planned  (development not yet started)

This project aims to develop a fully automated market-making algorithm designed to operate on **less liquid or emerging cryptocurrency trading pairs** on the Binance exchange. The primary objective is to provide consistent bid-ask liquidity while capturing small, frequent spreads through intelligent quoting and inventory management.

# Core Features (Planned)

- Live market data integration via the Binance API (WebSocket and REST)
- Dynamic bid/ask spread calculation based on volatility, depth, and trade frequency
- Inventory-aware quoting logic and position balancing
- Basic latency monitoring and fail-safe logic (e.g. pause on slippage/spike events)
- Modular structure for strategy experimentation and future reinforcement learning integration


