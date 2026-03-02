# Issue #152892: `fmt::Arguments::as_statically_known_str` optimizes poorly

> `fmt::Arguments::as_statically_known_str` を使った高速化分岐で、最終アセンブリに不要に見える命令や分岐が残る最適化問題。

**Issue URL:** https://github.com/rust-lang/rust/issues/152892
**Labels:** `A-LLVM`, `T-compiler`, `T-libs`, `A-fmt`, `C-optimization`

---

## TL;DR

この issue は、`fmt::Arguments` から「この文字列はコンパイル時に確定しているか」を判定して高速経路に入る仕組みが、最終的な機械語で期待どおりに削ぎ落とされない、という話です。

期待される姿は「`None` しか返らないと分かるなら、分岐や計算は消える」です。実際には、`-Copt-level=3` でも `foo` に `mov` や `shr` の命令が残っています。また、issue コメントの再現例では `Thing.write_fmt(a)` 側に条件分岐が残ります。

なぜ困るかというと、`core::fmt` の高速パスは「静的に分かるときだけ軽い処理をする」ために入っているので、そこで余計な命令が残ると最適化の狙い（コードサイズ・実行コスト低減）が削られるからです。

大まかな場所は、ライブラリ側では `library/core/src/fmt/mod.rs` の `Arguments::as_statically_known_str` と `Write::write_fmt`、コンパイラ側では codegen 後に LLVM 最適化を走らせる `rustc_codegen_llvm` の経路です。issue コメントでは、LLVM の InstCombine パスが関係すると指摘されています。

### issueのコード例・出力の解説（あれば必ず含める）

issue の最小再現コードは次です。

```rust
#![feature(fmt_internals)]
#![expect(internal_features)]

#[unsafe(no_mangle)]
fn foo(a: std::fmt::Arguments<'_>) -> Option<&str> {
    a.as_statically_known_str()
}
```

このコードがやりたいことは「`fmt::Arguments` から、静的に確定している文字列なら `Some(&'static str)`、そうでなければ `None` を返す」です。reporter は、このケースでは `None` に畳み込まれてほしいと述べています。

issue 本文のアセンブリでは `foo` に `mov rdx, rsi` と `shr rdx` が残っています。これは「戻り値を `None` にするだけ」に比べると余計な値計算が残っている状態です。

コメントの `via_fn` / `via_method` 比較では、`via_method` にだけ `test cl, 1` と `jne` が見えます。これは `write_fmt` 側の高速経路判定（`as_statically_known_str` の結果）に由来する分岐が消え切っていないことを示しています。

---

## 鳥の目 — コンパイラ全体の中での位置づけ

この issue は「`fmt` のAPI実装」だけの問題ではなく、最終的には LLVM 最適化段での結果として観測されています。つまり、コンパイラ工場で言うと「前工程で組み立てた判定ロジックが、後工程の最適化機械で完全に単純化されない」タイプです。

`rustc-dev-guide` の `overview.md` と `backend/codegen.md` の説明どおり、Rust のコードは MIR から LLVM IR に下げられ、そこで LLVM のパス群が最適化します。本 issue のラベルが `A-LLVM` なのも、この最終段の振る舞いが論点であることと一致します。

```mermaid
graph LR
    A[User Rust code] --> B[Parsing and HIR]
    B --> C[Type check and MIR]
    C --> D[Monomorphization]
    D --> E[LLVM IR generation]
    E --> F[LLVM optimization passes]
    F --> G[Machine code]

    subgraph Issue focus
      E
      F
      G
    end
```

図の読み方: 左から右がコンパイルの時間順です。`Issue focus` で囲った部分が今回の主舞台で、`core::fmt` で作られた分岐表現が LLVM 最適化後の機械語にどう残るかを見ています。

---

## 魚の目 — データフローと処理の動き

### 図1: このコンポーネントが呼ばれるまでの流れ

ここでは `rustc` 実行から LLVM 最適化呼び出しまでを、実際の関数呼び出しでつないでいます。

