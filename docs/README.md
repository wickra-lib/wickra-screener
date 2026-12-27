# Documentation

Everything a `ScanSpec` can say, and what the report says back. If you have not scanned
anything yet, begin at [screener.wickra.org](https://screener.wickra.org).

| Page | What it answers |
|------|-----------------|
| [CONDITIONS.md](CONDITIONS.md) | The shape of a `ScanSpec`: expressions, conditions, ranking, limits |
| [INDICATORS.md](INDICATORS.md) | Naming an indicator, its parameters, its warmup, and which side feed it needs |
| [CROSS_SECTION.md](CROSS_SECTION.md) | Rank, percentile and z-score across the universe; breadth; the market panel the screener assembles |
| [FEEDS.md](FEEDS.md) | The side feeds: which indicator needs what, the batch and per-bar shapes, and the panel the screener builds itself |
| [STREAMING.md](STREAMING.md) | Batch against streaming, and where the two are identical |
| [Cookbook.md](Cookbook.md) | Worked screens |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The internals: how a scan is folded and evaluated |

An indicator is named in a condition and explained elsewhere, at
[docs.wickra.org](https://docs.wickra.org/Indicators-Overview). Which crate does what is
said in [`../ARCHITECTURE.md`](../ARCHITECTURE.md).

## Editing the docs

People save their screens as files, so a field of a condition may gain a meaning but never
lose one. Whoever adds a field describes it in `CONDITIONS.md`, with a spec for it in
[`../golden/`](../golden/README.md), in the same pull request. The website is edited in
[wickra-screener-site](https://github.com/wickra-lib/wickra-screener-site).
