# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.3
  -> =0.2.4, `wickra-exchange` =0.2.3 -> =0.2.4 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The C# quick start runs as it stands; the
  npm WebAssembly package is wasm-pack's bundler build without `init()`; the jar and the
  NuGet package bring the native library; the release archives carry the C header, not the
  C++ one. `docs/STREAMING.md` lists the seven commands of a `Screener`.
- **Dependency updates from Dependabot (#245-#247):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230,
  `pin-project-lite` 0.2.19 and `ecdsa` 0.17.1:** `cargo deny check` failed on the
  advisories of `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the
  yanked `serde` 1.0.229 and `ecdsa` 0.17.0.

## [0.3.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.2
  -> =0.2.3, `wickra-exchange` =0.2.2 -> =0.2.3 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
  The jar is no longer attached to the page as well; it lives on Maven
  Central with its signatures.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.

## [0.3.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.1
  -> =0.2.2, `wickra-exchange` =0.2.1 -> =0.2.2 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 101 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Maven, npm): 4 pull
  requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **url 2.5.9** in the lockfile, for RUSTSEC-2026-0592: a stack overflow in
  `Url::origin()` on nested `blob:` URLs.
- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **quinn-proto 0.11.19** in the lockfile, for RUSTSEC-2026-0523 and
  RUSTSEC-2026-0524: a `MAX_STREAM_DATA` frame could open streams beyond the
  limit, and a long Retry token could panic or exhaust memory in a QUIC client.
- **quinn-udp 0.5.16** in the lockfile, for RUSTSEC-2026-0538: the receive loop
  could spin after a truncated datagram.
- **The GHSA-6w46-j5rx-g56g entry is gone from `osv-scanner.toml`.** It
  covered the pytest 8.4.2 pin of the Python 3.9 CI row. That row runs the
  suite without pytest, so no lock carries an affected pytest any more, and
  osv-scanner reported the entry as unused.

## [0.3.1] - 2026-10-28

A maintenance release: the screener and its bindings are unchanged. It ships
the security fixes in the dependency tree.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.0
  -> =0.2.1, `wickra-exchange` =0.2.0 -> =0.2.1 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **MSRV 1.87** (was 1.86) for the workspace; the Node binding stays at 1.88.
  wickra-exchange reaches `crypto-bigint` and `ctutils` through `p256`, and the
  releases that fix RUSTSEC-2026-0387 and RUSTSEC-2026-0385 require Rust 1.87.
  Every earlier crypto-bigint 0.7 release is yanked, so a fresh resolve could no
  longer build on 1.86.
- **napi 3.15.0 with napi-derive 3.6.13** for the Node binding, moved together
  with napi-derive-backend 6.1.6, napi-build 2.6.0 and napi-sys 3.4.1; the pair
  Dependabot proposed on its own did not compile. `@napi-rs/cli` 3.10.8 builds
  it. All five keep the binding's Rust 1.88 floor.
- **pyo3 0.30.1** for the Python binding, and serde_json 1.0.154. pyo3 0.30
  drops Python 3.8, which the wheels never supported: they still need Python 3.9
  or later.
- **central-publishing-maven-plugin 0.12.0** publishes the Java binding.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The documentation quotes the indicator count this repository reaches:** the
  495 indicators the backtest registry resolves -- bar builders, histogram
  profiles and a few struct outputs are out of its scope -- rather than the
  core's 514 or a stale 497. The counts are now set by the family's count
  engine on every release bump.

### Security

- **crypto-bigint 0.7.9, ctutils 0.4.6 and tokio 1.53.3** in the lockfile, for
  RUSTSEC-2026-0387, RUSTSEC-2026-0385 and RUSTSEC-2026-0386.
- **rustls 0.23.46** in the lockfile, for RUSTSEC-2026-0346 to RUSTSEC-2026-0349:
  TLS secrets in the `Debug` output of client session values, application data
  sent to the outer server after an ECH rejection, Brotli certificate
  decompression allocating before authentication, and a ServerHello downgrade to
  classical key exchange.
- **rustls-webpki 0.103.16 and webpki-roots 1.0.10** in the lockfile, for
  RUSTSEC-2026-0382 and RUSTSEC-2026-0381: certificates chaining through the
  distrusted emSign intermediates are refused.

## [0.3.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0, wickra-backtest 0.2.0 and wickra-exchange 0.2.0.**
  `wickra-core` and `wickra-data` move from 1.0 to 2.0, the formula-audit
  release of the indicator core; the exact pin on `wickra-backtest-core` moves
  from =0.1.9 to =0.2.0; the exact pin on `wickra-exchange` moves from =0.1.8
  to =0.2.0; every tracked lockfile follows. Indicators the audit corrected
  return the values of their published definitions; wickra's changelog lists
  them, with the warmup changes and the new defaults.

## [0.2.0] - 2026-09-27

A follow-up release: the screener and its bindings are unchanged. It pins
wickra-backtest 0.1.9, whose strategy-spec schema is now generated by schemars
1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest-core`
  moves from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the
  family crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27
  (new), `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.9] - 2026-09-24

A follow-up release: the screener and its bindings are unchanged. It pins
wickra-exchange 0.1.8, the release that makes exchange's R package build on
r-universe's WebAssembly target and its release pipeline re-runnable.

### Changed

- **Built on wickra-exchange 0.1.8.** The exact pin on `wickra-exchange` moves
  from =0.1.7 to =0.1.8, and every tracked lockfile follows. Nothing in
  exchange's Rust API changed between the two; 0.1.8 fixes its R package's
  WebAssembly build and its Maven Central step.

### Fixed

- **A release finished by a re-run keeps its sources and javadoc jars.** When
  Maven Central already has the version, the Java job skips the deploy and
  builds the jars for the release page itself. That build ran without the
  release profile, which is what attaches the sources and javadoc jars, so such
  a page would have lacked the two that a normal release carries. It now builds
  with the profile; signing and upload lie past the package phase and do not
  run.

## [0.1.8] - 2026-09-24

A release-pipeline release: the screener and its bindings are the same code as
0.1.7. It exists so that a complete release -- every package plus its build
provenance and its GitHub Release -- stands on the current version.

### Fixed

- **A release can be finished by a re-run once Maven Central has the bundle.**
  0.1.7's Maven step uploaded its bundle, then timed out after 30 minutes of
  polling while Central went on to publish it. That skipped the jobs behind it
  -- the build-provenance attestation and the GitHub Release -- and a re-run
  would have failed on the duplicate. The Java job now looks the version up on
  repo1.maven.org first and skips the deploy when it is there, building the jar
  instead, as the family's other release workflows do. 0.1.7's release page was
  completed from its run's own artifacts, but it carries no provenance
  attestation; this release does.

## [0.1.7] - 2026-09-23

A maintenance release: the screener and its bindings are unchanged. It publishes
the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8, `wickra-exchange` =0.1.6 -> =0.1.7 -- the exact pins this
  repository keeps on its siblings move to the versions those repositories
  release in the same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 123 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest. The
  count includes Dependabot's serde 1.0.229 and napi-group updates, and
  `yoke-derive` 0.8.3, which keeps `synstructure` a single copy on 0.14 -- the
  version every sibling resolves.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `icu_collections`, `icu_locale_core`, `icu_normalizer`, `icu_normalizer_data`,
  `icu_properties`, `icu_properties_data`, `icu_provider`, `wasip2`,
  `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The C# README no longer links a file that never existed.** Its contributors
  section named `bindings/csharp/WickraScreener/README.md` as the description
  NuGet renders; the csproj packs `bindings/csharp/README.md` itself, and the
  link check reported the 404 on every run. The section now gives the build,
  test and example commands instead.

## [0.1.6] - 2026-09-18

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7, wickra-exchange =0.1.5 -> =0.1.6. No code of this repository changes; the engine it links is the one those releases ship.
- **wickra-backtest-core 0.1.6 and wickra-exchange 0.1.5, pinned exactly.** Both
  were caret pins at 0.1.3 that `cargo update` could have moved and nobody did;
  they now name the releases the family is on with the `=` every sibling uses,
  and the lock follows. A cross-repo scan lined the 24 wickra-lib repositories
  up, and the rest is what this one spelled differently: the Maven compiler and
  surefire plugins one line behind (3.16.0 / 3.6.0), the fuzz job on a rolling
  nightly rather than the family's pinned `nightly-2026-07-01`, and the example
  job's `dotnet-version`, which now reads `8.0.x`.

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest-core 0.1.6 and wickra-exchange 0.1.5, pinned exactly.** Both
  were caret pins at 0.1.3 that `cargo update` could have moved and nobody did;
  they now name the releases the family is on with the `=` every sibling uses,
  and the lock follows. A cross-repo scan lined the 24 wickra-lib repositories
  up, and the rest is what this one spelled differently: the Maven compiler and
  surefire plugins one line behind (3.16.0 / 3.6.0), the fuzz job on a rolling
  nightly rather than the family's pinned `nightly-2026-07-01`, and the example
  job's `dotnet-version`, which now reads `8.0.x`.

### Fixed

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.14 but kept the release
  checksums of 0.12.12, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.5] - 2026-09-15

