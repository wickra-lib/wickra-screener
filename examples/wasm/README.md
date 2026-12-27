# Wickra Screener WASM examples

`scan.html` is the smallest screener page there can be: a condition, two symbols, a button
and a table for the matches.

## Build

```bash
wasm-pack build bindings/wasm --target web     # the script in scan.html loads this pkg/
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/scan.html>. Double-clicking the file shows
the page without its scanner, since modules are fetched over HTTP.

## Demos

| Demo | What it shows |
|------|---------------|
| `scan.html` | Why a symbol matched: the values its condition was evaluated with. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the same scanner as an npm
  package, imported through a bundler without `init()`.
- [`docs/CONDITIONS.md`](../../docs/CONDITIONS.md) — conditions to replace this one with.
