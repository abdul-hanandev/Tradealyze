# Tradealyze — Real-Time C++ Trading Simulator

A browser-based trading simulator with a C++ order-matching engine, Crow and Asio networking, and WebSocket updates to a JavaScript trading dashboard. Built as a full-stack evolution of an object-oriented programming capstone.

**Scope:** Educational simulation using historical CSV market data, not a live brokerage or real-money trading platform.

## Engineering overview

- C++ order book and simulated buy/sell matching, including partial fills.
- Wallet balance tracking and spend validation.
- Historical CSV data ingestion and simulation timeframes.
- Bidirectional JSON communication over persistent WebSockets.
- Vanilla JavaScript dashboard displaying order-book depth, transactions and wallet state.

## Architecture

```mermaid
flowchart LR
    A[Historical CSV] --> B[CSVReader]
    B --> C[OrderBook]
    C <--> D[Wallet]
    E[Crow and Asio server] <--> C
    E <-->|WebSocket JSON| F[Browser dashboard]
```

| Component | Source | Responsibility |
| --- | --- | --- |
| Matching engine | `OrderBook.cpp`, `OrderBookEntry.cpp` | Order storage, comparisons and matching |
| Wallet | `Wallet.cpp` | Simulated balance management |
| Data ingestion | `CSVReader.cpp` | Historical market-data parsing |
| Networking | `Trading.cpp` | Crow WebSocket message routing |
| Browser UI | [templete/](./templete) | Trading terminal |
| Dataset | `RecordBook.csv`, `RecordBook_Clean.csv` | Simulation input |

## Technology stack

C++ · Crow · Standalone Asio · nlohmann/json · WebSockets · JavaScript · HTML · CSS

## Getting started

The documented build commands require a C++17 compiler and compatible threading/networking support. They have not been re-run in this documentation pass.

```bash
git clone https://github.com/abdul-hanandev/Tradealyze.git
cd Tradealyze
g++ -std=c++17 Trading.cpp MerkelMain.cpp OrderBook.cpp OrderBookEntry.cpp \
    Wallet.cpp CSVReader.cpp -I asio_include -DASIO_STANDALONE -pthread -o tradealyze
./tradealyze
```

For Windows with MinGW-w64, include the socket libraries (`-lws2_32 -lwsock32`) and use an appropriate executable name.

Keep `RecordBook.csv` in the runtime working directory. Open `templete/index.html` after starting the server. The documented WebSocket endpoint is `ws://localhost:9002`.

## Design and limitations

The project separates matching logic from network routing and uses WebSockets instead of periodic polling. The wallet represents simulated funds.

Latency, throughput, concurrency limits and memory safety have not been independently benchmarked or certified. Authentication, durable account history and deployment hardening are future work.

## Project walkthrough

[LinkedIn walkthrough](https://www.linkedin.com/feed/update/urn:li:activity:7473013960057708544/)

## Author

[Abdul Hanan](https://github.com/abdul-hanandev) — Software Engineer and Co-Founder & Technical Lead at [Hantalyze](https://hantalyze.com), pursuing BS Computer Science at the University of the Punjab.

[LinkedIn](https://www.linkedin.com/in/abdul-hanandev/) · [GitHub](https://github.com/abdul-hanandev) · [Hantalyze](https://hantalyze.com)
