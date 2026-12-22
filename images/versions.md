# The CI images: what is in each, and why that version

Every version is an `ARG` at the top of [`Dockerfile`](Dockerfile). A downloaded
binary is checked against a SHA-256 hash, per architecture, kept beside its
version; bump the version and both hashes together. Surveyed from the
workflows of core, runtime, comline-typescript, simulator, playground and
specification. Why Debian: [`../docs/base-choice.md`](../docs/base-choice.md).

| Image | Jobs | Rust | Also in it |
|---|---|---|---|
| `ci-bench` | the instruction-count benchmarks (core, runtime) | stable 1.99.1, minimal | valgrind, gungraun-runner 0.20.2, iai-callgrind-runner 0.16.1, python3, python3-yaml, gh |
| `ci-fuzz` | the cargo-fuzz jobs (core, runtime) | nightly-2026-11-10, minimal | cargo-fuzz 0.13.2, gh, python3 (the Observatory `report-fuzz` action) |
| `ci-wasm` | the WebAssembly build (simulator, playground), core's `ir_only` job | stable 1.99.1, minimal, `wasm32-unknown-unknown`, `wasm32-wasip1` | wasm-bindgen 0.2.127, wasm-pack 0.15.1, binaryen, jq, clang (C sources compiled for wasm32: tree-sitter, psm) |
| `ci-tools` | cue, cbindgen and the musl build (runtime, specification) | stable 1.99.1, minimal, the musl target | cue v0.17.1, cbindgen 0.29.2, musl-tools, make, jq |
| `ci-flatpak` | the sandbox tests of the VSCodium extension (comline-vscode's `flatpak.yml`), amd64 only | none | flatpak, bubblewrap, xdg-dbus-proxy, dbus-daemon, procps, ostree; Flathub's `com.vscodium.codium` and its runtime `org.freedesktop.Sdk//26.08` |

The four Rust images have, from the base: git, ca-certificates, zstd (for
`actions/cache`), and `build-essential` (rustc links with `cc`). `ci-flatpak` has
the base only (git, ca-certificates, zstd): it builds nothing.

## Base

| | Version | Why |
|---|---|---|
| debian trixie-slim | `sha256:a72b4433de1c...` | Debian 13, the stable release; the multi-arch index digest. Renovate bumps it. |
| apt snapshot | `20261112T000000Z` | `DEBIAN_SNAPSHOT` in the Dockerfile: the one date every apt package is pinned to (snapshot.debian.org, which also serves `trixie-updates` and `trixie-security` for that timestamp). A rebuild gives the same package set. Bump it together with the base digest, never to a date before the base image's. The snapshot is tried on snapshot.debian.org, then its CDN snapshot-cloudflare.debian.org (identical content). There is no deb.debian.org fallback: it holds today's archive, not the snapshot's. |

On that date the apt packages are Debian's: valgrind 3.24.0, glibc 2.41,
python3 3.13.5, python3-yaml 6.0.2-1+b2, git 2.47.3. The smoke test prints the rest.

## Rust

| Tool | Version | Why |
|---|---|---|
| rustup | 1.29.3 | Current. `rustup-init` is checked against its published hash. |
| stable toolchain | 1.99.1 | Current stable when the images were built (2026-11-12). Default toolchain, also reachable as `stable`, in `ci-bench`, `ci-wasm`, `ci-tools`. No components: `clippy`, `rustfmt`, `llvm-tools-preview` are not in these images (a job that needs one runs `rustup component add`, or a `rust-toolchain.toml` that names it does). runtime's `rust-toolchain.toml` pins 1.98.0 and core's says `stable`: bump runtime's to match, or it downloads 1.98.0 at job time. |
| nightly toolchain | nightly-2026-11-10 | cargo-fuzz needs nightly (core and runtime `fuzz.yml`). Dated, so the image does not move under the jobs; default in `ci-fuzz`, also reachable as `nightly`. No components: `cargo fuzz build` and `run` need only the sanitizer runtime that comes with the toolchain's `rust-std`, not `rust-src` or `llvm-tools-preview` (those are for `cargo fuzz coverage` and `--build-std`). `stable` is not in `ci-fuzz`. |
| beta, 1.82.0, miri | not included | Moving or one-off toolchains (the `beta` leg of the toolchain matrix, specification's MSRV check, runtime's `ffi_miri` job) are installed by the job: `rustup toolchain install beta --profile minimal`. |
| targets | `wasm32-unknown-unknown` and `wasm32-wasip1` in `ci-wasm`; `x86_64-unknown-linux-musl` (`aarch64-...` on arm64) in `ci-tools` | `wasm32-unknown-unknown` is the browser build (simulator, playground). `wasm32-wasip1` is for core's `ir_only` job (`build_test.yml`), which runs `cargo build -p comline-core --no-default-features --target wasm32-wasip1` (and the same for `wasm32-unknown-unknown`): the IR without a parser must compile for WASI. Both are `rust-std` only, no runtime (wasmtime, wasmer) is in the image, so it builds for WASI but cannot run the result. |

## Tools

| Tool | Image | Version | Source | Why |
|---|---|---|---|---|
| iai-callgrind-runner | bench | 0.16.1 | release binary | Must equal the `iai-callgrind` library: `=0.16.1` in runtime's `runtime/core/Cargo.toml` and `runtime/ffi/bench/Cargo.toml`, and 0.16.1 in its `Cargo.lock`. Its bench workflow sets `IAI_CALLGRIND_RUNNER_VERSION: 0.16.1`. It goes when runtime moves to Gungraun, as core has. |
| gungraun-runner | bench | 0.20.2 | release binary | iai-callgrind's new name. Must equal the `gungraun` library, `=0.20.2` in core's `core/Cargo.toml`: langsframew's bench actions build the runner, in about a minute, when the image's is another version. |
| valgrind | bench | Debian's, 3.24.0 | apt (snapshot) | Ubuntu 24.04's was 3.22, so instruction counts differ from the hosted runners' by up to 0.44% (see base-choice.md): the baselines are re-recorded on this image. Needs a container started with `--security-opt seccomp=unconfined`. |
| python3 | bench | Debian's | apt (snapshot) | `.github/scripts/bench-report.py` in runtime's bench workflow, and `bench-check.sh` here. |
| python3-yaml | bench | Debian's, 6.0.2-1+b2 (PyYAML 6.0.2, with libyaml) | apt (snapshot) | `bench-report.py` reads the ledger of accepted regressions, `accepted-regressions.yaml`, which langsframew's observatory reads too (it reads no TOML). |
| cargo-fuzz | fuzz | 0.13.2 | `cargo install --locked` | `CARGO_FUZZ_VERSION` in core's and runtime's `fuzz.yml`. Only an amd64 binary is released, so it is built for both architectures. |
| cbindgen | tools | 0.29.2 | `cargo install --locked` | `CBINDGEN_VERSION` in runtime's `build_test.yml`, and `runtime/ffi/cbindgen.toml`: `comline.h` is generated with exactly this one. No release binaries. |
| cue | tools | v0.17.1 | release binary | `CUE_VERSION` in runtime's `build_test.yml` and specification's `check.yml`; runtime's `conformance/spec/cue.mod/module.cue` is kept in step with it. |
| musl-tools (`musl-gcc`), make, jq | tools | Debian's | apt (snapshot) | The musl target; the generated-code Makefiles; JSON in the checks. |
| wasm-bindgen-cli | wasm | 0.2.127 | release binary (musl) | Must equal `wasm-bindgen` in simulator's `Cargo.lock` (0.2.127). playground has no `Cargo.lock` (`wasm-bindgen = "0.2"` in `wasm/Cargo.toml`), and builds the simulator at the commit its `app/yarn.lock` pins; wasm-pack fetches its own matching wasm-bindgen if the one on `PATH` differs. Bump with simulator's lockfile. |
| wasm-pack | wasm | 0.15.1 | release binary (musl) | Current. playground's `deploy.yml` installs the latest at job time. |
| binaryen (`wasm-opt`) | wasm | Debian's (the snapshot's) | apt (snapshot) | simulator's `ci.yml` and `reports.yml`, playground's `deploy.yml`. Ubuntu 24.04's was version 108; Debian trixie's is newer. |
| jq | wasm | Debian's | apt (snapshot) | simulator's wasm-bindgen version check. |
| gh | bench, fuzz | 2.103.3 | release binary | The fuzz, nightly and CI workflows use `gh issue` and `gh api`, which a job container does not have. |

