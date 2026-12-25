# rx-rust-dist

A rustup dist server for the [rx-rust](https://github.com/CDEF-inc/rx-rust) toolchain: Rust for Renesas RX (`rxv1-none-elf`, `rxv2f-none-elf`, `rxv3f-none-elf`, `rxv3fd-none-elf`), for x86-64 Linux and x86-64 Windows. rustup installs it next to your other toolchains.

> **This is not an official Rust release.** CDEF, Inc. builds it from [CDEF-inc/rust](https://github.com/CDEF-inc/rust), a fork of [rust-lang/rust](https://github.com/rust-lang/rust) that adds the RX target. The Rust project does not make it, endorse it or support it. Report problems here or in [rx-rust](https://github.com/CDEF-inc/rx-rust/issues), not to the Rust project.

## Install

Set `RUSTUP_DIST_SERVER` for the install only, and name the toolchain with its date (the list is in [Toolchains](#toolchains)):

```bash
RUSTUP_DIST_SERVER=https://cdef-inc.github.io/rx-rust-dist rustup toolchain install 1.101.0-2026-12-25
```

In PowerShell:

```powershell
$env:RUSTUP_DIST_SERVER = "https://cdef-inc.github.io/rx-rust-dist"
rustup toolchain install 1.101.0-2026-12-25
Remove-Item Env:RUSTUP_DIST_SERVER
```

- Do not set `RUSTUP_DIST_SERVER` for good. While it is set, rustup looks for official toolchains (`rustup update stable`) on this server too, and fails.
- Using the toolchain does not need the variable: `cargo +1.101.0-2026-12-25 build`, or a `rust-toolchain.toml`:

  ```toml
  [toolchain]
  channel = "1.101.0-2026-12-25"
  ```

  If the toolchain is not installed, rustup tries to fetch it from the official server, where it does not exist: the build stops with an error, and you install it as above.
- To remove it: `rustup toolchain uninstall 1.101.0-2026-12-25`.

## Build for RX

From the 1.101 toolchain on (`1.101.0-2026-12-25`), there is one RX target per instruction set and FPU, each with its prebuilt `core`, `alloc` and `compiler_builtins` (an `rx-core-*` component, in every profile):

| Target | Component | Devices |
|---|---|---|
| `rxv1-none-elf` | `rx-core-rxv1` | RX100; RXv1 parts (RX62N/63N); soft-float, IEEE-exact |
| `rxv2f-none-elf` | `rx-core-rxv2f` | RX200, RX23T/24T, RX64M, RX71M, RX72T |
| `rxv3f-none-elf` | `rx-core-rxv3f` | RX66T, RX660 (RXv3 without the DFPU) |
| `rxv3fd-none-elf` | `rx-core-rxv3fd` | RX72M/72N/66N; RX74N/74M with `-C target-cpu=rxv3e` |

The `f` targets use the FPU (and on `rxv3fd`, the DFPU) with `flush-denormals` on: denormals become zero. Code that needs IEEE-exact denormals uses `rxv1-none-elf` or `-C target-feature=-flush-denormals`.

```bash
cargo +1.101.0-2026-12-25 build --release --target rxv3fd-none-elf
```

`rx-none-elf` (component `rx-core`) is deprecated: the 1.101 toolchain still has it, unchanged, and the 1.102 one will not.

From `1.100.0-2026-11-18` on, the toolchain has a prebuilt `core`, `alloc` and `compiler_builtins` for `rx-none-elf` (the `rx-core` component, in every profile). They are built for RXv1, so they run on every RX core; your crate's own code follows its `target-cpu`. Inline assembly (`asm!`), c-variadic definitions and the RX target features (`fpu`, `dfpu`, `rxv2`, `rxv3`, `rxv3e`, `flush-denormals`, `relax`) are stable in this toolchain. A plain build works, with no `RUSTC_BOOTSTRAP`:

```bash
cargo +1.100.0-2026-11-18 build --release --target rx-none-elf
```

To build `core` from source for your `target-cpu` instead, use `-Zbuild-std`. It is unstable, so on this stable-channel toolchain it needs `RUSTC_BOOTSTRAP=1`:

```bash
RUSTC_BOOTSTRAP=1 cargo +1.100.0-2026-11-18 build --release --target rx-none-elf -Zbuild-std=core
```

Older toolchains (up to `1.100.0-2026-11-17`) have no prebuilt `core`: they need `-Zbuild-std` and `RUSTC_BOOTSTRAP=1`, and `#![feature(asm_experimental_arch)]` for `asm!`.

rx-rust's README covers the rest: linker scripts, start-up code, the calling conventions, QEMU and the boards. [docs/rustup-ja.md](docs/rustup-ja.md) (in Japanese) walks through a new project with this toolchain, from the install to the build and the bundled tools.

## Toolchains

A toolchain is named after the Rust release that rustc is based on and the date of the rx-rust release: `1.101.0-2026-12-25` is rx-rust's [toolchain-2026-12-25](https://github.com/CDEF-inc/rx-rust/releases/tag/toolchain-2026-12-25), based on Rust 1.101.0. rustup does not allow other names, and the official server has no toolchain of that name: an official `1.101.0` is dated the day it came out.

`rustc -V` says which one you have: `rustc 1.101.0 (43d0f3edb 2026-12-25) (CDEF-inc RX fork)`.

`rustup toolchain list` shows only the names, so `1.101.0-2026-12-25` looks like an official toolchain there. To see which installed toolchains are for RX, ask each rustc:

```bash
for t in $(rustup toolchain list | cut -d' ' -f1); do
  printf '%-45s %s\n' "$t" "$(rustc +$t -V)"
done
```

The RX ones end in `(CDEF-inc RX fork)`, and `rustc +TC --print target-list` lists the RX targets for them (`rxv1-none-elf` and the rest; `rx-none-elf` before 1.101). In PowerShell: `rustup toolchain list | ForEach-Object { $t = ($_ -split ' ')[0]; "{0,-45} {1}" -f $t, (rustc "+$t" -V) }`.

For a name that stands out in the list, link an alias after the install:

```bash
rustup toolchain link rx-2026-12-25 "$(rustc +1.101.0-2026-12-25 --print sysroot)"
```

Then `cargo +rx-2026-12-25 build` works too. The alias shares the files: add or remove components with the original name (an alias takes no `--toolchain`), and keep the original name in a `rust-toolchain.toml` you commit, since the alias exists only on your machine. After uninstalling the toolchain, `rustup toolchain uninstall rx-2026-12-25` removes the alias (only the link).

The toolchains and their components are in [Releases](https://github.com/CDEF-inc/rx-rust-dist/releases).

## Components

| Component | What | Profile |
|---|---|---|
| `rustc` | rustc, rust-lld, rust-lldb and rustc's LLDB formatters | minimal |
| `rust-std` | the host's standard library, for build scripts and proc macros | minimal |
| `rx-core-rxv1`, `rx-core-rxv2f`, `rx-core-rxv3f`, `rx-core-rxv3fd` | the prebuilt `core`, `alloc` and `compiler_builtins` of `rxv1/rxv2f/rxv3f/rxv3fd-none-elf` (from the 1.101 toolchain) | minimal |
| `rx-core` | `rx-none-elf`'s prebuilt `core`, `alloc` and `compiler_builtins` (RXv1 code; from `1.100.0-2026-11-18`; deprecated, the last release with it is the 1.101 one) | minimal |
| `cargo` | cargo | minimal |
| `rust-src` | the library sources, for `-Zbuild-std` | minimal |
| `llvm-tools` | `ld.lld`, `llvm-objdump`, `llvm-objcopy`, `llvm-nm`, ... and the same as `rx-elf-*` | default |
| `rx-qemu` | `qemu-system-rx` ([CDEF-inc/qemu](https://github.com/CDEF-inc/qemu): RXv1, v2, v3, v3e) and its libraries | default |
| `rx-lldb` | `lldb` with RX support | default |

`rustup toolchain install` installs the default profile. `--profile minimal` leaves out the last three, and `rustup component add rx-qemu --toolchain ...` adds one later.

The commits the toolchain was built from (`VERSIONS`) and its SBOMs are in `share/doc/rx-toolchain/` of the toolchain (`rustc --print sysroot`). So are the licenses, from toolchain releases after 2026-11-18: the Rust project's (`COPYRIGHT`, `LICENSE-APACHE`, `LICENSE-MIT`) and llvm-project's (`LICENSE.TXT`) with `rustc`, QEMU's GPL-2.0 (`COPYING.QEMU`) with `rx-qemu`. From the releases after 2026-12-01, `THIRD_PARTY_LICENSES` (every component of the toolchain, with its copyright notices and license texts) is there too, with `rustc`.

## How it is made

[`dist.yml`](.github/workflows/dist.yml) does not build the compiler: it takes the archives of an [rx-rust release](https://github.com/CDEF-inc/rx-rust/releases), which rx-rust's CI built and tested.

1. `scripts/build.sh` splits each archive into the components (`scripts/split.py`), in the format rustup installs. Every file of the archive goes into one component.
2. `scripts/check-install.sh` installs the toolchain with rustup from a local server, on Linux and Windows. It checks `rustc -V`, builds a `no_std` crate for `rx-none-elf` without `RUSTC_BOOTSTRAP` on the prebuilt `core` and again with `-Zbuild-std=core`, links it with `ld.lld`, and starts `qemu-system-rx` and `lldb`.
3. When publishing, the tarballs go to a release of this repository named after the toolchain. The channel manifest (`dist/DATE/channel-rust-VERSION.toml`) goes to the `gh-pages` branch, which GitHub Pages serves.

To publish an rx-rust release: Actions > dist > Run workflow, with the release's tag and "publish" ticked.

## Licenses

Each component of a toolchain keeps its own license: Rust and LLVM under theirs, QEMU under GPL-2.0, libxml2 (in LLDB) under MIT. The SBOMs list them.
