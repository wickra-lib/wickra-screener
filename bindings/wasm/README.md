<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/npm.svg)](https://www.npmjs.com/package/wickra-screener-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — WASM

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for WASM. `npm install wickra-screener-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A screener page with no back end. The browser loads candles from an exchange's public API,
scans them, and keeps the visitor's conditions to itself. Symbols are scanned one by one
here, and the report is the same as from a server with many cores.

## Install

```bash
npm install wickra-screener-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/, to be started with await init()
```

## Quick start

```js
import { Screener, version } from "wickra-screener-wasm";

const spec = JSON.stringify({
  universe: ["AAA", "BBB"],
  condition: {
    type: "cmp",
    left: { kind: "price", field: "close" },
    op: "gt",
    right: { kind: "const", value: 10.0 },
  },
});

const screener = new Screener(spec);

const candle = (close) => ({
  time: 1, open: close, high: close, low: close, close, volume: 1.0,
});

const report = JSON.parse(screener.command(JSON.stringify({
  cmd: "scan",
  data: { AAA: [candle(5.0)], BBB: [candle(15.0)] },
})));

console.log(report.matches.map((m) => m.symbol)); // [ 'BBB' ]
console.log(version());
```

### API

When the visitor changes a condition, make a new `Screener` and `free()` the old one, or
send `set_spec`. A half-finished condition throws in the constructor; `command` reports with
`{ ok: false, error }`. For candles that arrive over a WebSocket see `feed` in
[STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

## Benchmark

Only the native build has been timed: about 1.34 ms for a hundred symbols and five
indicators, on all cores. For more than a few hundred symbols scan in a Web Worker
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://screener.wickra.org/api/wasm>
- **Matches with their reasons, in a table:** [`examples/wasm/scan.html`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/wasm/scan.html)
- **Names for the indicator menu:** [INDICATORS.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/INDICATORS.md)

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
