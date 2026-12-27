<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-screener)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — Java

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for Java. `org.wickra:wickra-screener` — prebuilt native library inside the jar, no JNI, no system dependencies.**

An end-of-day job for a list of stocks: read the candles, scan them against the rules your
analysts keep as JSON, and store the ranked matches. New rules need no new build.

## Requirements

Java from version 22 on, with `--enable-native-access=ALL-UNNAMED` among its arguments; the
scan itself runs outside the JVM.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-screener</artifactId>
  <version>0.3.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-screener:0.3.3")
```

The scanner for your platform is taken out of the jar when the first `Screener` is made. If
you point `-Dnative.lib.dir` at a folder, the one in there is used, for instance after
`cargo build -p wickra-screener-c`.

## Quick start

```java
import org.wickra.screener.Screener;

String spec = """
    {"universe":["AAA","BBB"],"condition":{"type":"cmp",
    "left":{"kind":"price","field":"close"},"op":"gt",
    "right":{"kind":"const","value":10.0}}}""";

try (Screener screener = new Screener(spec)) {
    String cmd = """
        {"cmd":"scan","data":{
        "AAA":[{"time":1,"open":5,"high":5,"low":5,"close":5,"volume":1}],
        "BBB":[{"time":1,"open":15,"high":15,"low":15,"close":15,"volume":1}]}}""";
    System.out.println(screener.command(cmd)); // {"matches":[{"symbol":"BBB",...}],"scanned":2}
}
System.out.println(Screener.version());
```

### API

A rule file with a mistake is found at once: the constructor throws
`IllegalArgumentException`. For data that is missing or a command that is misspelt, look at
`ok` in the answer. Besides `scan` there are six commands, in
[STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

## Benchmark

About 51.3 ms in the core for a thousand symbols and twenty indicators, 513 for ten
thousand ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://screener.wickra.org/api/java>
- **Example:** [`examples/java/Scan.java`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/java/Scan.java)
- **Rules to begin with:** [Cookbook.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/Cookbook.md)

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
