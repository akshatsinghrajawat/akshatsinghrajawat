<a href="https://github.com/akshatsinghrajawat/search-bounds-verified">
  <img src="assets/banner.svg" width="100%" alt="Bayesian search under a noisy oracle" />
</a>

## Akshat Singh Rajawat

B.Tech CSE @ MITS Gwalior ('30) · IOQM qualifier · [Codeforces](https://codeforces.com/profile/Riyal_human)

I care about why a solution works — and why the obvious approach fails — more than getting to a working answer fast.

Most of my work is in C++ and Rust. I'm particularly interested in database internals, parallel computing and low-latency systems.

## Open source

**Merged contributions**

- **ClickHouse** — Reused Iceberg manifest pruners across manifests with matching partition and schema inputs. [#133243](https://github.com/ClickHouse/ClickHouse/pull/133243)
- **Aeron** — Fixed a case where a follower could wait indefinitely after losing its leader during replay, and corrected a page-boundary check on empty fragments. [#2272](https://github.com/aeron-io/aeron/pull/2272) · [#2263](https://github.com/aeron-io/aeron/pull/2263)
- **Apache DataFusion** — Added a regression test for a query optimizer failure involving an outer reference in a correlated subquery's join condition. [#27881](https://github.com/apache/datafusion/pull/27881)
- **QuantLib** — Replaced repeated historical fixing lookups with a single forward traversal in overnight coupon pricers. [#3064](https://github.com/lballabio/QuantLib/pull/3064)
- **MariaDB** — Fixed stale index hint state that could change the execution plan of a prepared statement between executions. [#6547](https://github.com/MariaDB/server/pull/6547)
- **HPX (CCCL)** — Fixed tests that called `thrust::reduce` instead of `thrust::transform_reduce`, leaving the latter untested. [#50](https://github.com/TheHPXProject/cccl/pull/50)

**Other patches**

- **MariaDB** — Incorrect results from lossy index lookups and composite key access, and stale covering key state across prepared statement executions. [#6496](https://github.com/MariaDB/server/pull/6496) · [#6302](https://github.com/MariaDB/server/pull/6302) · [#6507](https://github.com/MariaDB/server/pull/6507)
- **Apache DataFusion** — Reducing redundant evaluation retries in nested `AND`/`OR` expressions. [#28522](https://github.com/apache/datafusion/pull/28522)
- **HPX** — SIMD support for `hpx::iota`. [#8719](https://github.com/TheHPXProject/hpx/pull/8719)
- **Seastar** — Preventing a transmit queue stall when a packet requires more descriptors than the entire virtio ring can hold. [#4022](https://github.com/scylladb/seastar/pull/4022)

[All pull requests](https://github.com/pulls?q=is%3Apr+author%3Aakshatsinghrajawat) · [Merged](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aakshatsinghrajawat)

## Projects

[limit-order-matching-engine](https://github.com/akshatsinghrajawat/limit-order-matching-engine) · C++17

A price-time priority matching engine with byte-exact deterministic replay and zero hot-path heap allocations after warm-up. I wrote the specification before the implementation and checked it against an independent reference model, exhaustive search and 181 hand-written mutations.

[search-bounds-verified](https://github.com/akshatsinghrajawat/search-bounds-verified) · C++

How close do search algorithms actually get to their information-theoretic bounds? I explored this under uniform and skewed distributions, and with an oracle that sometimes lies. The README documents nine bugs I found along the way.

## Currently building

[itch-feed-handler](https://github.com/akshatsinghrajawat/itch-feed-handler) · C++

A Nasdaq TotalView-ITCH 5.0 decoder and multi-symbol order book builder. The decoder handles all 23 message types, with tests on synthetic data. Validation against a real trading day is still pending.

## Contact

[akshatsingh28200@gmail.com](mailto:akshatsingh28200@gmail.com)










