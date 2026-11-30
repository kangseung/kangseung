### High-frequency trading systems · China futures & options

Most of my work is proprietary and not public: I build and run a trading stack end to end —
market data, pre-trade risk, order routing, execution — and spend the rest of the time on
market-making and microstructure research.

**What I work on** (private unless noted)

- Hot path: mmap shared memory (lock-free SPSC, measured p50 ~100 ns end to end), ZeroMQ
  ROUTER/DEALER transport, FlatBuffers on the wire, quill logging, no mutex or heap allocation
  in the hot path, CPU pinning / NUMA awareness
- Gateways: CTP futures trade and market data, Wind TDF, L2 tick feeds
- Execution and risk: TWAP executor, order splitting/dispatch, pre-trade risk engine
  (self-trade prevention, cancel/order rate limits, position limits) with keepalived VIP
  active/standby failover and in-flight order recovery from PostgreSQL
- Storage and ops: PostgreSQL + ClickHouse + Parquet/Arrow, PG→CH sync, supervisord deployment,
  Breakpad crash triage, SDK packaging with head pruning and isolated rebuild verification

**Public repos** — my own code, not forks

| Repo | What it does |
|---|---|
| [`HFT`](https://github.com/kangseung/HFT) | High-frequency market-making simulator: order-book ingest, execution simulator, benchmarks |
| [`SQL_POOL`](https://github.com/kangseung/SQL_POOL) | Connection pool for PostgreSQL and ClickHouse (C) |
| [`CTP_max_limit_order`](https://github.com/kangseung/CTP_max_limit_order) | CTP per-product position-limit lookup (Python) |
| [`IBtest`](https://github.com/kangseung/IBtest) | Interactive Brokers API experiments (C++) |

**Stack:** C++20, Python, SQL/Shell · PostgreSQL, ClickHouse, Parquet · CMake, Catch2, ZeroMQ, FlatBuffers