- `compiler/rustc_driver_impl/src/lib.rs` の `main` が `run_compiler` を呼ぶ
- 同ファイルの `run_compiler` が `rustc_interface::run_compiler` を呼ぶ
- `create_and_enter_global_ctxt` 内で `Linker::codegen_and_build_linker` を呼ぶ
- `Linker::codegen_and_build_linker` が `passes::start_codegen` を呼ぶ
- `start_codegen` が `codegen_backend.codegen_crate(tcx)` を呼ぶ
- LLVM backend 実装 (`rustc_codegen_llvm/src/lib.rs`) は `rustc_codegen_ssa::base::codegen_crate` を呼ぶ
- `rustc_codegen_ssa` の最適化ワーカー `execute_optimize_work_item` で `B::optimize` を呼ぶ
- LLVM backend の `optimize` が `rustc_codegen_llvm::back::write::optimize` を呼び、その中で `llvm_optimize`、最終的に `LLVMRustOptimize` を呼ぶ

```mermaid
sequenceDiagram
    participant User as User
    participant Driver as rustc_driver_impl
    participant Interface as rustc_interface
    participant LinkerQ as interface::queries::Linker
    participant SSA as rustc_codegen_ssa
    participant LLVMBack as rustc_codegen_llvm
    participant LLVM as LLVM pass pipeline

    User->>Driver: rustc executable runs main
    Driver->>Driver: run_compiler parses options and builds config
    Driver->>Interface: interface::run_compiler config closure
    Interface->>Driver: closure enters create_and_enter_global_ctxt
    Driver->>LinkerQ: Linker::codegen_and_build_linker
    LinkerQ->>Interface: passes::start_codegen
    Interface->>LLVMBack: codegen_backend.codegen_crate
    LLVMBack->>SSA: rustc_codegen_ssa::base::codegen_crate
    SSA->>SSA: execute_optimize_work_item calls B::optimize
    SSA->>LLVMBack: LlvmCodegenBackend::optimize
    LLVMBack->>LLVMBack: back::write::optimize then llvm_optimize
    LLVMBack->>LLVM: LLVMRustOptimize runs pass pipeline
    Note over LLVM: InstCombine effect is reported in issue comment
```

### 図2: このコンポーネント内での処理の流れ

ここでは `fmt` 側の高速経路判定がどう動くかを追います。

- `Write::write_fmt` はまず `args.as_statically_known_str()` を呼ぶ
- `as_statically_known_str` は `as_str()` で `Option<&'static str>` を得る
- その `Option` について `is_val_statically_known(s.is_some())` で「静的に判定できるか」を確認する
- 静的に判定可能なら `s` を返し、そうでなければ `None` を返す
- `write_fmt` は `Some(s)` なら `write_str(s)` の軽量経路、`None` なら `fmt::write` の汎用経路へ進む
- この分岐が最終アセンブリで残るのが issue の観測点

```mermaid
sequenceDiagram
    participant Caller as caller
    participant WFmt as core::fmt::Write::write_fmt
    participant ASK as Arguments::as_statically_known_str
    participant AS as Arguments::as_str
    participant Intr as intrinsics::is_val_statically_known
    participant LLVM as LLVM InstCombine

    Caller->>WFmt: call write_fmt with Arguments
    WFmt->>ASK: try static fast path
    ASK->>AS: decode internal representation to Option
    AS-->>ASK: return Some or None
    ASK->>Intr: check whether s.is_some is statically known
    Intr-->>ASK: return bool
    ASK-->>WFmt: return Some s or None
    WFmt->>WFmt: Some path uses write_str
    WFmt->>WFmt: None path uses fmt::write
    WFmt->>LLVM: generated IR enters optimization
    Note over LLVM: ⚠ ここで問題発生
    Note over LLVM: issue comment says InstCombine keeps non folded form
```

フローの読み方: 左から右はコンポーネント、上から下は時間順です。問題点は「`is_val_statically_known` を使った分岐が最終的に期待どおり簡約されない」ことで、結果として命令や分岐が残ります。

---

## 虫の目 — 実装の詳細

### 関係するファイル・クレート

