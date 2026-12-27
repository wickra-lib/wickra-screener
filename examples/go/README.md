# Wickra Screener examples — Go

`scan.go` screens two symbols with the [Go binding](../../bindings/go). Before `go run` can
link it, the scanner has to be built and laid into the binding's `lib/`:

```bash
cargo build -p wickra-screener-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_screener.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `scan.go` | Spec and candles are constants; swap them for a file and a feed. |
