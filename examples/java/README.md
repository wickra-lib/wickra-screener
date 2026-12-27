# Wickra Screener examples — Java

`Scan.java` asks the [Java binding](../../bindings/java) which of two symbols closed above
10. Build scanner and classes once:

```bash
cargo build -p wickra-screener-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Scan.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Scan
```

The `:` in the class path is a `;` on Windows. `native.lib.dir` names the scanner you just
built and is left out with the published jar.

## The examples

| Example | What it does |
|---------|--------------|
| `Scan.java` | Prints version and report. |
