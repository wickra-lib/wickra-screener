<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/nuget.svg)](https://www.nuget.org/packages/Wickra.Screener)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — C#

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for C#. `dotnet add package Wickra.Screener` — prebuilt native library, no system dependencies.**

A watch list that fills itself: the user picks conditions in your .NET application, you save
them as JSON, and after each bar the symbols that meet them come back, best first.

## Install

```bash
dotnet add package Wickra.Screener     # .NET 8 or later
```

Every supported platform finds its native scanner in the package.

### Building from this repository (contributors)

```bash
cargo build -p wickra-screener-c --release       # produces the native wickra_screener library
dotnet test bindings/csharp/WickraScreener.Tests
dotnet run --project examples/csharp/Scan   # the runnable example
```

Both the test project and the example copy the native library next to their
output so the resolver finds it, on Windows, Linux and macOS. The package's
long description on NuGet is this file.

## Quick start

```csharp
using Wickra.Screener;

const string spec = """
{"universe":["AAA","BBB"],"condition":{"type":"cmp",
"left":{"kind":"price","field":"close"},"op":"gt",
"right":{"kind":"const","value":10.0}}}
""";

using var screener = new Screener(spec);
string report = screener.Command("""
{"cmd":"scan","data":{
 "AAA":[{"time":1,"open":5,"high":5,"low":5,"close":5,"volume":1}],
 "BBB":[{"time":1,"open":15,"high":15,"low":15,"close":15,"volume":1}]}}
""");
Console.WriteLine(report); // {"matches":[{"symbol":"BBB",...}],"scanned":2}
```

`ArgumentException` tells you that the saved spec is not one; later problems are in the
answer, under `"ok":false`. To go on with live candles, `feed` and `evaluate` are described
in [STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

## Benchmark

A thousand symbols and five indicators: about 12.7 ms in the core, fast enough to scan while
somebody moves a slider
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://screener.wickra.org/api/csharp>
- **The matches as objects:** [`Program.cs`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/csharp/Scan/Program.cs)
- **Fields of a report:** [CONDITIONS.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/CONDITIONS.md#result-keys)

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
