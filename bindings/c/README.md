<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Screener — parallel multi-symbol screening over 495 streaming indicators" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/ci.svg)](https://github.com/wickra-lib/wickra-screener/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-screener)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/release.svg)](https://github.com/wickra-lib/wickra-screener/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-screener/license.svg)](https://github.com/wickra-lib/wickra-screener#license)

# Wickra Screener — C / C++

---

**Scan thousands of symbols in parallel against data-driven conditions over 495 O(1) streaming indicators — for C / C++. `cargo build -p wickra-screener-c --release` — a prebuilt shared/static library plus a generated `wickra_screener.h`, no system dependencies.**

Screen conditions that live in a file and not in your binary: a C or C++ program scans
whatever the user wrote down, over as many symbols as it has candles for.

## Install

```bash
# wickra-screener-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-screener/releases
# or from a checkout, into target/release/:
cargo build -p wickra-screener-c --release
```

The archives are for C. From C++ you can add
[`wickra_screener.hpp`](https://github.com/wickra-lib/wickra-screener/blob/main/bindings/c/include/wickra_screener.hpp),
one file with the class `wickra::Screener`.

## Quick start

[`examples/c/scan.c`](https://github.com/wickra-lib/wickra-screener/blob/main/examples/c/scan.c) looks for closes above 10 and finds one:

```c
/* A minimal C example: run a scan through the wickra-screener C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_screener.h"

static const char *SPEC =
    "{\"universe\":[\"AAA\",\"BBB\"],\"condition\":{\"type\":\"cmp\","
    "\"left\":{\"kind\":\"price\",\"field\":\"close\"},\"op\":\"gt\","
    "\"right\":{\"kind\":\"const\",\"value\":10.0}}}";

static const char *CMD =
    "{\"cmd\":\"scan\",\"data\":{"
    "\"AAA\":[{\"time\":1,\"open\":5,\"high\":5,\"low\":5,\"close\":5,\"volume\":1}],"
    "\"BBB\":[{\"time\":1,\"open\":15,\"high\":15,\"low\":15,\"close\":15,\"volume\":1}]}}";

int main(void) {
    WickraScreener *screener = wickra_screener_new(SPEC);
    if (!screener) {
        fprintf(stderr, "failed to build screener\n");
        return 1;
    }

    /* Length-out protocol: learn the length, then read into a caller buffer. */
    int len = wickra_screener_command(screener, CMD, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        wickra_screener_free(screener);
        return 1;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        wickra_screener_free(screener);
        return 1;
    }
    wickra_screener_command(screener, CMD, buf, (size_t)len + 1);

    printf("wickra-screener %s\n", wickra_screener_version());
    printf("scan: %s\n", buf);

    free(buf);
    wickra_screener_free(screener);
    return 0;
}
```

### Surface

```c
#include "wickra_screener.h"

WickraScreener *wickra_screener_new(const char *spec_json);
void            wickra_screener_free(WickraScreener *handle);
int32_t         wickra_screener_command(WickraScreener *handle,
                                        const char *cmd_json,
                                        char *out, size_t cap);
const char     *wickra_screener_version(void);
```

Feed the ticks with a small buffer and read the report with one of the right size:

```c
char ack[64];
wickra_screener_command(s, feed_cmd, ack, sizeof ack);               /* {"ok":true} */

int32_t len = wickra_screener_command(s, "{\"cmd\":\"evaluate\"}", NULL, 0);
char *report = malloc((size_t)len + 1);                              /* len leaves the NUL out */
wickra_screener_command(s, "{\"cmd\":\"evaluate\"}", report, (size_t)len + 1);
/* len < 0: -1 a null pointer, -2 not UTF-8, -3 a panic was caught */
```

An answer that did not fit is kept for the next call with the same command, so a candle is
not folded twice and a scan not repeated. Without a valid spec there is no handle, `NULL`;
a command that cannot be done is answered with `{"ok":false,"error":...}`. The seven
commands: [STREAMING.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/STREAMING.md#json-over-c-abi).

### Header generation

```sh
# after a change to the ABI; CI makes sure the committed header is current
cbindgen --config cbindgen.toml --crate wickra-screener-c --output include/wickra_screener.h
```

## Benchmark

About 80 000 symbols a second with five indicators and 19 000 with twenty, whether the
universe has a hundred or ten thousand:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-screener/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://screener.wickra.org/api/c>
- **Examples:** [`scan.c`, `scan.cpp` and the streaming tests](https://github.com/wickra-lib/wickra-screener/tree/main/examples/c)
- **What a condition can say:** [CONDITIONS.md](https://github.com/wickra-lib/wickra-screener/blob/main/docs/CONDITIONS.md)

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

[cbindgen]: https://github.com/mozilla/cbindgen
