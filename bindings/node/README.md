<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/npm.svg)](https://www.npmjs.com/package/wickra-screener)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — Node.js

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for Node.js. `npm install wickra-screener` — prebuilt native binary, no system dependencies.**

The back end of a screener page: the front end sends the visitor's conditions as the JSON
they are, and you scan. There is no query language to parse and no code of a visitor to run.

## Install

```bash
npm install wickra-screener     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```bash
npm install
npm run build   # napi build --platform --release → index.js + index.d.ts + *.node
npm test        # node --test
```

## Quick start

```js
const { Screener, version } = require("wickra-screener");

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

Each match has `values`, the numbers that made it match, so the page can show why. A spec
that is wrong makes `new Screener` throw; catch that and tell the visitor. `command` answers
`{ ok: false, error }`. For live data instead of a `scan` there are `feed` and `evaluate`:
[STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

## Benchmark

A scan blocks the event loop, 12.7 ms for a thousand symbols and five indicators, 51.3 with
twenty. For several visitors at a time use worker threads
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://screener.wickra.org/api/node>
- **Example:** [`examples/node/scan.js`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/node/scan.js)
- **What visitors may ask for:** [CONDITIONS.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/CONDITIONS.md)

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