| ファイル/クレート | 役割 |
|---|---|
| `library/core/src/fmt/mod.rs` | `Arguments` の内部表現、`as_str` / `as_statically_known_str`、`Write::write_fmt` の高速経路を実装 |
| `library/core/src/intrinsics/mod.rs` | `is_val_statically_known` の仕様を定義（true/false どちらでも健全である必要がある） |
| `compiler/rustc_driver_impl/src/lib.rs` | `rustc` のエントリーポイントとコンパイルフロー制御 |
| `compiler/rustc_interface/src/queries.rs` | `Linker::codegen_and_build_linker` から `start_codegen` を起動 |
| `compiler/rustc_interface/src/passes.rs` | `start_codegen` 実装、`codegen_backend.codegen_crate` 呼び出し |
| `compiler/rustc_codegen_llvm/src/lib.rs` | LLVM backend の `codegen_crate` と `optimize` 実装 |
| `compiler/rustc_codegen_ssa/src/base.rs` | backend 共通の `codegen_crate` 入口 |
| `compiler/rustc_codegen_ssa/src/back/write.rs` | 最適化ワーカー `execute_optimize_work_item` で backend の `optimize` を呼ぶ |
| `compiler/rustc_codegen_llvm/src/back/write.rs` | `llvm_optimize` と `LLVMRustOptimize` 呼び出しを実装 |

```mermaid
graph TD
    A[core fmt Arguments and Write] --> B[is_val_statically_known intrinsic]
    C[rustc_driver_impl] --> D[rustc_interface passes and queries]
    D --> E[rustc_codegen_llvm lib]
    E --> F[rustc_codegen_ssa base and back write]
    F --> G[rustc_codegen_llvm back write]
    G --> H[LLVMRustOptimize]
    A --> H
```

### 主要な型・関数

この関数は `Arguments` を受け取り、内部表現から静的文字列を取り出せる場合に `Some(&'static str)` を返します。

```rust
// library/core/src/fmt/mod.rs
pub const fn as_str(&self) -> Option<&'static str>
```

この関数は `as_str` 結果を受け取り、その `is_some()` が静的に判定可能なときだけ `Some` を通し、それ以外は `None` を返します。

```rust
// library/core/src/fmt/mod.rs
pub fn as_statically_known_str(&self) -> Option<&'static str> {
    let s = self.as_str();
    if core::intrinsics::is_val_statically_known(s.is_some()) { s } else { None }
}
```

この関数は `Arguments` を受け取り、高速経路（`write_str`）と汎用経路（`fmt::write`）を切り替えます。

```rust
// library/core/src/fmt/mod.rs
fn write_fmt(&mut self, args: Arguments<'_>) -> Result {
    if let Some(s) = args.as_statically_known_str() {
        self.write_str(s)
    } else {
        write(self, args)
    }
}
```

この関数は rustc で codegen フェーズ開始時に呼ばれ、backend の `codegen_crate` へ処理を渡します。

```rust
// compiler/rustc_interface/src/passes.rs
pub(crate) fn start_codegen<'tcx>(
    codegen_backend: &dyn CodegenBackend,
    tcx: TyCtxt<'tcx>,
) -> (Box<dyn Any>, EncodedMetadata)
```

この関数は LLVM backend 側の crate codegen 入口で、backend 共通実装 `rustc_codegen_ssa::base::codegen_crate` を呼びます。

```rust
// compiler/rustc_codegen_llvm/src/lib.rs
fn codegen_crate<'tcx>(&self, tcx: TyCtxt<'tcx>) -> Box<dyn Any>
```

この関数は SSA 側最適化ワーカーで、backend の `optimize` を実行します。

```rust
// compiler/rustc_codegen_ssa/src/back/write.rs
fn execute_optimize_work_item<B: ExtraBackendMethods>(...) -> WorkItemResult<B> {
    B::optimize(cgcx, prof, &shared_emitter, &mut module, &cgcx.module_config);
    ...
}
```

この関数は LLVM 最適化を実行し、内部で `LLVMRustOptimize` を呼びます。

