# rustup で入れた RX ツールチェーンの使い方

rustup で CDEF-inc の RX ツールチェーン（rustc 1.101.0 + RX）を
入れた後、RX 向けのプログラムをビルドするまでの手順。

出典: [rx-rust](https://github.com/CDEF-inc/rx-rust) の README（"Writing a program",
"Floating point"）、`test/rust/qemu-demo`、`examples/blinky`、このリポジトリの
`scripts/check-install.sh`。以下のパスは、断りがなければ rx-rust のもの。

## 1. インストールの確認

```sh
rustup toolchain list            # 入れた名前（例: 1.101.0-2026-12-25）。以下 <TC>
rustup run <TC> rustc -V
rustup component list --toolchain <TC> --installed
```

参考: インストールは dist サーバを指定して行う。

```sh
RUSTUP_DIST_SERVER=https://cdef-inc.github.io/rx-rust-dist rustup toolchain install 1.101.0-2026-12-25
```

1.101 のツールチェーン（`1.101.0-2026-12-25` 以降）からは、RX のターゲットが命令セットと FPU ごとに
分かれ、それぞれのビルド済み `core`、`alloc`、`compiler_builtins` がコンポーネント
`rx-core-rxv1`・`rx-core-rxv2f`・`rx-core-rxv3f`・`rx-core-rxv3fd` としてどのプロファイルにも入る。

| ターゲット | デバイス |
|---|---|
| `rxv1-none-elf` | RX100、RXv1（RX62N/63N）。ソフト浮動小数点で IEEE どおり |
| `rxv2f-none-elf` | RX200、RX23T/24T、RX64M、RX71M、RX72T |
| `rxv3f-none-elf` | RX66T、RX660（DFPU なしの RXv3） |
| `rxv3fd-none-elf` | RX72M/72N/66N。RX74N/74M は `-C target-cpu=rxv3e` を足す |

f の付くターゲットは FPU（rxv3fd は DFPU も）を使い、`flush-denormals` が既定で有効
（非正規化数はゼロになる）。非正規化数まで IEEE どおりにしたいコードは `rxv1-none-elf`
か `-C target-feature=-flush-denormals` を使う。`rx-none-elf`（コンポーネント `rx-core`）は
非推奨で、1.101 のツールチェーンには今までどおり入るが、1.102 では無くなる。

`1.100.0-2026-11-18` 以降は、`rx-none-elf` 用のビルド済み `core`、`alloc`、
`compiler_builtins`（コンポーネント `rx-core`）がどのプロファイルにも入る。
installed の一覧に `rx-core` があることを確かめる。

`1.100.0-2026-11-17` 以前のツールチェーンには `rx-core` がなく、4 章の
`-Zbuild-std` と `RUSTC_BOOTSTRAP=1` が必須になる。そのときは `rust-src` も要る。

### どのツールチェーンが RX 用か

`rustup toolchain list` には名前しか出ず、`1.101.0-2026-12-25` は公式の
ツールチェーンと見分けがつかない。RX 用かどうかは rustc に聞く。

```sh
rustc +<TC> -V                                # 末尾に (CDEF-inc RX fork)
rustc +<TC> --print target-list | grep '^rx' # rx-none-elf（1.101 からは rxv1-none-elf なども）が出る
```

入れたツールチェーンを一度に調べるには:

```sh
for t in $(rustup toolchain list | cut -d' ' -f1); do
  printf '%-45s %s\n' "$t" "$(rustc +$t -V)"
done
```

PowerShell では:

```powershell
rustup toolchain list | ForEach-Object {
  $t = ($_ -split ' ')[0]
  "{0,-45} {1}" -f $t, (rustc "+$t" -V)
}
```

`(CDEF-inc RX fork)` が付いた行が RX 用。

### 見分けやすい別名を付ける

rustup は dist サーバのツールチェーンに `X.Y.Z-日付` 以外の名前を許さない。
一覧で見分けたいときは、入れた後に `rx-` で始まる別名をリンクで足す。

```sh
rustup toolchain link rx-2026-12-25 "$(rustc +1.101.0-2026-12-25 --print sysroot)"
```

PowerShell では `rustup toolchain link rx-2026-12-25 (rustc +1.101.0-2026-12-25 --print sysroot)`。

- `rustup toolchain list` に `rx-2026-12-25` が並び、`cargo +rx-2026-12-25 build` で使える。
- 別名は中身を共有するだけなので、コンポーネントの追加
  （`rustup component add ... --toolchain`）と削除は元の名前で行う。別名には
  `--toolchain` が使えない。
- 別名はその PC にしかない。リポジトリに置く `rust-toolchain.toml` には元の名前を書く。
- 元のツールチェーンを消したら、別名も `rustup toolchain uninstall rx-2026-12-25` で消す。
  消すのはリンクだけ。

## 2. プロジェクトでツールチェーンを選ぶ

プロジェクトのディレクトリで次のどちらかを行う。

```sh
rustup override set <TC>
```

またはプロジェクト直下に `rust-toolchain.toml` を置く。

```toml
[toolchain]
channel = "<TC>"
```

一回だけなら `cargo +<TC> build` でもよい。

## 3. プロジェクトの構成

`test/rust/qemu-demo`（QEMU、RX62N）と `examples/blinky`（AP-RX72M-0A）が
雛形になる。

```
my-app/
├── .cargo/config.toml
├── Cargo.toml
├── build.rs
├── memory.x
└── src/main.rs
```

### `.cargo/config.toml`

デバイスに合うターゲットを選ぶ（1 章の表）。RX72M なら:

```toml
[build]
target = "rxv3fd-none-elf"

[target.rxv3fd-none-elf]
# RX74N / RX74M は "-C", "target-cpu=rxv3e" を足す
rustflags = ["-C", "link-arg=-Tlink.x"]
```

QEMU の RX62N なら `rxv1-none-elf`（FPU を使うなら rustflags に `"-C", "target-feature=+fpu,+flush-denormals"`）。

1.100 のツールチェーン（ターゲットは `rx-none-elf` だけ）では:

```toml
[build]
target = "rx-none-elf"

[target.rx-none-elf]
# target-cpu: QEMU の RX62N は rxv1、RX72M は rxv3、RX74N / RX74M は rxv3e
rustflags = ["-C", "link-arg=-Tlink.x", "-C", "target-cpu=rxv3"]
```

`[unstable] build-std` は書かない。書いても `RUSTC_BOOTSTRAP` なしでは cargo が
黙って無視し、ビルド済みの `core` を使う。

### `Cargo.toml`

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2024"

[dependencies]
# rx-rust リポジトリのクレート。rev を固定する。
rx-rt = { git = "https://github.com/CDEF-inc/rx-rust", rev = "<commit>" }
# ボード用 HAL を使う場合（PAC を含む）。チップの feature を一つだけ選ぶ:
# rx72-hal は rx72m / rx72n、rx74-hal は rx74m / rx74n。
# rx72-hal = { git = "https://github.com/CDEF-inc/rx-rust", rev = "<commit>", features = ["rx72m"] }

[[bin]]
name = "my-app"
test = false
bench = false

[profile.release]
opt-level = "s"
debug = true
```

- **git 依存:** rx-rust が非公開のリポジトリなら、cargo がそのリポジトリを取得できる認証が要る（`net.git-fetch-with-cli = true` で git の認証を使うなど）。
- **HAL:** HAL の PAC は e² studio の `.sfrx` ファイルから生成する（`docs/NOTES-hal.md`）。PAC にデバッグ情報を付けるとビルドに 10 分以上かかるので、`examples/blinky/Cargo.toml` のように `[profile.*.package.rx72-pac] debug = false` を付ける（RX74 なら `rx74-pac`）。
- **クレート名:** 実際の名前は `rx72-hal` / `rx72-pac` と `rx74-hal` / `rx74-pac`。`rx72m-hal` のようにチップ名を付けた名前のクレートはない。チップは feature で選ぶ。

### `build.rs`

`memory.x` を rx-rt の `link.x` から見えるリンカ探索パスに置く。

```rust
fn main() {
    let out = std::path::PathBuf::from(std::env::var_os("OUT_DIR").unwrap());
    std::fs::copy("memory.x", out.join("memory.x")).unwrap();
    println!("cargo:rustc-link-search={}", out.display());
    println!("cargo:rerun-if-changed=memory.x");
}
```

### `memory.x`（QEMU の RX62N の例）

```
MEMORY
{
  RAM (rwx) : ORIGIN = 0x00000004, LENGTH = 96K - 4
  ROM (rx)  : ORIGIN = 0xFFF80000, LENGTH = 512K
}
```

ボードの値は `examples/*` の `memory.x` を参照する。

### `src/main.rs`

`#![no_std]` / `#![no_main]` で、エントリは rx-rt が用意する。
`test/rust/qemu-demo/src/main.rs` と `examples/blinky/src/main.rs` を参照。

`#![feature(...)]` は書かない。`asm!`、RX のターゲット機能（`#[target_feature]`、
`cfg(target_feature = "fpu")` など）、C の可変長引数の定義は、このツールチェーンでは
安定版の機能なので feature ゲートは要らない。`RUSTC_BOOTSTRAP` なしで
`#![feature]` を書くとエラーになる。古い版で付けていた
`#![feature(asm_experimental_arch)]` と `#![feature(c_variadic_experimental_arch)]`
は消す。

## 4. ビルド

```sh
cargo build --release
```

- **ビルド済みの core:** ターゲットごとに、その命令セットと FPU 向けにビルドしてある（`rx-none-elf` のものは RXv1 のコード）。自分のクレートのコードは `target-cpu` と `target-feature` に従う。
- **ツールチェーンを替えたとき:** 前の版でビルドしたものは混ぜられないので、一度 `cargo clean` する。
- **core もソースからビルドしたい場合:** `target-cpu` に合わせた `core` が欲しいときは `-Zbuild-std` を使う。不安定なオプションなので `RUSTC_BOOTSTRAP=1` と `rust-src` が要る（`1.100.0-2026-11-17` 以前はこの方法しかない）。

  ```sh
  rustup component add rust-src --toolchain <TC>
  RUSTC_BOOTSTRAP=1 cargo build --release -Zbuild-std=core -Zbuild-std-features=compiler-builtins-mem
  ```

  PowerShell の場合:

  ```powershell
  $env:RUSTC_BOOTSTRAP = 1; cargo build --release -Zbuild-std=core -Zbuild-std-features=compiler-builtins-mem
  ```

- **リンカ:** ツールチェーン付属の `rust-lld` を使う。GNU binutils は要らない。
- **ビルドスクリプト:** ホストの C コンパイラ / リンカが要る。Windows では MSVC のリンカ（Visual Studio Build Tools）。
- **出力:** `target/rxv3fd-none-elf/release/my-app`（`target/<ターゲット>/release/my-app`）。

## 5. 付属ツール

`qemu-system-rx`、`lldb`、`ld.lld`、`llvm-objdump` などのツールは sysroot の
`bin` にある。rustup のプロキシ経由では PATH に入らないので、自分で足す。

```sh
export PATH="$(rustup run <TC> rustc --print sysroot)/bin:$PATH"
llvm-objdump -d target/rxv3fd-none-elf/release/my-app
qemu-system-rx -cpu help
```

PowerShell の場合:

```powershell
$env:PATH = "$(rustup run <TC> rustc --print sysroot)\bin;$env:PATH"
```

## 6. 補足

- **C 関数名:** RX では先頭に `_` が付く（`extern "C" fn add_mul` → `_add_mul`）。
- **浮動小数点:** f の付くターゲットは FPU（rxv3fd は DFPU も）を使い、非正規化数は ±0 になる（`flush-denormals`）。`rxv1-none-elf` と `rx-none-elf` は soft-float で、FPU を使うには rustflags に `"-C", "target-feature=+fpu,+flush-denormals"` を足す。詳細は rx-rust の README の "Floating point"。
- **コードサイズ:** `-C target-feature=+relax` でリンカ緩和が効き、`.text` が約 3 % 減る。
- **ABI:** ターゲットと ABI の説明は CDEF-inc/rust の `src/doc/rustc/src/platform-support/rx-none-elf.md`。