### Security

- **rustls 0.23.45.** RUSTSEC-2026-0285: rustls accepted TLS 1.3 handshake
  messages sent at the wrong encryption level. The lock moves to the
  patched release; nothing in the code changes.

## [0.1.4] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.
- **The exported R functions are documented.** `wkscreen_new`, `wkscreen_command`
  and `wkscreen_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reported as a WARNING on every platform.
- **`actionlint` failed on five shell constructs the screener had already
  fixed.** `a && b || c` is not if-then-else -- when the publish succeeded but
  the echo failed, the fallback branch ran and reported "already published";
  `local pkg=$(basename …)` and `export PATH="$(cygpath …)"` hide the command's
  exit status behind `local`/`export`; and an asset count taken from `ls` breaks
  on a filename containing a newline. The runner-label config the linter needs
  for `windows-11-arm` was missing too.

- **`cargo-deny` was set to warn about duplicated crates, so it noted that split
  and moved on.** It is an error now. Only four duplicates exist across this
  workspace and each is a crate part-way through a major release reached through
  two ecosystems; they are skipped by name with the reason recorded, so a fifth
  still fails. Verified by putting 6.1.3 back and watching the check fail on
  `convert_case` before the compiler ever ran.

- **`wickra-exchange` was declared a version behind its siblings** -- `0.1.1`
  here against `0.1.3` in the four repositories that also depend on it. A caret
  range admits the newer one, so nothing failed; the lockfile simply stayed on
  the old one and no pull request ever proposed otherwise.

- **The R `configure` scripts still defined `wkscreen_download`**, the last
  trace of the screener's prefix — the CI-visible half of which already had to
  be fixed once.

- **Six SHA-pinned actions sat on two lines across the family**, and two of the
  splits were inside this repository. `actions/setup-node` is pinned at the same
  commit everywhere, but some call sites annotated it `# v6.4.0`; GitHub's tag
  list says that commit is **v7.0.0** and v6.4.0 is a different one. Dependabot
  reads that comment to decide what to bump, so a wrong one misdirects the tool
  meant to keep the pin current. `Swatinem/rust-cache` ran at two commits at
  once, the older behind a floating `# v2`. Every pin now matches what the
  sibling repositories run, each target checked against the upstream tag list.

