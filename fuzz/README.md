# Fuzzing Wickra Screener

A web page hands the visitor's conditions straight to the core, so a spec must be allowed to
be anything. Five [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets
play that visitor.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a spec, JSON and TOML, and as a config. |
| `condition_eval` | Any condition tree with any indicator and parameters, over a fixed universe. |
| `scan_batch` | Spec and candles both made up. |
| `symbol_fold` | Any sequence of candles for one symbol, fed bar by bar. |
| `feed_payload` | A `feed` command with side feeds of any shape. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu condition_eval
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu scan_batch
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu symbol_fold
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu feed_payload
```

Interrupt them with Ctrl-C, or set the seconds as CI does:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
