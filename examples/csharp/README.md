# Wickra Screener examples — C#

`Scan/Program.cs` runs a screen of one condition through the
[C# binding](../../bindings/csharp). Its scanner is copied from `target/release`, where
this puts it:

```bash
cargo build -p wickra-screener-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Scan
```

## The examples

| Example | What it does |
|---------|--------------|
| `Scan/Program.cs` | Ends with `matched: BBB`, the symbol that closed above 10. |