- **The CLI was published without ever being run in CI.** `release.yml` builds
  and attaches `cli-binaries`, and five sibling repositories smoke-test their
  binary on every push; this one did not, so a CLI that failed to start would
  have been found by whoever downloaded it. The job runs a committed spec over
  committed data in both output formats, asserting on real output rather than on
  the exit code alone.

- **The Ecosystem section repeated two claims their own repositories had already
  corrected**: DARWIN at "millions of backtests per second" across "the
  514-indicator space", where its benchmark says hundreds of thousands over the
  registry, and GENOME as "a 514-dim live vector", where the dimension is
  whatever the spec's feature list names.

- **The banner alt text drifted in the Go binding's README.** Every other README
  in the repository carries the same sentence, so the picture reads the same
  wherever it is embedded; `bindings/go/README.md` described the Go binding
  instead of the project, which makes the alt text a per-file caption rather
  than the project's one-line description.

- **The pinned `uv` bootstrap was three patches behind.**
  `scripts/update-lockfiles.sh` fetched `uv` 0.12.9; the pin and all four
  release checksums now name 0.12.12.

## [0.1.3] - 2026-09-04

`0.1.2` published to all seven registries and r-universe still built **0 of 13**
platform binaries. r-universe builds from the latest release, so the fix only
reaches it through a tag.

### Fixed

- **The R package shipped tests that reason about the repository.**
  `tests/run_tests.R` carried two golden-corpus sections. The parity block
  degrades to a skip when the corpus is absent; the streaming block does the
  opposite on purpose, stopping with `golden fixtures not found; the streaming
  comparison would test nothing` and a comment arguing that a missing corpus is
  a broken checkout rather than a phase that has not arrived.

  That reasoning is correct in a repository and false in a tarball, where the
  absence is normal — and `R CMD check` runs everything under `tests/` from the
  built tarball, which is what r-universe runs on every platform.

  Both sections move to `tests/golden.R`, `.Rbuildignore` keeps it out of the
  tarball, and `ci.yml` runs it explicitly from the repository root. Softening
  the stop would have been the smaller change and the wrong one: a shipped test
  should not reason about the repository at all, which is the shape the other
  four repositories now share.

## [0.1.2] - 2026-09-04

`0.1.1` reached crates.io, PyPI, npm and NuGet. Maven Central rejected it and
there is no GitHub Release. Both had the same shape as everything else this
repository has hit: a line that could only ever run during a release.

### Fixed

- **Maven Central rejected the deployment over missing POM metadata.** The
  bundle was signed, uploaded and validated, and then came back with `SCM URL is
  not defined` and `Developers information is missing`. `<scm>` and
  `<developers>` are required and every sibling repository already had them;
  this POM had neither. Nothing was published, so nothing has to be superseded.
- **The NuGet job failed after a successful push.** `release.yml` uploaded the
  `nuget-package` artifact twice under the same name, and the second one can only
  ever return `409 Conflict: an artifact with this name already exists on the
  workflow run`. At `0.1.0` the job died earlier, on the missing trust policy, so
  the duplicate had never run; at `0.1.1` the push succeeded and this line failed
  the job anyway. `github-release` depends on it, so the GitHub Release went with
  it while the package was already on NuGet.
- **A green Maven job did not mean the jar was public.** The publishing plugin
  stopped at `validated` and printed "to finish publishing visit …" while the
  build reported success. `<waitUntil>published</waitUntil>` makes the job wait
  for the deployment to actually publish, so a failure after validation is
  visible here rather than nowhere.

## [0.1.1] - 2026-09-04

The first release this repository can publish completely. `0.1.0` reached PyPI,
npm and the Go mirror; crates.io, Maven Central and NuGet each rejected it for
their own reason, and because nothing stood between building and publishing, the
three that worked went ahead anyway. There is no GitHub Release for `0.1.0`.

### Changed

- **`screener-core` is now `wickra-screener-core`, and `screener-bench` is
  `wickra-screener-bench`.** Every other crate in the ecosystem carries the
  family prefix; these two were the only ones that did not, and one of them was
  published. crates.io refused it with `403 … this token does not have the
  required permissions`, which was not about the permission but about the name:
  the publishing token is scoped to `wickra` and `wickra-*`, so a crate called
  `screener-core` fell outside it. That is also why `wickra-backtest` and
  `wickra-terminal` never needed anything done to publish. Renaming is the fix
  rather than widening the token, which would have let this repository claim a
  very generic name on crates.io. Neither crate had been published, so nothing
  downstream moves.

