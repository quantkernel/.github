# Quant Kernel (`Qκ`)

**Open-source building blocks for quantitative finance, market microstructure, and low-latency execution.**

Quant Kernel connects mathematical finance (pricing, risk sensitivities, and stochastic control) with careful systems engineering in C++ and Python.
The organization is at an early stage, so this page separates what exists today from what is planned.

### Available now

| Project | Domain | What it is | Status | License |
| :--- | :--- | :--- | :--- | :--- |
| **[`ismet`](https://github.com/quantkernel/ismet)** | Market data and order safety | Typed, async Python interface to market data, trading calendars, reference data, and orders, with pre-trade risk checks, a kill switch, and reconciliation | Alpha. Never used with a real broker's order entry | MIT |
| **[`trishul`](https://github.com/shreejitverma/trishul-ultra-hft-project)** | Market microstructure | C++20 decoder for a subset of ITCH 5.0-style messages, L2 limit order book, matching engine simulator, and pre-trade risk checks, with prototype Verilog RTL for decoding, top-of-book, strategy, risk, and order encoding | Research. Synthetic data and a simulated FPGA driver | None yet |

### Planned

Nothing is published for these yet.

| Project | Domain | Scope |
| :--- | :--- | :--- |
| `frtb-kernel` | Market risk | Expected shortfall, sensitivities-based method aggregation, and default risk charge |
| `qk-bench` | Performance measurement | Reproducible latency histograms and throughput benchmarks |

### Engineering principles

These are the standards new libraries are built to.

* **Deterministic hot paths:** No heap allocation, lock-free queues, and cache-aligned data on critical execution paths.
* **Efficient language interop:** Numerical kernels in C++, used from Python without needless copies.
* **Numerical rigor:** Exact decimal or fixed-point arithmetic for prices and order book state, and pricing kernels validated against independent references.
* **Evidence for every claim:** A performance figure is published with the benchmark, hardware, and data that produced it.

### Licensing

New Quant Kernel libraries will be released under the Apache License 2.0, which includes an explicit patent grant.
Each existing project keeps the license shown above.

This software is for research and engineering. It is not investment advice.
