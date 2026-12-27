<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — R

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for R. `install.packages("wickrascreener", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Factor screens without a panel data frame: rank a cross-section by momentum, keep the top
decile, require market breadth, and get the names with the values that put them there.

## Install

```r
install.packages("wickrascreener", repos = "https://wickra-lib.r-universe.dev")
```

It takes R 4.1 or later and, for one small C file, a compiler; that is Rtools on Windows.
The scanner of the same release is loaded from GitHub on the way.

### Building from this repository (contributors)

```bash
cargo build -p wickra-screener-c --release
export WKSCREEN_INC="$PWD/bindings/c/include" WKSCREEN_LIB="$PWD/target/release"   # yours, no download
export LD_LIBRARY_PATH="$WKSCREEN_LIB:$LD_LIBRARY_PATH"                            # PATH on Windows
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

```r
library(wickrascreener)

spec <- paste0(
  '{"universe":["AAA","BBB"],"condition":{"type":"cmp",',
  '"left":{"kind":"price","field":"close"},"op":"gt",',
  '"right":{"kind":"const","value":10.0}}}'
)

screener <- wkscreen_new(spec)
cmd <- paste0(
  '{"cmd":"scan","data":{',
  '"AAA":[{"time":1,"open":5,"high":5,"low":5,"close":5,"volume":1}],',
  '"BBB":[{"time":1,"open":15,"high":15,"low":15,"close":15,"volume":1}]}}'
)
cat(wkscreen_command(screener, cmd), "\n")  # {"matches":[{"symbol":"BBB",...}],"scanned":2}
cat(wkscreen_version(), "\n")
```

### API

`jsonlite::fromJSON` turns the report into a data frame of matches, `values` as columns. An R
error means that `wkscreen_new` was given no valid spec. Anything wrong after that is told
by `"ok":false` in the string. The commands are in
[STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

## Benchmark

About 5.3 ms in the core for a hundred symbols with twenty indicators
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://screener.wickra.org/api/r>
- **Example:** [`examples/r/scan.R`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/r/scan.R)
- **How a rank is computed:** [CROSS_SECTION.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/CROSS_SECTION.md#cross-section-metrics)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-screener/blob/main/SECURITY.md>.

## Disclaimer

Wickra Screener is analysis software: it computes indicator values and evaluates
conditions over historical and live market data. It is provided "as is", without
warranty of any kind, and is **not financial advice** — it places no orders.
Trading carries risk of loss; review the code and use at your own discretion.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-screener/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-screener/blob/main/LICENSE-MIT) at your option.