### Fixed

- **The Java binding had no release profile at all.** `release.yml` runs
  `mvn -Prelease deploy`, Maven only warns about a `-P` that matches nothing, and
  the deploy then ran bare: no sources jar, no javadoc jar, no GPG signatures and
  no publishing plugin, which Central rejects with `repository element was not
  specified in the POM inside distributionManagement`. The profile is now the one
  `wickra-terminal` and `wickra-exchange` both use.
- **Nothing gated the irreversible publishes.** The `guard` job checks the ref
  before anything is built, which is a different question from whether the build
  succeeded — every publish job depended only on its own artefacts, so three
  registries published while three failed. A new `gate` job waits for every
  build and requires the tagged commit to have passed CI with no other workflow
  red on it. All seven publish jobs sit behind it.
- **The WASM package was built inside its own publish job**, which put its build
  behind the gate rather than in front of it. Split into `wasm-build` and
  `wasm-publish`, so the tarball that reaches npm is the one the gate waited for.
  The publish step also gained the `./` prefix on the tarball path: npm reads a
  bare `dir/file.tgz` as an `owner/repo` shorthand and tries to clone it.

## [0.1.0] - 2026-09-04

### Added

- `wickra-screener-core`: the data-driven scan engine — a serde `ScanSpec` (expressions,
  the `cmp` / `cross_section` / `breadth` / `all` / `any` / `not` condition tree,
  rank + limit) folded over each symbol's history against the Wickra library of
  497 O(1) streaming indicators. Batch (`scan_batch`) and streaming
  (`feed` / `evaluate`) paths that produce a byte-identical report, parallel
  (rayon) or sequential (the WASM fallback).
- `wickra-screener` CLI: run a spec over a directory of CSV candle files or a
  JSON dataset on stdin, with text or JSON output.
- Language bindings exposing the same JSON-over-C-ABI data API in ten languages —
  native Rust, Python (PyO3), Node.js (napi) and WASM (wasm-bindgen), plus a C ABI
  hub for C, C++, C#, Go, Java and R.
- Byte-exact golden corpus, conformance / streaming-equivalence / property tests,
  cargo-fuzz targets, criterion benchmarks, and one runnable example per language.
- CI across all ten languages on three OSes, CodeQL, OpenSSF Scorecard, zizmor
  workflow auditing, a tag-triggered release pipeline, and the `docs/` guides.
- Repository scaffolding: Cargo workspace, supply-chain configuration
  (`deny.toml`, `osv-scanner.toml`, `lychee.toml`), lint configuration
  (`clippy.toml`), `repo-metadata.toml`, and dual `MIT OR Apache-2.0` licensing.

### Added

- Side feeds: a scan can now supply the reference series, derivatives ticks,
  order-book snapshots, trades and market cross-sections that a large part of the
  indicator registry consumes. A batch scan passes them as parallel arrays beside
  a symbol's candles (`{"AAA": {"candles": [...], "books": [...]}}`), a streaming
  caller passes them per bar under `feeds`, and a symbol needing no feed keeps the
  bare `{"AAA": [candle, ...]}` form. The shapes mirror `wickra-backtest`'s
  `RunRequest` and `StepFeeds`, so the same document describes a bar in either
  tool. `Screener::feed_step` is the Rust entry point; every binding gets it
  through the existing JSON `command` boundary unchanged.
- A batch scan assembles the market cross-section from its own universe, so the
  breadth indicator family (`AdvanceDecline`, `McClellanOscillator`, `Trin`,
  `NewHighsNewLows`, `PercentAboveMa`, …) needs no second data source. Each
  symbol contributes a member built from its own bar — change against the
  previous close, bar volume, new high or low over `breadth.period`, and whether
  the close is above an `Sma(breadth.ma_period)`. An explicit `sections` feed
  still wins. A streaming screener sees one symbol at a time and cannot derive
  the panel, so there the feed is still required.
- `ScanSpec.reference` names a universe symbol as the benchmark whose close feeds
  every other symbol's pairwise indicators, read at the same bar — instead of
  repeating that symbol's series under every entry in the dataset.
