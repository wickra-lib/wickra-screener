<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-screener-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — Go

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for Go. `go get github.com/wickra-lib/wickra-screener-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

A loop that reads the exchange, feeds each candle and evaluates once a minute is a whole
alert service. A scan over many symbols spreads over your cores by itself, no worker pool
of yours is needed; keep one `Screener` in one goroutine.

## Install

```bash
go get github.com/wickra-lib/wickra-screener-go     # links C, so cgo and a C compiler
```

The scanner is part of the module for each platform. On Windows, place
`wickra_screener.dll` out of `lib/windows_amd64` where your program can find it.

### Building from this repository (contributors)

```bash
cargo build -p wickra-screener-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_screener.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-screener-go"
)

func main() {
	spec := `{"universe":["AAA","BBB"],"condition":{"type":"cmp",` +
		`"left":{"kind":"price","field":"close"},"op":"gt",` +
		`"right":{"kind":"const","value":10.0}}}`

	s, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer s.Close()

	cmd := `{"cmd":"scan","data":{` +
		`"AAA":[{"time":1,"open":5,"high":5,"low":5,"close":5,"volume":1}],` +
		`"BBB":[{"time":1,"open":15,"high":15,"low":15,"close":15,"volume":1}]}}`

	report, err := s.Command(cmd)
	if err != nil {
		panic(err)
	}
	fmt.Println(report)         // {"matches":[{"symbol":"BBB",...}],"scanned":2}
	fmt.Println(wickra.Version())
}
```

For the loop use `feed`, `feed_batch` and `evaluate` from
[STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).
Of the two errors only `New`'s is about the spec. What `Command` could not do is written in
its answer, `{"ok":false,"error":...}`, with a nil error.

## Benchmark

10 000 symbols with five indicators each: about 126 ms from the first candle to the report,
in the core
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://screener.wickra.org/api/go>
- **Example:** [`examples/go/scan.go`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/go/scan.go)
- **From recorded data to a live feed:** [STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#equivalence)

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
