# Wickra Screener examples

A runnable "scan a small universe" example in every language. Each one builds a
screener from the same spec (`close > 10`), runs a scan over a two-symbol inline
universe (`AAA` at 5, `BBB` at 15) and prints the report — so `BBB` matches.

## What every example prints

```text
wickra-screener 0.3.4
{"matches":[{"symbol":"BBB","matched":true,"values":{"price.close":15.0}}],"scanned":2}
```

`values` holds what the condition looked at. Start the programs from the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q -p wickra-screener-example
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | `scan_batch` on a map of candles, with no JSON on the way in. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-screener-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `scan.c` | A spec and a command as string constants. |
| `scan.cpp` | Checks that `BBB` is in the report and returns 1 if not. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-screener-c --release
dotnet run --project examples/csharp/Scan
```

| Example | What it does |
| --- | --- |
| `Scan/Program.cs` | Lists the matched symbols below the report. |

## Go — `examples/go/`

```bash
cargo build -p wickra-screener-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `scan.go` | `New`, `Command`, `Println`. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/scan.R
```

| Example | What it does |
| --- | --- |
| `scan.R` | One candle per symbol, written by a helper. |

## Java — `examples/java/`

```bash
cargo build -p wickra-screener-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Scan.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Scan
```

| Example | What it does |
| --- | --- |
| `Scan.java` | Needs the binding on the class path and nothing more. |

## Python — `examples/python/`

```bash
pip install wickra-screener
python examples/python/scan.py
```

| Example | What it does |
| --- | --- |
| `scan.py` | Prints `matched: BBB` from the parsed report. |

## Node.js — `examples/node/`

The dependency in its `package.json` is `../../bindings/node`, so that is built before:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/scan.js
```

| Example | What it does |
| --- | --- |
| `scan.js` | Prints the report, then a line for each match. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/scan.html
```

| Example | What it does |
| --- | --- |
| `scan.html` | Shows symbol, score and the values that explain the match. |

## Example datasets

A close above 10 needs one candle. For conditions with history there are six symbols and
twelve specs in [`../golden/`](../golden/README.md); the
[quickstart](../README.md#quickstart) scans them with the command line tool.