- `ScanSpec.breadth` configures the derived panel: `period` for the new-high and
  new-low lookback (default 52), `ma_period` for `above_ma` (default 200), and
  `pnf_box` / `pnf_reversal` for the point-and-figure box and reversal behind
  `on_buy_signal` (default one percent of the symbol's first close, three boxes).
- The derived panel carries `on_buy_signal`, so `BullishPercentIndex` reads a real
  count. `PointAndFigureBars` decides where a column ends and the breakout is the
  close against the last completed column of that direction: a double-top
  breakout turns the signal on, a double-bottom breakdown takes it away.
- `ScanReport.stale` names symbols whose most recent bar is older than the last
  bar in the universe, so a halted or delisted name does not read like a live one.
- `ScanSpec::validate` is public, so a caller can check a spec before scanning.
- The expression grammar gains the compound forms `prev` (the value an expression
  had n bars ago) and `add` / `sub` / `mul` / `div`, mirroring
  `wickra_backtest_core::spec::OperandExpr`. A screen can now name the quantity it
  cares about — the gap between price and its average, a ratio against an earlier
  bar — instead of only the raw series. Each symbol keeps exactly as many bars as
  the deepest lookback in the spec.
- `PriceField` gains `hlc3` and `ohlc4`.
- The `ne` comparator, and the `between`, `rising` and `falling` conditions,
  completing the set `wickra_backtest_core::spec::Condition` already had.
- Six golden specs covering the side feeds — `feeds_pairwise`,
  `feeds_derivatives`, `feeds_orderbook`, `feeds_trades`, `feeds_breadth` and
  `derived_breadth` — over a second committed universe, `data-feeds.json`, which
  carries the same candles plus a reference series, derivatives ticks, order
  books, trades and market panels. A spec named `feeds_*` scans it; every other
  spec scans the candle-only `data.json`. Two invariants guard the corpus beyond
  byte equality: every match in a fed report carries a finite value for each
  indicator its spec names, and a candle-only spec produces the identical report
  against both datasets.
- A `compound` golden spec exercising every new form. Every binding globs the
  spec directory, so it is covered in all ten languages without a per-binding
  change.
- `ScanReport.missing` names the universe symbols a scan received no data for,
  and `ScanReport.timeframe` echoes the spec's timeframe label so a report says
  which bars it describes. Both are omitted from the JSON when empty. The CLI's
  text output names the missing symbols after the match count.
- `wickra_screener_core::feed_kind` reports which feed an indicator consumes, and
  `ScanSpec::required_feeds` reports what a spec needs before a dataset is
  assembled.
- A `feed_payload` fuzz target over the streaming command envelope, covering the
  feed conversions an attacker-controlled document reaches.

### Added

- A C++ wrapper, `bindings/c/include/wickra_screener.hpp`: header-only, C++17,
  owning the handle, doing the two-call length protocol behind
  `wickra_screener_command`, and turning a negative return into an exception. The
  C++ example is written against it, so CMake and ctest build and run it.
- `docs.rs` metadata on both published crates, and a copy of each licence text
  inside them — a crates.io package carries only what is under its own
  directory, so the root copies never travelled with it.

### Fixed

- A scan that assembles the cross-section itself, or that names a benchmark
  symbol, folds the universe one timestamp at a time instead of symbol by symbol.
  Each symbol used to be folded independently and evaluated at *its own* last bar,
  so a rank or a z-score could compare symbols at different points in time while
  the documentation promised "every symbol of the same bar". The timeline is the
  union of the universe's bar timestamps, not the intersection, so one halted
  symbol does not rewind the scan for the rest. Per-symbol matching is unchanged:
  a symbol's indicators only ever see that symbol's own bars.
- `ScanSpec.universe` is enforced. It was validated for being non-empty and then
  never read again: a batch scan folded whatever symbols the caller sent and
  `scanned` counted them, so a symbol outside the universe was screened anyway
  and one inside it that never arrived left no trace. A scan now folds exactly the
  universe, `scanned` counts the universe symbols it actually folded, and the ones
  no data arrived for are named in `ScanReport.missing`. Feeding a symbol the
  universe does not name is refused.
- An indicator whose feed was not supplied used to resolve, tick and return
  nothing on every bar, so a screen naming one ran to completion and matched
  nothing — indistinguishable from a condition that was simply never true. That
  covered the pairwise, derivatives, order-book, trade-flow, trade-quote and
  market-breadth families. Those indicators now work when their feed is supplied,
  and a spec whose feed the scan cannot supply is refused, naming the feed.
- A side feed that is not exactly as long as the candle array is refused, and a
  malformed book, tick, trade or cross-section is reported rather than dropped.

- The `live` feature is implemented. `LiveUniverse::connect(venue, interval,
  bars, options)` opens a public market-data connection to one of the ten venues
  the exchange facade supports, and `fetch(symbols)` pulls each symbol's recent
  candles into the same dataset `scan_batch` takes — so a live scan and a scan
  over committed CSVs run through identical code. The CLI grows `--live <venue>`
  alongside `--data` and `--stdin`, with `--interval` and `--bars`.
  Read-only throughout: no key is sent, no order is placed, and only candles are
  available, so a spec naming an order-book, trade-flow or derivatives indicator
  is refused against a live universe by the same feed check that refuses it
  against a file.

### Added

- An `examples` CI job that builds and runs every runnable example and checks
  each one's output. Only `examples/rust` was ever compiled — it is a workspace
  member, so cargo built it; the other seven were built by nothing, so a change
  to the JSON surface would have left them broken in the repository with every
  check green.

### Fixed

- The release workflow no longer publishes from a branch. A `workflow_dispatch`
  can be started from any ref, and every job in it pushes to a registry that does
  not take things back, so a dispatch from `main` would have published whatever
  `main` was at the time. A guard job refuses anything but a `v*` tag.
- `github-release` waits on every job that produces something it attaches.
  `csharp-publish`, `java-publish` and `go-mirror` were missing, so a run in
  which one of them failed still published a release page that read as complete.
- The NuGet package and the jar reach the release page. Both were published to
  their registries and neither was uploaded as an artefact, so the `find` that
  was supposed to collect the `.nupkg` matched nothing — silently, because a
  `find` that matches nothing succeeds.
- Build provenance covers the NuGet package, the jar and the C ABI archives, not
  only the crates and wheels.
- `go-mirror` builds, vets and tests the assembled module before pushing it.
  Three steps copied files into a tree and the fourth published it, so a mirror
  that does not compile became `go get`'s problem rather than the workflow's.
- The six npm platform packages carry the licence texts their `license` field
  names. They declared `MIT OR Apache-2.0` and shipped neither text.

### Security

- `js-yaml` moves from 4.3.0 to 4.3.2 (GHSA-5p4m-2wfm-xmqj, CVSS 7.5), a
  development dependency of `@napi-rs/cli` in the Node binding. Found by the new
  `osv-scanner` CI job on its first run; nothing else in CI could see it, because
  cargo-deny reads RustSec and does not look at npm manifests.

### Changed

- `wickra-backtest-core` is consumed from crates.io (0.1.2) instead of git. It
  carries the indicator registry the screener resolves names through; taking it
  from the registry removes a git dependency from the published dependency graph
  and picks up `registry::feed_of` and the `StepFeeds` per-bar feed document.
- `wickra-core` and `wickra-data` move from `0.9` to `1.0`, the major
  `wickra-backtest-core` 0.1.2 resolves, so a default build links one copy of the
  indicator types rather than two incompatible ones.
- The `wickra-exchange` git dependency is pinned to a revision, so a build is
  reproducible rather than resolving to whatever the default branch is at the
  time.

### Added

- Four static checks, run by a `binding-surface` CI job. Each guards something no
  other job can fail on: `check_binding_surface.py` holds all eight language
  reaches to the exports in `bindings/c/include/wickra_screener.h`, because the
  golden corpus compares values and a binding that lost a method has no test to
  run; `check_version_sync.py` asserts that all 23 version declarations across
  six package managers agree, because a bump that misses one ships a package
  pinning a binary that was never published; `check_readme_links.py` keeps the
  binding READMEs free of repository-relative links, which resolve on GitHub and
  are dead on the registry pages that render them; and `check_license_copies.py`
  keeps the committed licence texts beside the packages that ship them.

### Fixed

- The status claims match the repository. `ROADMAP.md` called phase 0 *in
  progress* and left phases 1 to 8 statusless while the README called the project
  functionally complete; all nine have landed and now say so. Two places still
  described this repository as screening over 514 indicators — the banner alt
  text and the entry above — where the registry reaches 497; the 514 references
  to the `wickra` library itself and to the sibling projects are correct and
  stay.
- `ROADMAP.md` no longer says the non-crates.io artefacts are unconstrained by
  the `wickra-exchange` git dependency. They are, indirectly: `github-release`
  needs `cargo-publish`, so a tag pushed while that crate is unpublished produces
  no release page and no assets at all. The section now shows the failing
  `cargo publish --dry-run` and names both ways out.
- The Python wheel and sdist carry `LICENSE-MIT` and `LICENSE-APACHE`. The
  manifest declared `MIT OR Apache-2.0` and shipped neither text, so maturin —
  which picks up any `LICEN[CS]E*` beside the manifest — had nothing to pick up,
  and the package named terms the recipient had to go and find.
- The Node binding records why CodeQL raises `rust/access-invalid-pointer`
  against its `Screener` struct. The file writes no unsafe and no raw pointer;
  the anchor is the napi-derive expansion, where the run-time type-tag check
  sits two lines before the dereference and CodeQL cannot follow that invariant
  across the FFI boundary. Kept in the source, so the reasoning outlives any one
  alert dismissal.
- CI installs its Python tooling from hash-locked requirement files. A
  hash-locked `ci-dev.txt` was committed and referenced by no workflow at all;
  the jobs ran `pip install maturin pytest` and `pip install --upgrade pip
  maturin`, unpinned, straight from PyPI. The pinning was there to be read, not
  to be used.
- The Python lock is split by interpreter version, because one resolution cannot
  serve the matrix: `pytest` 9.x and `iniconfig` 2.3 both declare
  `requires-python >= 3.10`, while the matrix still runs 3.9. The single
  `ci-dev.txt` pinned `pytest==9.1.1` and could not have installed on the 3.9
  row — invisible precisely because nothing installed it. `ci-dev-py39.txt` now
  resolves to `pytest==8.4.2`, and `ci-dev-py3.txt` keeps 9.1.1.
- `scripts/update-lockfiles.sh` regenerates every committed lockfile. The
  requirement files named it before it existed. uv is required rather than
  fetched: bootstrapping is opt-in behind `WICKRA_BOOTSTRAP_UV=1` and verifies a
  pinned release archive against a recorded checksum, instead of piping an
  installer URL into a shell.
- The link check reads every markdown file in the tree. Its globs were `*.md`
  and `bindings/*/README.md`, which reached 12 of 36 tracked markdown files —
  `docs/` (7 guides), the issue templates, `examples/`, `golden/` and
  `bindings/csharp/WickraScreener/README.md` were never checked.
- `actionlint` moves from 1.7.7 to 1.7.12, checksum taken from the release's own
  `checksums.txt`.

### Security

- `osv-scanner.toml` records the assessment of GHSA-6w46-j5rx-g56g (pytest tmpdir
  handling, fixed in 9.0.3). Pinning the 3.9 row at `pytest==8.4.2` puts it
  inside the advisory's range; `ci-dev-py3.txt` is on 9.1.1 and is outside it.
  pytest is CI-only and never shipped, and the flaw is local — it needs a second
  user on the machine, which an ephemeral single-user runner does not have.
  Taking the fixed version on 3.9 would mean dropping Python 3.9 from the
  support matrix, which is a different decision.

### Added

- A non-blocking `links` job in `ci.yml`. `links.yml` stays authoritative and
  weekly, since external link rot is non-deterministic and must not be able to
  fail a pull request; but a weekly run surfaces a link this PR breaks up to
  seven days later, when it reads as unrelated. The advisory job shows it now and
  cannot stop anything.

### Added

- A `codspeed` workflow measuring the benches on every pull request and
  commenting the result. `bench.yml` runs nightly, uploads a criterion artifact
  and prints numbers a person has to go and read, so a scan that got slower lands
  and is noticed weeks later or not at all. CodSpeed counts instructions under
  instrumentation rather than wall clock, which is what makes a shared runner
  usable. The workspace `criterion` is now an alias for
  `codspeed-criterion-compat` 5.0.1 — without it the job runs, reports nothing
  and passes. The bench source is unchanged.
- A `python-wheel-container-smoke` job building the wheel in the manylinux and
  musllinux containers on every push. That build happened only in `release.yml`,
  on a `v*` tag, where a failure is found at the one moment nothing can be taken
  back; the `python` job builds on the runner itself and cannot see a
  container-only break.

### Fixed

- Each published package ships its own README. `release.yml` copied the root
  README over `bindings/python/README.md` (for the wheel and again for the sdist)
  and over `bindings/node/README.md` before packing. Those are purpose-written
  62- and 61-line files linking absolutely; the root README is 322 lines with 19
  repository-relative links, kept relative by design because it is read on
  GitHub. PyPI and npm render the packaged README as the description, so both
  would have shipped 19 dead links — as the published `wickra` package on PyPI
  does today, from the same three lines in that repository.
- `check_readme_links.py` also fails when a workflow copies the root README over
  a binding one. Checking the file in the tree proves nothing if the release
  replaces it moments before packing.

### Fixed

- The C ABI runs a command once per delivered response, not once per call.
  `wickra_screener_command` executed `command_json` on every invocation,
  including the documented `out = NULL, cap = 0` length query and the retry after
  a too-small buffer. Every reach behind the hub asks for the length first and
  reads second, so **each `feed` applied its candle twice** in Go, C, C++, C#,
  Java and R — every indicator saw a doubled history. The native bindings
  (Python, Node, WASM) call the core directly and were never affected. A
  response that is produced but not written is now held until the call that
  reads it, and that call returns it without re-running the command.

  Nothing could have caught this before: the golden corpus only ever sends
  `{"cmd":"scan"}`, which is a pure function of its payload and therefore reads
  the same however many times it runs.

### Added

- Streaming-equals-batch tests in every binding: C, C++, C#, Go, Java, Node,
  Python, R and WASM. Each feeds the committed universe candle by candle through
  the JSON command boundary, evaluates, and asserts the result is byte-identical
  to a single `scan` over the same data. `wickra-screener-core` proved this in Rust, but
  that says nothing about the boundary each language actually crosses — and it
  is what found the double-execution above. Each also checks that `reset` returns
  a screener to its pre-feed state.
- The WASM binding has tests. The `wasm` job built it on every push and executed
  it on none of them, while the README advertises a live in-browser demo and the
  core documents the sequential WASM path as byte-identical to the parallel one.
  A `--target nodejs` build makes the module loadable without a browser; `pkg/`
  stays what ships.
- Golden parity from C, over the whole committed corpus. C has no portable
  directory API, so the spec list is globbed by CMake and written into a
  generated header — which keeps the property the other bindings get from a
  runtime glob: a spec added to the corpus is covered without editing the test.
- Three C ABI unit tests pinning the single-execution contract: the two-call
  idiom, the truncation retry, and a different command abandoning a queued
  response. Each was confirmed to fail with the fix removed.
### Changed

- The CLI reads its `<SYMBOL>.csv` universe through `wickra-data`, the
  ecosystem's own OHLCV reader, and the dependency moved to the crate that
  actually loads candles. `wickra-screener-core` declared it as "Candle + CSV loading
  for the universe data" and no Rust file referenced it; the CLI hand-rolled its
  own parser in a different crate.

  **This changes the accepted CSV format.** The header must now name `timestamp`,
  `open`, `high`, `low`, `close` and `volume`. Columns are matched by name, so
  their order does not matter and extra columns are ignored — the old parser read
  the first six positionally and accepted any header, or none, so a file whose
  columns were in a different order was screened as if they were not. A leading
  UTF-8 byte-order mark, which spreadsheet exports add, is stripped, and a bar
  whose values are not finite or whose high sits below its low is now rejected
  rather than screened. The committed fixtures move from `ts` to `timestamp`, and
  README and `golden/README.md` state the format, which neither did before.

  All six candle-only golden specs read from CSV produce byte-identical reports
  to `golden/expected/*.json`, so no value moved.

### Changed

- Dependabot manages `.github/requirements/` explicitly, with version-update
  pull requests disabled. It edits the hash-locked `.txt` directly and does not
  know which interpreter each lock was resolved against, so a bump lands a
  version the row cannot install — `ci-dev-py39.txt` exists precisely because
  pytest 9 and iniconfig 2.3 require Python 3.10. Regeneration goes through
  `scripts/update-lockfiles.sh`. Security updates stay exempt and still arrive,
  which is the intent: they are judged one at a time. The first, pytest
  GHSA-6w46-j5rx-g56g, proposed 9.0.3 for both files — a downgrade for
  `ci-dev-py3.txt`, already on 9.1.1, and an impossible install for the 3.9 row.
- The pinned uv release in `scripts/update-lockfiles.sh` moves from 0.12.7 to
  0.12.9, with all four checksums read from each archive's own `.sha256` on the
  release rather than carried over.
- `ci-dev-py39.in` caps `pytest<9`. The resolver already picks 8.x for that
  target, but a declared bound makes a hand-edit fail at compile time rather than
  at install time on the 3.9 runner. The lock is byte-identical.

### Security

- CI no longer fetches an unpinned pip before installing the hash-locked
  tooling. `pip install --upgrade pip` reached PyPI without a pin two steps
  before the `--require-hashes` install that exists to avoid exactly that, and
  OpenSSF Scorecard flagged both sites. The runner images ship a pip far newer
  than `--require-hashes` needs, so the upgrade bought nothing.

### Added

- `docs/FEEDS.md`: the whole side-feed model in one page — which of the seven
  families each indicator belongs to, the batch parallel-array shape and the
  singular per-bar `feeds` envelope (and why they differ), the market panel a
  batch scan assembles for itself, the two ways to name a reference series, the
  `breadth` knobs with their defaults, and how to ask a spec what it needs before
  assembling data. Six of the seven families had no page at all: the per-bar
  envelope, order books and derivatives were documented nowhere.
- `ARCHITECTURE.md` gains the workspace navigation table, performance
  characteristics, stability commitments, what is deliberately absent, and the
  known sharp edges — the streaming screener's inability to derive the market
  panel, the C ABI's once-per-delivered-response rule, `fuzz/` being a detached
  workspace, the narrow coverage scope, and the release gate on `wickra-exchange`.
- The governance and security documents carry the sections the main repository
  has: contribution flow and succession in `GOVERNANCE.md`, the actors and a
  threats-and-mitigations table in `THREAT_MODEL.md`, the assurance case,
  secrets management, release verification, support timeline and remediation
  policy in `SECURITY.md`, documentation-first and support expectations in
  `SUPPORT.md`, per-language build instructions and the lockfile policy in
  `CONTRIBUTING.md`, and how to make contact in `MAINTAINERS.md`.

### Changed

- CI rides out transient network failures instead of failing a job that then
  needs a manual re-run: a workflow-level env block (`CARGO_NET_RETRY`, the npm
  fetch-retry pair, `PIP_RETRIES`), a cargo pre-fetch with real backoff in all
  fifteen Rust jobs, and the toolchain-download retry the `wasm` job was missing.
  The block also carries `RUSTFLAGS: -D warnings`, which was previously enforced
  only through clippy.
- Coverage measures both feature sets and the CLI, merged into one report.
  `folded_states` exists twice behind `#[cfg(feature = "parallel")]`, so a
  single-configuration run left the rayon fold neither covered nor counted as
  missing.
- The nightly benchmark runs the sequential path as well as the parallel one.
  `BENCHMARKS.md` described the matrix as covering both; nothing measured the
  second.
- `repo-metadata.toml` names this repository's own site, its discussions URL and
  its Codecov slug, and the GitHub repository has a homepage set. The README's
  Docs badge and closing paragraph, and `docs/README.md`, pointed a reader at
  wickra.org for material that lives in `docs/` and on screener.wickra.org.

### Fixed

- `ARCHITECTURE.md` no longer says `wickra-screener-core` depends on `wickra-data`; the
  CLI does, since the CSV loader moved there.
- `check_readme_links.py` skips `bindings/wasm/pkg-node/`, the wasm-pack output
  the WASM tests load, which carries a generated README.
- CODEOWNERS names an owner GitHub can resolve. It read `* @wickra-lib`, and a
  bare org slug is not a code owner -- GitHub accepts a user, a team
  (`@org/team`) or an email, and reports anything else as an unknown owner. The
  file therefore parsed, showed up in the repository as configured, and requested
  a review on no pull request that has ever been opened here. It names the
  maintainer handle now, which `gh api .../codeowners/errors` resolves with no
  errors. The comment in `repo-metadata.toml` that sent the org slug to
  CODEOWNERS in the first place says what that field is actually for.

### Security

- cargo-deny scans the feature-expanded graph. It was reading the default one,
  which is narrower than what this repository ships: the exchange tree arrives
  under the optional `live` universe feature, so the gate never reached it. Two
  crates crates.io had yanked, `chacha20` and `wnaf`, both below `p256` in that
  tree, sat in `Cargo.lock` while the supply-chain job reported ok. The
  `webpki-roots` licence exception is the same gap seen from the other side --
  its own comment says it exists for the `live` tree, so it was never evaluated
  either. Both yanked crates are now off their withdrawn releases (0.10.2 and
  0.14.1, same APIs), and all four checks pass against the wider graph.

[Unreleased]: https://github.com/wickra-lib/wickra-screener/compare/v0.3.4...HEAD
[0.3.4]: https://github.com/wickra-lib/wickra-screener/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/wickra-lib/wickra-screener/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/wickra-lib/wickra-screener/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/wickra-lib/wickra-screener/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/wickra-lib/wickra-screener/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.9...v0.2.0
[0.1.9]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-screener/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-screener/releases/tag/v0.1.0
