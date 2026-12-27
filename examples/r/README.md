# Wickra Screener examples — R

`scan.R` is a screen in thirty lines of R, most of them the spec. It runs with the
[R package](../../bindings/r) as published, or built from here:

```bash
cargo build -p wickra-screener-c --release
export WKSCREEN_INC="$PWD/bindings/c/include" WKSCREEN_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKSCREEN_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/scan.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `scan.R` | Prints one match and `"scanned":2`. |
