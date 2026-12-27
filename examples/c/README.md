# Wickra Screener — C / C++ examples

`scan.c` scans two symbols and prints the report. It is plain C and includes only
[`wickra_screener.h`](../../bindings/c/include/wickra_screener.h). For the same in C++ see
`scan.cpp`, on top of [`wickra_screener.hpp`](../../bindings/c/include/wickra_screener.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-screener-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/scan.c -I bindings/c/include -L target/release -lwickra_screener -lm -o scan
LD_LIBRARY_PATH=target/release ./scan        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/scan.c -I bindings/c/include target/release/wickra_screener.dll -lm -o scan.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `scan.c` | One `scan` command with the candles in it. |
| `scan.cpp` | The report as a `std::string`, errors as exceptions. |
| `streaming_test.c`, `streaming_test.cpp` | Tests: candles fed one by one lead to the report of a batch scan. |
| `golden_test.c` | A test: the reports of [`golden/`](../../golden), byte for byte. |

## Usage shape

If your program runs all day, take the streaming tests as the pattern: `feed` when a candle
closes, `evaluate` when somebody looks. A `scan` always starts from nothing.
