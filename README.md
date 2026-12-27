<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/built-on.svg)](https://github.com/wickra-lib/wickra)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codeql.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/release.svg)](https://github.com/wickra-lib/wickra-screener/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/crates.svg)](https://crates.io/crates/wickra-screener)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/pypi.svg)](https://pypi.org/project/wickra-screener/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/npm.svg)](https://www.npmjs.com/package/wickra-screener)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/nuget.svg)](https://www.nuget.org/packages/Wickra.Screener)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-screener)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-screener-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-screener)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/best-practices.svg)](https://www.bestpractices.dev/projects/18839)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/provenance.svg)](https://github.com/wickra-lib/wickra-screener/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/docs.svg)](https://screener.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/verified.svg)](golden/)
[![Live demo](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/live-demo.svg)](https://live.wickra.org)

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators.**

A first scan in your language is at **[screener.wickra.org](https://screener.wickra.org)**.
For the parameters of an indicator you want to screen by, open its page in the
[catalogue](https://docs.wickra.org/Indicators-Overview).

Wickra Screener is one data-driven core, [`wickra-screener-core`](crates/wickra-screener-core):
a serde **condition tree** (`ScanSpec`) is folded over each symbol's history with
the [Wickra](https://github.com/wickra-lib/wickra) indicator library — the 495
indicators the backtest registry resolves by name — evaluated at the latest bar, and scanned across the whole
universe in parallel (rayon) or sequentially (the WASM fallback) —
**byte-for-byte identical**.

Because conditions are **data, not code**, the exact same scan crosses the C ABI
and WASM unchanged. The core is exposed as a **JSON-over-C-ABI data API**
(`Screener::command`) in **Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and
R**, so a developer in any language runs the same screen.

- **Batch** — `scan_batch(universe, spec)` folds every symbol over its full history and evaluates at the last bar.
- **Streaming** — `feed(symbol, candle)` + `evaluate()`, O(1) per tick, for a live scan over the current state.
- **Cross-section & breadth** — rank, percentile, z-score and market-breadth conditions that see every symbol of a bar at once.

```rust
use wickra_screener_core::{scan_batch, ScanSpec, Screener};

// Batch: fold every symbol's full history, evaluate at the last bar.
let spec: ScanSpec = serde_json::from_str(spec_json)?;
let report = scan_batch(universe, &spec)?;

// Streaming: the same spec, O(1) per tick, evaluated against the current state.
let mut screener = Screener::new(spec_json)?;
screener.feed("BTCUSDT", &candle)?;
let report = screener.evaluate();
```

## Status

**0.3.3 — the current release.** Batch and streaming scans, cross-section, breadth and the
side feeds work in every language; `cargo install wickra-screener` installs the command
line tool. [ROADMAP.md](ROADMAP.md) has what is done, what is open and what is not planned.

## Documentation

- [Architecture](ARCHITECTURE.md) — how a condition tree is evaluated over a universe.
- Guides under [`docs/`](docs): [Conditions & ScanSpec](docs/CONDITIONS.md) · [Indicators](docs/INDICATORS.md) · [Cross-section & breadth](docs/CROSS_SECTION.md) · [Streaming vs batch](docs/STREAMING.md) · [Cookbook](docs/Cookbook.md) · [Internals](docs/ARCHITECTURE.md).

## Quickstart

```bash
# Scan a universe of CSV candle files against a spec, human-readable table:
cargo run -p wickra-screener -- --spec golden/specs/momentum.json --data golden/data

# Raw ScanReport JSON (the same bytes every binding returns):
cargo run -p wickra-screener -- --spec golden/specs/momentum.json --data golden/data --format json
```

```text
symbol  score        Roc(10)      Roc(10)#rank  Rsi(14)
sym-02  12.40992077  12.40992077  1             72.16446816
sym-01  11.19073895  11.19073895  2             86.16131761
sym-03  9.5107528    9.5107528    3             100

3 match(es), 6 scanned
```

Each `<SYMBOL>.csv` in the `--data` directory is one symbol's candle history. The
first row must be a header naming `timestamp`, `open`, `high`, `low`, `close` and
`volume`; the columns are matched by name, so their order does not matter and any
extra columns are ignored. A leading UTF-8 byte-order mark, which spreadsheet
exports add, is stripped. Or pass a JSON dataset on standard input with
`--stdin`. Built with the optional
`live` feature, `--live <venue>` pulls the spec's universe straight from one of
the ten exchanges the [wickra-exchange](https://github.com/wickra-lib/wickra-exchange)
facade supports — public market data only, no key sent and no order placed:

```bash
cargo run -p wickra-screener --features live -- --spec myscreen.json --live binance --interval 1h --bars 500
```

## ScanSpec / conditions

A scan is a JSON (or TOML) document: a `universe`, a `condition` tree, and an
optional `limit` and `rank`. Expressions (`kind`) are constants, price fields or
indicators; conditions (`type`) compare, cross, or aggregate them.

```json
{
  "universe": ["AAA", "BBB", "CCC"],
  "condition": {
    "type": "all",
    "conditions": [
      { "type": "cmp",
        "left":  { "kind": "indicator", "name": "Rsi", "params": [14] },
        "op":    "lt",
        "right": { "kind": "const", "value": 30.0 } },
      { "type": "cmp",
        "left":  { "kind": "indicator", "name": "Ema", "params": [7] },
        "op":    "crosses_above",
        "right": { "kind": "indicator", "name": "Ema", "params": [19] } }
    ]
  },
  "rank": { "by": { "kind": "indicator", "name": "Roc", "params": [10] }, "desc": true },
  "limit": 25
}
```

- **Expressions** (`kind`): `const`, `price` (`open`/`high`/`low`/`close`/…), `indicator` (a PascalCase Wickra indicator + params — `Rsi`, `Ema`, `Macd`, `BollingerBands`, …).
- **Conditions** (`type`): `cmp` (`gt`/`lt`/`crosses_above`/…), `cross_section`, `breadth`, and the boolean combinators `all` / `any` / `not`.

## Cross-section & breadth

Most screens look at one symbol at a time. Cross-section and breadth conditions
look at **every symbol of the same bar at once** — the thing a per-symbol loop
cannot express:

- **Cross-section** — `percentile_rank`, `z_score` and `rank` of a symbol's metric within the universe (e.g. "top-decile 10-bar momentum": `Roc(10)` ranked across all symbols).
- **Breadth** — a market-wide predicate ("more than 60% of the universe above its `Sma(200)`") usable as a gate on the individual matches.

Both are evaluated once per bar over the full cross-section and stay
byte-identical between the parallel and sequential scan paths.

## Use in any language

Write the screen once as JSON and share the file; whoever runs it gets your list, in any of
the ten languages. In Python:

```python
from wickra_screener import Screener
s = Screener('{"universe":["AAA","BBB"],"condition":{"type":"cmp",'
             '"left":{"kind":"price","field":"close"},"op":"gt",'
             '"right":{"kind":"const","value":10.0}}}')
report = s.command('{"cmd":"scan","data":{"AAA":[...],"BBB":[...]}}')  # JSON ScanReport
```

What to install and how to feed it live: [Python](bindings/python/README.md) ·
[Node.js](bindings/node/README.md) · [WebAssembly](bindings/wasm/README.md) ·
[Go](bindings/go/README.md) · [Java](bindings/java/README.md) ·
[C#](bindings/csharp/README.md) · [C and C++](bindings/c/README.md) ·
[R](bindings/r/README.md), and for Rust the crate `wickra-screener-core`.

## Project layout

```
crates/wickra-screener-core    the data-driven core (ScanSpec, Expr, Condition, scan_batch, streaming)
crates/screener-cli     the CLI (bin: wickra-screener)
crates/wickra-screener-bench   criterion benchmarks
bindings/{python,node,wasm,c,go,csharp,java,r}   the ten-language surface
golden/                 CSV + JSON universes, specs, and byte-exact expected reports
fuzz/                   cargo-fuzz targets (spec_parse, condition_eval, scan_batch, symbol_fold)
examples/               one runnable "scan a small universe" example per language
```

## Building everything from source

The Rust core, the CLI and the WASM package build from the workspace; each
binding has its own toolchain and builds on its own.

```bash
# Rust core, CLI, C ABI, WASM crate
cargo build --workspace --all-features
# ...and the CLI over the golden corpus, as a smoke run
cargo run -p wickra-screener -- --spec golden/specs/momentum.json --data golden/data

# The fuzz crate is a detached workspace (cargo-fuzz builds it with sanitizer
# flags on nightly), so --workspace does not reach it.
cargo check --manifest-path fuzz/Cargo.toml

# Python: an abi3 wheel via maturin
python -m venv .venv && . .venv/bin/activate
pip install maturin pytest
maturin develop --release -m bindings/python/Cargo.toml

# Node.js: a native addon via napi-rs
( cd bindings/node && npm ci && npm run build )

# WASM: a browser/bundler package via wasm-pack
wasm-pack build bindings/wasm --target bundler --out-dir pkg

# C ABI: the cdylib and staticlib every non-native binding links against
cargo build -p wickra-screener-c --release

# C / C++: the example harness, which is also the header smoke test
cmake -S examples/c -B examples/c/build && cmake --build examples/c/build

# C# · Go · Java · R link the C ABI above; each needs it built first
( cd bindings/csharp && dotnet build )
( cd bindings/go && go build ./... )
( cd bindings/java && mvn -q package )
R CMD INSTALL bindings/r
```

`--features live` on the workspace or the CLI adds the exchange-sourced universe;
it pulls the networking stack in, so it is off by default.

## Testing

```bash
# The core, in both scan configurations — they must agree byte for byte
cargo test --workspace --all-features
cargo test --workspace --no-default-features

cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo clippy --workspace --all-targets --no-default-features -- -D warnings
cargo fmt --all --check
cargo deny check

# Per binding
"$(pwd)/.venv/bin/python" -m pytest bindings/python/tests -q
( cd bindings/node && npm test )
( cd bindings/go && go test ./... )
( cd bindings/java && mvn -q test )
( cd bindings/csharp && dotnet test )
Rscript bindings/r/tests/run_tests.R
ctest --test-dir examples/c/build --output-on-failure

# Fuzzing (nightly)
cargo +nightly fuzz run spec_parse -- -max_total_time=30
```

The twelve specs in [`golden/`](golden/) are scanned by every binding, and each report has
to equal the stored one **byte for byte**. Regenerating the reports is
`cargo test -p wickra-screener-core --test golden -- --ignored`, and the diff is meant
to be read before it is committed.

## Requirements

- **Rust** ≥ 1.87 (workspace MSRV; the Node binding needs ≥ 1.88).
- Binding toolchains as needed: Node ≥ 22, Python ≥ 3.9, a C toolchain, .NET 8,
  JDK 22+, Go 1.23, R ≥ 4.1 — see each `bindings/<lang>/README.md`.

## Benchmarks

1 000 symbols and five indicators are scanned in about 12.7 ms, 10 000 in 126 ms; with
twenty indicators it takes four times as long. The method and the other sizes:
[BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

With `--live` the candles come through
[**wickra-exchange**](https://github.com/wickra-lib/wickra-exchange); the indicator names
are those of [**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest), where a
condition that found good symbols can be tried as an entry rule. Related questions have
their own tools:

- [**wickra-radar**](https://github.com/wickra-lib/wickra-radar) — not *which symbols are*
  but *which just became*: alerts on perpetuals when something changes.
- [**wickra-genome**](https://github.com/wickra-lib/wickra-genome) — for the symbols like
  one you know, when you cannot say what makes it special.

All repositories: [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Commits are signed and in English; open a PR against `main`.

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Report
vulnerabilities privately — never in a public issue.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Screener is analysis software: it computes indicator values and evaluates
conditions over historical and live market data. It is provided "as is", without
warranty of any kind, and is **not financial advice** — it places no orders.
Trading carries risk of loss; review the code and use at your own discretion.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-screener">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-screener/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-screener/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-screener star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/star-history.svg">
</p>