### Flatpak

| What | Version | Why |
|---|---|---|
| flatpak, bubblewrap, xdg-dbus-proxy, dbus-daemon, procps | Debian's (the snapshot's) | The sandbox under test is Flatpak's; `dbus-run-session` (dbus-daemon) is the session bus `flatpak-spawn --host` talks to; `pgrep`/`pkill` (procps) are what the tests run on the "host". Debian's flatpak is 1.16, newer than Ubuntu 24.04's 1.14 the VM ran. ostree is only for pruning what an update leaves in the repository. |
| Flathub remote | `flathub.flatpakrepo`, SHA-256 `FLATHUB_REPO_SHA256` | The remote's file carries Flathub's signing key; it is hash-checked like a release binary. |
| `com.vscodium.codium` | `VSCODIUM_COMMIT` (Flathub's build of 2026-11-10) | The real app with the permissions Flathub gives it, as a system installation. An exact commit, so the image says which build the tests ran on, and a new Flathub build is a reviewed change here. Recorded in `/etc/ci-flatpak/vscodium-commit` and an image label. |
| `org.freedesktop.Sdk//26.08` | `RUNTIME_COMMIT` (2026-10-26) | The runtime VSCodium's manifest names (`runtime=org.freedesktop.Sdk/x86_64/26.08`); 659 MB to download, 1.8 GB installed, which is most of the image. Recorded in `/etc/ci-flatpak/runtime-commit`. |

How the commits are installed (`images/flatpak-install.sh`): Flatpak installs the
ref as Flathub has it now, `flatpak update --commit` moves it to the pinned commit
(Flathub keeps the history of a ref, so this is a downgrade the day a newer build
exists), and `ostree prune` drops the objects only the newer build had. ostree's
own `pull REF@COMMIT` would fetch it directly, but Flathub's CDN answers HTTP 403
to the `ostree` client's user agent (`libostree/...`) and lets flatpak's through.
No dependencies and no related refs are installed: no GL, locale or codec
extensions, because nothing opens a window.

To bump them, find the commits:

```sh
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-info --user flathub com.vscodium.codium                      # Commit:
flatpak remote-info --user flathub runtime/org.freedesktop.Sdk/x86_64/26.08  # Commit: (the runtime the app names)
```

and change `VSCODIUM_COMMIT` and `RUNTIME_COMMIT` (and `RUNTIME_REF` when the app
moves to a new runtime branch) in the Dockerfile. `flatpak remote-info --log`
lists the older commits of a ref. The smoke test fails if the app lost
`--filesystem=host` or `--talk-name=org.freedesktop.Flatpak`, the two permissions
comline-vscode's host mode relies on.

Why root and `--privileged`: a job container runs as root with the runner's
workspace mounted, and Flatpak needs no helper process as root. bubblewrap
creates namespaces and mounts a fresh `/proc` in the sandbox, which Docker's
default seccomp profile and masked `/proc` paths refuse, so the container is
started with `--privileged`. `images/flatpak-sandbox-check.sh` proves the whole
chain in the image's own build: Electron as Node in the sandbox, and the sandbox
starting a program on the "host" (the container) through `flatpak-spawn --host`.

Not in any image: Node (GitHub mounts its own into a job container for
actions; a job that runs `node` in a step uses `actions/setup-node`), curl and
unzip (only a build stage has curl), `pkg-config`, xz-utils.

## Reproducible builds

Building an unchanged image again gives the same digest, so a merge to `main`
that touches no input publishes no new digest and Renovate opens no bump pull
requests in the consuming repositories. A digest changes only when an input
does:

- **Base image**: `BASE_IMAGE`, by digest.
- **apt packages**: `DEBIAN_SNAPSHOT`, one snapshot.debian.org date.
- **Downloaded files**: every version `ARG`, each with its SHA-256 hash per
  architecture, checked before use. The Rust toolchains are exact versions
  (`RUST_STABLE`, `RUST_NIGHTLY`); cargo-fuzz and cbindgen are `--locked`.
- **Timestamps**: `SOURCE_DATE_EPOCH` is the date of `DEBIAN_SNAPSHOT`
  (`images/source-date-epoch.sh`), and every image is exported with BuildKit's
  `rewrite-timestamp=true`, so no file or history entry carries the build's
  clock. BuildKit itself is pinned by digest in `build.yml`, because the layers'
  compression comes from it.
- **Labels**: static. There is no `org.opencontainers.image.revision`; the
  commit a digest was built from is in its build provenance attestation.
- **Build leftovers**: what varies between two runs is not left in the image:
  `/var/log`, `/var/cache/apt`, `/var/lib/apt/lists`, the ldconfig and debconf
  caches, compiled Python (`*.pyc`), and what rustup and cargo downloaded
  (`images/apt-install.sh`, `images/rustup.sh`). rustup's list of installed
  components (`lib/rustlib/components`) is written in a different order each
  run, so it is sorted. The `cargo install` binaries (cargo-fuzz, cbindgen)
  came out identical on both architectures without path remapping, so none is
  applied.
- **Tools of the build**: BuildKit (`driver-opts` in `build.yml`) and the
  Dockerfile frontend (`# syntax=` line) are pinned by digest.

The `build` job of a pull request checks it: it builds each image twice, with no
cache, exports both as OCI archives and fails if their manifest digests differ,
printing the files that differ (`images/oci-diff.py`). On `main`, `publish`
pushes each architecture by digest (the same manifest as before is no new
push), and `merge and attest` leaves `:latest`, the index and the attestation
alone when the per-architecture manifests are the ones `:latest` already has,
and only adds the `sha-` tags to it.

`DEBIAN_SNAPSHOT` must not be later than the time of the build:
`rewrite-timestamp` only lowers modification times, so files made earlier than
`SOURCE_DATE_EPOCH` would keep the build's clock. `images/source-date-epoch.sh`
fails when the date is in the future.

A change to any input above, to a script in `images/`, or to the Dockerfile, is a
new digest, as it should be.

## Size

From the first build (pull request #3, `Image size` step of each build job). The
compressed size is the sum of the image's layers as `docker buildx` exports
them (gzip), which is what a pull transfers; the `merge and attest` job of a
publish run prints the registry's own figure.

| Image | amd64 compressed | amd64 uncompressed | arm64 compressed | arm64 uncompressed |
|---|---:|---:|---:|---:|
| `ci-bench` | 449.7 MB | 1260 MB | 389.7 MB | 1129 MB |
| `ci-fuzz` | 402.6 MB | 1115 MB | 359.0 MB | 1020 MB |
| `ci-wasm` | 442.5 MB | 1253 MB | 400.1 MB | 1161 MB |
| `ci-tools` | 467.5 MB | 1354 MB | 402.3 MB | 1183 MB |
| `ci-flatpak` | 941 MB (pull request #8) | 2571 MB | none | none |

(For comparison, the ci-rust image was about 2.9 GB uncompressed on amd64.)
