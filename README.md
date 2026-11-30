### Quantitative trading · low-latency systems

Futures market data, order execution and market-making research. Tick-level correctness and
measured latency over pretty equity curves.

**What I work on**

- Market data & order routing: CTP, IB, exchange gateways, order-book building
- Execution & market making: queue position, maker/taker cost, inventory, adverse selection
- Tick storage & research: PostgreSQL / ClickHouse / TimescaleDB, low-latency C++ / Rust

**Selected work**

| Repo | What it does |
|---|---|
| [`HFT`](https://github.com/kangseung/HFT) | High-frequency market-making simulator: order-book ingest, execution simulator, benchmarks |
| [`LocalCTP`](https://github.com/kangseung/LocalCTP) | Self-hosted CTP-compatible futures trading stack (fork) |
| [`ssemdgw`](https://github.com/kangseung/ssemdgw) | SSE MDGW market-data gateway integration (fork) |

**Stack:** C++20, Rust, Python · PostgreSQL, ClickHouse, TimescaleDB · Linux

**Also:** [`termdock`](https://github.com/kangseung/termdock) — terminal tool for DeepSeek-driven coding.