```rust
// compiler/rustc_codegen_llvm/src/back/write.rs
pub(crate) fn optimize(...)

pub(crate) unsafe fn llvm_optimize(...) {
    llvm::LLVMRustOptimize(...)
}
```

---

## 問題の核心

`Arguments::as_statically_known_str` は、`as_str()` の結果 `Option<&'static str>` に対して `is_val_statically_known(s.is_some())` を使い、静的判定できる場合のみ `s` を返す設計です。

一方で `is_val_statically_known` のドキュメントは「形式上は true/false を非決定的に返しうるので、呼び出し側はどちらでも健全である必要がある」と明示しています。つまり、この intrinsic を使った分岐は「最適化ヒント」であって、意味論的には常に fold される保証はありません。

issue で報告されている現象は、この分岐や派生計算が最終コードで消え切らないことです。さらにコメントでは `InstCombine` が `phi [_, undef], [_, %x]` を `%x` にまとめる変換が関係すると述べられています。ラベル `A-LLVM` と合わせると、観測される非最適化は LLVM 最適化段の挙動として現れている、と整理できます。

---

## 取り組むための足がかり

1. まず `library/core/src/fmt/mod.rs` の以下を通読する。
- `Arguments` の内部表現コメント（2表現: literal と placeholders）
- `Arguments::as_str`
- `Arguments::as_statically_known_str`
- `Write::write_fmt`

2. `library/core/src/intrinsics/mod.rs` の `is_val_statically_known` ドキュメントを読み、「常に fold される保証はない」前提を確認する。

3. rustc 側の呼び出し経路を追って、どこで LLVM に渡っているかを確認する。
- `compiler/rustc_driver_impl/src/lib.rs` (`main`, `run_compiler`)
- `compiler/rustc_interface/src/queries.rs` (`Linker::codegen_and_build_linker`)
- `compiler/rustc_interface/src/passes.rs` (`start_codegen`)
- `compiler/rustc_codegen_llvm/src/lib.rs` (`codegen_crate`, `optimize`)
- `compiler/rustc_codegen_ssa/src/back/write.rs` (`execute_optimize_work_item`)
- `compiler/rustc_codegen_llvm/src/back/write.rs` (`optimize`, `llvm_optimize`, `LLVMRustOptimize`)

4. 検証観点を切り分ける。
- ライブラリ側変更で分岐形状を変えると現象が消えるか
- LLVM パス順や特定パスでの変換が分岐残存に与える影響
- `via_fn` と `via_method` の IR 差分がどこで生まれるか

5. issue コメントの InstCombine 指摘は有力な手掛かりなので、まず `-Csave-temps` などで IR を保存し、InstCombine 前後の差分を観察するのが最短ルートです。

---

## 参照したドキュメント・ソース

- `/Volumes/WD_BLACK_SN850X_HS_1TB/rust-lang/rustc-dev-guide/src/overview.md` — Overview of the compiler
- `/Volumes/WD_BLACK_SN850X_HS_1TB/rust-lang/rustc-dev-guide/src/query.md` — Queries: demand-driven compilation
- `/Volumes/WD_BLACK_SN850X_HS_1TB/rust-lang/rustc-dev-guide/src/rustc-driver/intro.md` — rustc_driver and rustc_interface
- `/Volumes/WD_BLACK_SN850X_HS_1TB/rust-lang/rustc-dev-guide/src/backend/codegen.md` — Code generation
- `library/core/src/fmt/mod.rs`
- `library/core/src/intrinsics/mod.rs`
- `compiler/rustc_driver_impl/src/lib.rs`
- `compiler/rustc_interface/src/queries.rs`
- `compiler/rustc_interface/src/passes.rs`
- `compiler/rustc_codegen_llvm/src/lib.rs`
- `compiler/rustc_codegen_ssa/src/base.rs`
- `compiler/rustc_codegen_ssa/src/back/write.rs`
- `compiler/rustc_codegen_llvm/src/back/write.rs`
- `https://github.com/rust-lang/rust/issues/152892`
