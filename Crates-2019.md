## 利用可能にするクレート案

rust-jpのメンバーがAtCoderの2019年言語アップデート以降で利用したいと考えているクレートの一覧です。

このページは誰でも編集できます。
クレートを追加/削除したり、バージョンを更新したりする人は`ja-all-enable`ブランチにも[PR][actual-versions-atcoder-rust-base-pr]をお願いします。

### 実際のバージョン

クレートの導入方法については[対応するガイドブックのページ][actual-versions-book-page]もご参照ください。

導入の際は[`atcoder-rust-base`][actual-versions-atcoder-rust-base]の[`ja-all-enabled`][actual-versions-atcoder-rust-base-ja-all-enabled]ブランチ内に用意した以下2つのファイルを利用します。これらのファイルにはこのページにかかれているクレートが書かれているバージョンで指定されています。ただしマージされていない[PR][actual-versions-atcoder-rust-base-pr]が残っている場合は`atcoder-rust-base`内の記述は最新でない場合があります。

- [`Cargo.toml`][actual-versions-atcoder-rust-base-ja-all-enabled-cargo-toml]
- [`Cargo.lock`][actual-versions-atcoder-rust-base-ja-all-enabled-cargo-lock]

[actual-versions-book-page]:                                   https://doc.rust-jp.rs/atcoder-rust-resources/atcoder-env/installing-rust-crates.html
[actual-versions-atcoder-rust-base-pr]:                        https://github.com/rust-lang-ja/atcoder-rust-base/pulls
[actual-versions-atcoder-rust-base]:                           https://github.com/rust-lang-ja/atcoder-rust-base
[actual-versions-atcoder-rust-base-ja-all-enabled]:            https://github.com/rust-lang-ja/atcoder-rust-base/tree/ja-all-enabled
[actual-versions-atcoder-rust-base-ja-all-enabled-cargo-toml]: https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/Cargo.toml
[actual-versions-atcoder-rust-base-ja-all-enabled-cargo-lock]: https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/Cargo.lock

### Rust Playgroundについて

[Rust Playground][rust-playground]というRust公式のオンラインコード実行環境があります。ここでは以下の3つの条件を満たしたクレートを使用できます。 ([Playgroundのヘルプ][rust-playground-features-crates])

1. [crates.io上での"Downloads all time"のトップ100][rust-playground-crates-by-downloads]
2. [Rust Cookbook][rust-playground-rust-cookbook]で使われているクレート
    - Rust Cookbookは、一般的なタスクをRustのスタンスに則って実現するにはどうすべきかを集めたExample集です。
3. 1., 2.のすべてのdependency (dependencyのdependencyを含む)
    - `x86_64-unknown-linux-gnu`上のものに限ります。 (2020-01-03Zから)
    - ビルドされるときにdependencyをDLするのでだいたいDL数上位250のような品揃えになっていると思われます。

2020-01-07+09:00現在、バージョン違いや`winapi`のような実質使えないもの ([大半は除外されるようになりました][rust-playground-pull-561])を含んで271個のクレートが利用可能です。

```console
$ date +%Y-%m-%d%:z
2020-01-07+09:00
$ curl -s https://raw.githubusercontent.com/integer32llc/rust-playground/master/compiler/base/crate-information.json | jq length
271
$ # バージョン違いのみ除く
$ curl -s https://raw.githubusercontent.com/integer32llc/rust-playground/master/compiler/base/crate-information.json | jq 'map(.name) | unique | length'
251
```

Rust Playgroundで利用されるクレートは知名度が保証されていると言ってもいいでしょう。以下で紹介するクレートのいくつかはこれに含まれています。

また今回提案するクレートリストをPlaygroundのものにしようという案もありました (スプレッドシートの"Rust (Playground)", [Slackのコメント][rust-playground-slack-comment]) が、以下の問題点があるため見送っています。

- 271個のクレートのうち、競技プログラミングにおいて僅かでも使えそうなものがせいぜい二割程度しかない。
    - 全分野のRustユーザーでのダウンロード数に基くので、Web系やファイルIO、特殊なビルドでしか使わないものなどを含めて多数ある。
    - コンテストに役立つようなアルゴリズムを提供するものや高速化を可能にするものは以外と多く含まれているが、肝心のコーディングをやりやすくするもの(categoryが[`rust-patterns`][rust-playground-rust-patterns]のようなもの)があまり無い。
- それらにも既にdeprecatedなものがある。
    - きちんとメンテナンスされている後継クレートがあっても旧のクレートが含まれている場合がある (e.g. `bit-set` → `fixedbitset`。~~後者は現在使用不可~~ [2019-11-08 +09:00をもって`fixedbitset`が追加された][rust-playground-1d926f]が、依然として古いものも含まれている) 。

[rust-playground]:                     https://play.rust-lang.org
[rust-playground-features-crates]:     https://play.rust-lang.org/help#features-crates
[rust-playground-crates-by-downloads]: https://crates.io/crates?sort=downloads
[rust-playground-rust-cookbook]:       https://rust-lang-nursery.github.io/rust-cookbook/
[rust-playground-pull-561]:            https://github.com/integer32llc/rust-playground/pull/561
[rust-playground-slack-comment]:       https://rust-jp.slack.com/archives/CK3BA7GFR/p1562674048008300
[rust-playground-rust-patterns]:       https://crates.io/categories/rust-patterns
[rust-playground-1d926f]:              https://github.com/integer32llc/rust-playground/commit/1d926fb70d2cb99879ee582e11b01e9027297b20

### 導入を提案するクレートの一覧

#### 目次

※ 最終的な提案は[`Cargo.toml`][table-of-contents-cargo-toml]と[`Cargo.lock`][table-of-contents-cargo-lock]です。

- [標準ライブラリを補完するもの / Rust的な普段通りのコーディングで利用するもの](#標準ライブラリを補完するもの--rust的な普段通りのコーディングで利用するもの)
    - [num](#num)
        - num-bigint
        - num-complex
        - num-integer
        - num-iter
        - num-rational
        - num-traits
    - [num-derive](#num-derive)
    - [ndarray](#ndarray)
    - [nalgebra](#nalgebra)
        - alga
    - [libm](#libm)
    - [rand](#rand)
        - getrandom
        - rand\_chacha
        - rand\_core
        - rand\_hc
        - rand\_pcg
    - [rand\_distr](#rand_distr)
    - [petgraph](#petgraph)
    - [euclid](#euclid)
    - [primal](#primal)
        - primal-check
        - primal-estimate
        - primal-sieve
    - [indexmap](#indexmap)
    - [regex](#regex)
    - [nom](#nom)
    - [aho-corasick](#aho-corasick)
    - [strsim](#strsim)
    - [lazy\_static](#lazy_static)
    - [approx](#approx)
    - [ordered-float](#ordered-float)
    - [ascii](#ascii)
    - [permutohedron](#permutohedron)
    - [superslice](#superslice)
    - [itertools](#itertools)
    - [itertools-num](#itertools-num)
    - [take\_mut](#take_mut)
    - [defmac](#defmac)
    - [matches](#matches)
    - [if\_chain](#if_chain)
    - [maplit](#maplit)
    - [derive_more](#derive_more)
    - [derive-new](#derive-new)
    - [either](#either)
    - [im-rc](#im-rc)
    - [fixedbitset](#fixedbitset)
    - [bitset-fixed](#bitset-fixed)
    - [union-find](#union-find)
- [標準入力を扱うもの](#標準入力を扱うもの)
    - [proconio](#proconio)
    - [text\_io](#text_io)
    - [whiteread](#whiteread)
- [主に競技プログラミング用を想定したもの](#主に競技プログラミング用を想定したもの)
    - [modtype](#modtype)
- [高速化するもの](#高速化するもの)
    - [rustc-hash](#rustc-hash)
    - [smallvec](#smallvec)
    - [jemallocator](#jemallocator)
    - [jemalloc-ctl](#jemalloc-ctl)

[table-of-contents-cargo-toml]: https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/Cargo.toml
[table-of-contents-cargo-lock]: https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/Cargo.lock

#### 標準ライブラリを補完するもの / Rust的な普段通りのコーディングで利用するもの

このカテゴリに該当するクレートは次のいずれかにあたるものです。

- 他のいくつかの言語では標準の機能となっている。
- 普段のコーディングで利用されており、Rustらしいコードを書くのに利用している。
- boost や numpy など既に認められたライブラリ内に同等のものが存在する。

このカテゴリのクレートは基本的に全て導入されることを希望します。 (ただし`bitset-fixed`と`fixedbitset`についてはいずれか片方が導入されることを希望します。)

このカテゴリのクレートの説明には、しばしば「かつて`std` (標準ライブラリ) の一部だった」「かつてRust本体にバンドルされていた」のような表現が現れます。これは現在でも標準ライブラリに準じる存在だということを意味します。これらがユーザークレートになった理由は不評や利用者の少なさなどによるものではありません。`cargo`や`crates.io`のような強力なパッケージ管理システムを前提に、言語とライブラリの成長を分離する目的で意図的に標準ライブラリを小さくしているからです。

##### num

[![badge][num-crate-badge-v]][num-crate-latest]
[![badge][num-crate-badge-docs]][num-crate-docs]
[![badge][num-crate-badge-l]][num-crate-latest]
[![badge][num-crate-badge-d]][num-crate-latest]
[![badge][num-crate-badge-stars]][num-crate-stars]
[![badge][num-crate-badge-open-issues]][num-crate-open-issues]

数値型に対するサポートを充実させるものの詰め合わせ。

###### Version

v0.2.1

###### Sub-crates

- num-bigint v0.2.5   [![badge][num-crate-num-bigint-crate-badge-v]][num-crate-num-bigint-crate-latest]      [![badge][num-crate-num-bigint-crate-badge-d]][num-crate-num-bigint-crate-latest]
- num-complex v0.2.4  [![badge][num-crate-num-complex-crate-badge-v]][num-crate-num-complex-crate-latest]    [![badge][num-crate-num-complex-crate-badge-d]][num-crate-num-complex-crate-latest]
- num-integer v0.1.42 [![badge][num-crate-num-integer-crate-badge-v]][num-crate-num-integer-crate-latest]    [![badge][num-crate-num-integer-crate-badge-d]][num-crate-num-integer-crate-latest]
- num-iter v0.1.40    [![badge][num-crate-num-iter-crate-badge-v]][num-crate-num-iter-crate-latest]          [![badge][num-crate-num-iter-crate-badge-d]][num-crate-num-iter-crate-latest]
- num-rational v0.2.3 [![badge][num-crate-num-rational-crate-badge-v]][num-crate-num-rational-crate-latest]  [![badge][num-crate-num-rational-crate-badge-d]][num-crate-num-rational-crate-latest]
- num-traits v0.2.11  [![badge][num-crate-num-traits-crate-badge-v]][num-crate-num-traits-crate-latest]      [![badge][num-crate-num-traits-crate-badge-d]][num-crate-num-traits-crate-latest]

###### How popular

- [pre 1.0時代には`libnum`としてRust本体にバンドルされていた][num-crate-rust-issue] ([Slackのコメント][num-crate-slack-comment]) 。
- 2020-01-07+09:00現在Rust Playgroundで使用可能。

###### Details

上記のsub crate6つ（e.g.  `num_bigint` → `num::bigint`）といくつかのアイテム（e.g.  `num_bigint::BigInt` → `num::BigInt`）をre-exportしている。
[このクレート上で実装されているものは無い][num-crate-lib-rs]。
以下sub crateについて説明する。

num-bigintは多倍長整数のサポート。[`BigInt`][num-crate-num-bigint-crate-big-int], [`BigUint`][num-crate-num-bigint-crate-big-uint]と、それらの型の乱数を生成するのに利用する[`RandomBits`][num-crate-num-bigint-crate-random-bits]を提供する。

num-complexは複素数型のサポート。[`Complex<_>`][num-crate-num-complex-crate-complex], [`ComplexDistribution<_, _>`][num-crate-num-complex-crate-complex-distribution]を提供する。

num-integerは整数関連のサポートの強化。整数を拡張するトレイト[`Integer`][num-crate-num-integer-crate-integer], [`Roots`][num-crate-num-integer-crate-roots]の他、これらを使った関数 (`gcd`, `sqrt`, [`binomial`][num-crate-num-integer-crate-binomial]等) を提供する。

num-iterは`Add<Output = Self> + PartialOrd + Clone + ToPrimitive`を実装するようなgenericな整数型やカスタム整数型へのイテレータのサポート。[`Range`][num-crate-num-iter-crate-num-iter-range], [`RangeInclusive`][num-crate-num-iter-crate-num-iter-range-inclusive], [`Step`][num-crate-num-iter-crate-num-iter-step], [`StepInclusive`][num-crate-num-iter-crate-num-iter-step-inclusive]とこれらを使った関数`range`, `range_inclusive`, `step`, `step_inclusive`を提供する。
[`std::iter::Step`][num-crate-num-iter-crate-std-iter-step]がunstableなので`a: T, b: T where T: PrimInt`のような`a`, `b`に対して`a..b`(`: std::ops::Range<T>`)のように書いても[`Iterator`][num-crate-num-iter-crate-std-iter-iterator]にはならないが、これらの関数なら代用になる。

num-rationalは有理数型のサポート。[`Ratio`][num-crate-num-rational-crate-ratio]を提供する。

num-traitsは[`Num`][num-crate-num-traits-crate-num], [`Float`][num-crate-num-traits-crate-float], [`PrimInt`][num-crate-num-traits-crate-prim-int]をはじめとした多数のトレイトを提供する。
Rustの整数型, 浮動小数点数型には多くの同名のメソッド(e.g. `{min, max}_value`, `count_{zeros, ones}`, `pow`)があるがそれらは現在のところ、トレイトによる抽象化はされていない。
また数値型を（雑に）キャストするのに使う[`as`][num-crate-num-traits-crate-as]もトレイトで定義されていない。
num-traitsはこれらをトレイトで統一して扱えるようにする。
さらにトレイトを『まとめる』トレイト（e.g. `+-*/%`に対応するトレイトをまとめる[`NumOps`][num-crate-num-traits-crate-num-ops]）を提供する。

このうちnum-traitsとnum-iterはコンテスト中の利用というよりは**AtCoderだけで使う**競プロライブラリを整備する際の利用が想定される。
当然可搬性は無いのでCodeforces等に参加する人はまず利用しないと考えられる。
（CodinGameのようにクレートを導入しているところが増えればそうでもなくなるかもしれない。）
そのため多くの人が直接利用するかどうかには疑問も残る。
ただし他の`num-*`系クレートを含むこのWiki上のいくつかのクレートの依存にもなっており、`Cargo.toml`から削除してもdependency graph上に残るので名前をわざわざ隠す必要はあまり無いと考えている。

###### Examples

- [`examples/abc073-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc073-d.rs)
- [`examples/abc129-f.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc129-f.rs)
- [`examples/abc150-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc150-d.rs)
- [`examples/atc002-b.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/atc002-b.rs)

[num-crate-latest]:            https://crates.io/crates/num
[num-crate-docs]:              https://docs.rs/num
[num-crate-stars]:             https://github.com/rust-num/num/stargazers
[num-crate-open-issues]:       https://github.com/rust-num/num/issues
[num-crate-badge-v]:           https://img.shields.io/crates/v/num?label=latest
[num-crate-badge-docs]:        https://docs.rs/num/badge.svg
[num-crate-badge-l]:           https://img.shields.io/crates/l/num
[num-crate-badge-d]:           https://img.shields.io/crates/d/num
[num-crate-badge-stars]:       https://img.shields.io/github/stars/rust-num/num?style=social
[num-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-num/num?style=social

[num-crate-num-bigint-crate-latest]:    https://crates.io/crates/num-bigint
[num-crate-num-complex-crate-latest]:   https://crates.io/crates/num-complex
[num-crate-num-integer-crate-latest]:   https://crates.io/crates/num-integer
[num-crate-num-iter-crate-latest]:      https://crates.io/crates/num-iter
[num-crate-num-rational-crate-latest]:  https://crates.io/crates/num-rational
[num-crate-num-traits-crate-latest]:    https://crates.io/crates/num-traits
[num-crate-num-bigint-crate-badge-v]:   https://img.shields.io/crates/v/num-bigint?label=latest
[num-crate-num-complex-crate-badge-v]:  https://img.shields.io/crates/v/num-complex?label=latest
[num-crate-num-integer-crate-badge-v]:  https://img.shields.io/crates/v/num-integer?label=latest
[num-crate-num-iter-crate-badge-v]:     https://img.shields.io/crates/v/num-iter?label=latest
[num-crate-num-rational-crate-badge-v]: https://img.shields.io/crates/v/num-rational?label=latest
[num-crate-num-traits-crate-badge-v]:   https://img.shields.io/crates/v/num-traits?label=latest
[num-crate-num-bigint-crate-badge-d]:   https://img.shields.io/crates/d/num-bigint
[num-crate-num-complex-crate-badge-d]:  https://img.shields.io/crates/d/num-complex
[num-crate-num-integer-crate-badge-d]:  https://img.shields.io/crates/d/num-integer
[num-crate-num-iter-crate-badge-d]:     https://img.shields.io/crates/d/num-iter
[num-crate-num-rational-crate-badge-d]: https://img.shields.io/crates/d/num-rational
[num-crate-num-traits-crate-badge-d]:   https://img.shields.io/crates/d/num-traits

[num-crate-rust-issue]:                              https://github.com/rust-lang/rust/issues/17580
[num-crate-slack-comment]:                           https://rust-jp.slack.com/archives/CQ7TLGCGN/p1573002139007600
[num-crate-lib-rs]:                                  https://docs.rs/num/0.2/src/num/lib.rs.html
[num-crate-num-bigint-crate-big-int]:                https://docs.rs/num-bigint/0.2/num_bigint/struct.BigInt.html
[num-crate-num-bigint-crate-big-uint]:               https://docs.rs/num-bigint/0.2/num_bigint/struct.BigUint.html
[num-crate-num-bigint-crate-random-bits]:            https://docs.rs/num-bigint/0.2/num_bigint/struct.RandomBits.html
[num-crate-num-complex-crate-complex]:               https://docs.rs/num-complex/0.2/num_complex/struct.Complex.html
[num-crate-num-complex-crate-complex-distribution]:  https://docs.rs/num-complex/0.2/num_complex/struct.ComplexDistribution.html
[num-crate-num-integer-crate-integer]:               https://docs.rs/num-integer/0.1/num_integer/trait.Integer.html
[num-crate-num-integer-crate-roots]:                 https://docs.rs/num-integer/0.1/num_integer/trait.Roots.html
[num-crate-num-integer-crate-binomial]:              https://docs.rs/num-integer/0.1/num_integer/fn.binomial.html
[num-crate-num-iter-crate-num-iter-range]:           https://docs.rs/num-iter/0.1/num_iter/struct.Range.html
[num-crate-num-iter-crate-num-iter-range-inclusive]: https://docs.rs/num-iter/0.1/num_iter/struct.RangeInclusive.html
[num-crate-num-iter-crate-num-iter-step]:            https://docs.rs/num-iter/0.1/num_iter/struct.RangeStep.html
[num-crate-num-iter-crate-num-iter-step-inclusive]:  https://docs.rs/num-iter/0.1/num_iter/struct.RangeStepInclusive.html
[num-crate-num-iter-crate-std-iter-step]:            https://doc.rust-lang.org/stable/std/iter/trait.Step.html
[num-crate-num-iter-crate-std-iter-iterator]:        https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html
[num-crate-num-rational-crate-ratio]:                https://docs.rs/num-rational/0.2/num_rational/struct.Ratio.html
[num-crate-num-traits-crate-num]:                    https://docs.rs/num-traits/0.2/num_traits/trait.Num.html
[num-crate-num-traits-crate-float]:                  https://docs.rs/num-traits/0.2/num_traits/trait.Num.html
[num-crate-num-traits-crate-prim-int]:               https://docs.rs/num-traits/0.2/num_traits/int/trait.PrimInt.html
[num-crate-num-traits-crate-as]:                     https://doc.rust-lang.org/stable/std/keyword.as.html
[num-crate-num-traits-crate-num-ops]:                https://docs.rs/num-traits/0.2/num_traits/trait.NumOps.html
[num-crate-num-traits-crate-num-ops-src]:            https://docs.rs/num-traits/0.2.9/src/num_traits/lib.rs.html#84-103

##### num-derive

[![badge][num-derive-crate-badge-v]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-docs]][num-derive-crate-docs]
[![badge][num-derive-crate-badge-l]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-d]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-stars]][num-derive-crate-stars]
[![badge][num-derive-crate-badge-open-issues]][num-derive-crate-open-issues]

> Procedural macros to derive numeric traits in Rust.

###### Version

v0.3.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Requirements

`num-traits`をre-exportしているわけではなく`"num_traits"`というextern crate nameでアクセスできることを期待している。

[rust-num/num-derive#34][num-derive-crate-issue-34], [rust-num/num-derive#35][num-derive-crate-pull-35]

###### Details

基本的なNum系トレイトを自動実装できるようになる。
Rustでは実質的に同じ型の値を持つ型であっても型システム上で区別するために新しい構造体を作る、いわゆるNewTypeパターンが広く利用されている (例:グラフ構造の頂点番号と重みに専用の`Index`型や`Weight`型を用意する) 。
この型への演算子を中身の整数同士の演算として定義するのはひたすらに面倒な作業だが、これを次のように自動実装させることができる。

```rust
use num_derive::{FromPrimitive, Num, NumCast, NumOps, One, ToPrimitive, Zero};

#[derive(
    Debug,
    Eq,
    PartialEq,
    PartialOrd,
    Ord,
    FromPrimitive,
    ToPrimitive,
    One,
    Zero,
    Num,
    NumCast,
    NumOps,
)]
struct Weight(i32);

fn main() {
    let w1 = Weight(3);
    let w2 = Weight(4);
    println!("{:?}", w1 + w2); // => "Weight(7)"
}
```

条件付きのnewtypeにも`Zero`と`One`の実装には使える。

```diff
 use derive_more::Deref;
 use ndarray::{array, Array2};
-use num::{One, Zero};
+use num_derive::{One, Zero};

 use std::ops::{Add, Mul};

-#[derive(Debug, Deref, Clone, Copy, PartialEq)]
+#[derive(Zero, One, Debug, Deref, Clone, Copy, PartialEq)]
 struct Z(u64);

 impl Z {
     fn new(val: u64) -> Self {
         Self(val % 1_000_000_007)
     }
 }

-impl Zero for Z {
-    fn zero() -> Self {
-        Self(0)
-    }
-
-    fn is_zero(&self) -> bool {
-        **self == 0
-    }
-}
-
-impl One for Z {
-    fn one() -> Self {
-        Self(1)
-    }
-}
-
 #[rustfmt::skip] impl Add for Z { type Output = Self; fn add(self, rhs: Self) -> Self { Self(*self + *rhs) } }
 #[rustfmt::skip] impl Mul for Z { type Output = Self; fn mul(self, rhs: Self) -> Self { Self(*self * *rhs) } }

 assert_eq!(
     Array2::<Z>::eye(3),
     array![
         [Z::new(1), Z::new(0), Z::new(0)],
         [Z::new(0), Z::new(1), Z::new(0)],
         [Z::new(0), Z::new(0), Z::new(1)],
     ],
 );
```

またunit variantのみからなる`enum`に対して[`FromPrimitive`][num-derive-crate-from-primitive]と[`ToPrimitive`][num-derive-crate-to-primitive]を実装できる。

```rust
use num::{FromPrimitive as _, ToPrimitive as _};
use num_derive::{FromPrimitive, ToPrimitive};

#[derive(Debug, PartialEq, FromPrimitive, ToPrimitive)]
enum Color {
    Red,
    Blue,
    Green,
}

assert_eq!(Color::from_u32(0), Some(Color::Red));
assert_eq!(Color::from_u32(1), Some(Color::Blue));
assert_eq!(Color::from_u32(2), Some(Color::Green));
assert_eq!(Color::from_u32(3), None);

assert_eq!(Color::Red.to_u32(), Some(0));
assert_eq!(Color::Blue.to_u32(), Some(1));
assert_eq!(Color::Green.to_u32(), Some(2));
```

[`num`](#num)には含まれていない。

###### Examples

- [`examples/abc129-f.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc129-f.rs)

[num-derive-crate-latest]:            https://crates.io/crates/num-derive
[num-derive-crate-docs]:              https://docs.rs/num-derive
[num-derive-crate-stars]:             https://github.com/rust-num/num-derive/stargazers
[num-derive-crate-open-issues]:       https://github.com/rust-num/num-derive/issues
[num-derive-crate-badge-v]:           https://img.shields.io/crates/v/num-derive?label=latest
[num-derive-crate-badge-docs]:        https://docs.rs/num-derive/badge.svg
[num-derive-crate-badge-l]:           https://img.shields.io/crates/l/num-derive
[num-derive-crate-badge-d]:           https://img.shields.io/crates/d/num-derive
[num-derive-crate-badge-stars]:       https://img.shields.io/github/stars/rust-num/num-derive?style=social
[num-derive-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-num/num-derive?style=social

[num-derive-crate-issue-34]:       https://github.com/rust-num/num-derive/issues/34
[num-derive-crate-pull-35]:        https://github.com/rust-num/num-derive/pull/35
[num-derive-crate-from-primitive]: https://docs.rs/num-traits/0.2/num_traits/cast/trait.FromPrimitive.html
[num-derive-crate-to-primitive]:   https://docs.rs/num-traits/0.2/num_traits/cast/trait.ToPrimitive.html

##### ndarray

[![badge][ndarray-crate-badge-v]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-docs]][ndarray-crate-docs]
[![badge][ndarray-crate-badge-l]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-d]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-stars]][ndarray-crate-stars]
[![badge][ndarray-crate-badge-open-issues]][ndarray-crate-open-issues]

多次元配列のサポート。

###### Version

v0.13.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

Pythonの`numpy.ndarray`のような多次元配列を提供する。
通常Rustで二次元以上の配列を扱うときは`Vec<Vec<...>>`の形で扱うが、ただのJAG配列なので全要素に対する変更などのユーティリティは用意されていない。
自分で用意しようとしてもRustの場合借用チェッカが牙を剥くことがある。

ndarrayが提供する多次元配列はNumPyのものと同じく形状変更やスライス、多次元配列同士の演算などの様々な機能を持つ。
もちろん行列の演算にも用いることができる。

See also: [`ndarray::doc::ndarray_for_numpy_users`](https://docs.rs/ndarray/0.13/ndarray/doc/ndarray_for_numpy_users/index.html)

###### Examples

- [`examples/abc129-f.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc129-f.rs)
- [`examples/abc151-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc151-d.rs)

[ndarray-crate-latest]:            https://crates.io/crates/ndarray
[ndarray-crate-docs]:              https://docs.rs/ndarray
[ndarray-crate-stars]:             https://github.com/rust-ndarray/ndarray/stargazers
[ndarray-crate-open-issues]:       https://github.com/rust-ndarray/ndarray/issues
[ndarray-crate-badge-v]:           https://img.shields.io/crates/v/ndarray?label=latest
[ndarray-crate-badge-docs]:        https://docs.rs/ndarray/badge.svg
[ndarray-crate-badge-l]:           https://img.shields.io/crates/l/ndarray
[ndarray-crate-badge-d]:           https://img.shields.io/crates/d/ndarray
[ndarray-crate-badge-stars]:       https://img.shields.io/github/stars/rust-ndarray/ndarray?style=social
[ndarray-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-ndarray/ndarray?style=social

##### nalgebra

[![badge][nalgebra-crate-badge-v]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-docs]][nalgebra-crate-docs]
[![badge][nalgebra-crate-badge-l]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-d]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-stars]][nalgebra-crate-stars]
[![badge][nalgebra-crate-badge-open-issues]][nalgebra-crate-open-issues]

線形代数

###### Version

v0.19.0

###### Sub-crates

- alga v0.9.2 [![badge][nalgebra-crate-alga-crate-badge-v]][nalgebra-crate-alga-crate-latest] [![badge][nalgebra-crate-alga-crate-badge-d]][nalgebra-crate-alga-crate-latest]

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

多次元配列ではなく行列を扱う。ndarrayと使い勝手は異なってくる。例えば`*`と`dot`が行なう演算がndarray（とNumPy）とは逆。

競プロにおいては[ndarray](#ndarray)ほどの手軽さは無いがNumPyが提供しているものでndarrayには無いような関数がいくつかある。

TODO: そういえば`Point2`とか`Vector2`とかあったし使えないか

[nalgebra-crate-latest]:            https://crates.io/crates/nalgebra
[nalgebra-crate-docs]:              https://docs.rs/nalgebra
[nalgebra-crate-stars]:             https://github.com/rustsim/nalgebra/stargazers
[nalgebra-crate-open-issues]:       https://github.com/rustsim/nalgebra/issues
[nalgebra-crate-badge-v]:           https://img.shields.io/crates/v/nalgebra?label=latest
[nalgebra-crate-badge-docs]:        https://docs.rs/nalgebra/badge.svg
[nalgebra-crate-badge-l]:           https://img.shields.io/crates/l/nalgebra
[nalgebra-crate-badge-d]:           https://img.shields.io/crates/d/nalgebra
[nalgebra-crate-badge-stars]:       https://img.shields.io/github/stars/rustsim/nalgebra?style=social
[nalgebra-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rustsim/nalgebra?style=social

[nalgebra-crate-alga-crate-latest]:  https://crates.io/crates/alga
[nalgebra-crate-alga-crate-badge-v]: https://img.shields.io/crates/v/alga?label=latest
[nalgebra-crate-alga-crate-badge-d]: https://img.shields.io/crates/d/alga

##### libm

[![badge][libm-crate-badge-v]][libm-crate-latest]
[![badge][libm-crate-badge-docs]][libm-crate-docs]
[![badge][libm-crate-badge-l]][libm-crate-latest]
[![badge][libm-crate-badge-d]][libm-crate-latest]
[![badge][libm-crate-badge-stars]][libm-crate-stars]
[![badge][libm-crate-badge-open-issues]][libm-crate-open-issues]

libmのRust実装

###### Version

v0.2.1

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- リポジトリが[@rust-lang][libm-crate-rust-lang]下にある
- [コンパイラに使われている][libm-crate-issue-195-508166588]

###### Details

`core` (⊂ `std`)の数値型の関数は[LLVMの実装によるものが多い][libm-crate-rust-issue-60468]が、このクレートは基本的にplatform independentな結果を返すので[特に浮動小数点数を扱うライブラリによく使われている][libm-crate-rev-deps]。
またAPIが`math.h` (⊊ `cmath`)のままなのでRust入門者にとっては使いやすいかもしれない。

[このコメント][libm-crate-issue-195-508161017]によれば重要な役割を持ち始めたのは最近のよう。

###### Examples

- [`examples/abc144-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc144-d.rs)

[libm-crate-latest]:            https://crates.io/crates/libm
[libm-crate-docs]:              https://docs.rs/libm
[libm-crate-stars]:             https://github.com/rust-lang/libm/stargazers
[libm-crate-open-issues]:       https://github.com/rust-lang/libm/issues
[libm-crate-badge-v]:           https://img.shields.io/crates/v/libm?label=latest
[libm-crate-badge-docs]:        https://docs.rs/libm/badge.svg
[libm-crate-badge-l]:           https://img.shields.io/crates/l/libm
[libm-crate-badge-d]:           https://img.shields.io/crates/d/libm
[libm-crate-badge-stars]:       https://img.shields.io/github/stars/rust-lang/libm?style=social
[libm-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-lang/libm?style=social

[libm-crate-rust-lang]:           https://github.com/rust-lang
[libm-crate-issue-195-508166588]: https://github.com/rust-lang/libm/issues/195#issuecomment-508166588
[libm-crate-rust-issue-60468]:    https://github.com/rust-lang/rust/issues/60468
[libm-crate-rev-deps]:            https://crates.io/crates/libm/reverse_dependencies
[libm-crate-issue-195-508161017]: https://github.com/rust-lang/libm/issues/195#issuecomment-508161017

##### rand

[![badge][rand-crate-badge-v]][rand-crate-latest]
[![badge][rand-crate-badge-docs]][rand-crate-docs]
[![badge][rand-crate-badge-l]][rand-crate-latest]
[![badge][rand-crate-badge-d]][rand-crate-latest]
[![badge][rand-crate-badge-stars]][rand-crate-stars]
[![badge][rand-crate-badge-open-issues]][rand-crate-open-issues]

RNG疑似乱数

###### Version

v0.7.3

###### Sub-crates

- getrandom v0.1.13  [![badge][rand-crate-getrandom-crate-badge-v]][rand-crate-getrandom-crate-latest]     [![badge][rand-crate-getrandom-crate-badge-d]][rand-crate-getrandom-crate-latest]
- rand_chacha v0.2.1 [![badge][rand-crate-rand-chacha-crate-badge-v]][rand-crate-rand-chacha-crate-latest] [![badge][rand-crate-rand-chacha-crate-badge-d]][rand-crate-rand-chacha-crate-latest]
- rand_core v0.5.1   [![badge][rand-crate-rand-core-crate-badge-v]][rand-crate-rand-core-crate-latest]     [![badge][rand-crate-rand-core-crate-badge-d]][rand-crate-rand-core-crate-latest]
- rand_hc v0.2.0     [![badge][rand-crate-rand-hc-crate-badge-v]][rand-crate-rand-hc-crate-latest]         [![badge][rand-crate-rand-hc-crate-badge-d]][rand-crate-rand-hc-crate-latest]
- rand_pcg v0.2.1    [![badge][rand-crate-rand-pcg-crate-badge-v]][rand-crate-rand-pcg-crate-latest]       [![badge][rand-crate-rand-pcg-crate-badge-d]][rand-crate-rand-pcg-crate-latest]

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [pre 1.0時代に`std`の一部だった歴史を持つ][rand-crate-rust-issue]
- [rust-lang/rust][rand-crate-rust-lang-rust]で使われている
- [CodinGameで使用可能][rand-crate-codingame-faq]

###### Requirements

`small_rng` featureが必要（[Slackでのコメント][rand-crate-slack-small-ring]）

###### Details

以下の乱数を提供する。

- [`OsRng`][rand-crate-os-rng] (from `rand_core`)
- [`SamllRng`][rand-crate-small-rng] (from `rand_pcg`) (**feature-gated**)
- [`StdRng`][rand-crate-std-rng] (from `rand_chacha`)
- [`ThreadRng`][rand-crate-thread-rng]
- [`StepRng`][rand-crate-step-rng] (1から順番に吐くテスト用のもの)

このうち競技プログラミング向きなのは`SmallRng`だがこれは0.7になってdefault featuresから外れた。
使うには`small_rng` featureを付け加える必要がある。

[ありとあらゆる所に使われている][rand-crate-rev-deps]クレートであり、2020-01-07+09:00現在総DL数1位に輝いている。

[rand-crate-latest]:            https://crates.io/crates/rand
[rand-crate-docs]:              https://docs.rs/rand
[rand-crate-stars]:             https://github.com/rust-random/rand/stargazers
[rand-crate-open-issues]:       https://github.com/rust-random/rand/issues
[rand-crate-badge-v]:           https://img.shields.io/crates/v/rand?label=latest
[rand-crate-badge-docs]:        https://docs.rs/rand/badge.svg
[rand-crate-badge-l]:           https://img.shields.io/crates/l/rand
[rand-crate-badge-d]:           https://img.shields.io/crates/d/rand
[rand-crate-badge-stars]:       https://img.shields.io/github/stars/rust-random/rand?style=social
[rand-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-random/rand?style=social

[rand-crate-getrandom-current]:         https://crates.io/crates/getrandom/0.1.13
[rand-crate-rand-chacha-current]:       https://crates.io/crates/rand_chacha/0.2.1
[rand-crate-rand-core-current]:         https://crates.io/crates/rand_core/0.5.1
[rand-crate-rand-hc-current]:           https://crates.io/crates/rand_hc/0.2.0
[rand-crate-rand-pcg-current]:          https://crates.io/crates/rand_pcg/0.2.1
[rand-crate-getrandom-crate-latest]:    https://crates.io/crates/getrandom
[rand-crate-rand-chacha-crate-latest]:  https://crates.io/crates/rand_chacha
[rand-crate-rand-core-crate-latest]:    https://crates.io/crates/rand_core
[rand-crate-rand-hc-crate-latest]:      https://crates.io/crates/rand_hc
[rand-crate-rand-pcg-crate-latest]:     https://crates.io/crates/rand_pcg
[rand-crate-getrandom-crate-badge-v]:   https://img.shields.io/crates/v/getrandom?label=latest
[rand-crate-rand-chacha-crate-badge-v]: https://img.shields.io/crates/v/rand_chacha?label=latest
[rand-crate-rand-core-crate-badge-v]:   https://img.shields.io/crates/v/rand_core?label=latest
[rand-crate-rand-hc-crate-badge-v]:     https://img.shields.io/crates/v/rand_hc?label=latest
[rand-crate-rand-pcg-crate-badge-v]:    https://img.shields.io/crates/v/rand_pcg?label=latest
[rand-crate-getrandom-crate-badge-d]:   https://img.shields.io/crates/d/rand
[rand-crate-rand-chacha-crate-badge-d]: https://img.shields.io/crates/d/getrandom
[rand-crate-rand-core-crate-badge-d]:   https://img.shields.io/crates/d/rand_chacha
[rand-crate-rand-hc-crate-badge-d]:     https://img.shields.io/crates/d/rand_core
[rand-crate-rand-pcg-crate-badge-d]:    https://img.shields.io/crates/d/rand_hc

[rand-crate-rust-issue]:       https://github.com/rust-lang/rust/pull/21892
[rand-crate-rust-lang-rust]:   https://github.com/rust-lang/rust
[rand-crate-codingame-faq]:    https://www.codingame.com/faq
[rand-crate-slack-small-ring]: https://rust-jp.slack.com/archives/CK3BA7GFR/p1559112886037200?thread_ts=1559039460.010500&cid=CK3BA7GFR
[rand-crate-os-rng]:           https://docs.rs/rand/0.7/rand/rngs/struct.OsRng.html
[rand-crate-small-rng]:        https://docs.rs/rand/0.7/rand/rngs/struct.SmallRng.html
[rand-crate-std-rng]:          https://docs.rs/rand/0.7/rand/rngs/struct.StdRng.html
[rand-crate-thread-rng]:       https://docs.rs/rand/0.7/rand/rngs/struct.ThreadRng.html
[rand-crate-step-rng]:         https://docs.rs/rand/0.7/rand/rngs/mock/struct.StepRng.html
[rand-crate-rev-deps]:         https://crates.io/crates/rand/reverse_dependencies

##### rand\_distr

[![badge][rand-distr-crate-badge-v]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-docs]][rand-distr-crate-docs]
[![badge][rand-distr-crate-badge-l]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-d]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-stars]][rand-distr-crate-stars]
[![badge][rand-distr-crate-badge-open-issues]][rand-distr-crate-open-issues]

分布に従った乱数を生成

###### Version

v0.2.2

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

[`rand::distribution`][rand-distr-crate-rand-distributions]を拡張したもの。色々な分布が用意されているらしい。

[@rust-random](https://github.com/rust-random)のクレートの中で唯一[`rand`](#rand)に含まれていない。

[rand-distr-crate-latest]:            https://crates.io/crates/rand_distr
[rand-distr-crate-docs]:              https://docs.rs/rand_distr
[rand-distr-crate-stars]:             https://github.com/rust-random/rand/stargazers
[rand-distr-crate-open-issues]:       https://github.com/rust-random/rand/issues
[rand-distr-crate-badge-v]:           https://img.shields.io/crates/v/rand_distr?label=latest
[rand-distr-crate-badge-docs]:        https://docs.rs/rand_distr/badge.svg
[rand-distr-crate-badge-l]:           https://img.shields.io/crates/l/rand_distr
[rand-distr-crate-badge-d]:           https://img.shields.io/crates/d/rand_distr
[rand-distr-crate-badge-stars]:       https://img.shields.io/github/stars/rust-random/rand?style=social
[rand-distr-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-random/rand?style=social

[rand-distr-crate-rand-distributions]: https://docs.rs/rand/0.7/rand/distributions/index.html

##### petgraph

[![badge][petgraph-crate-badge-v]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-docs]][petgraph-crate-docs]
[![badge][petgraph-crate-badge-l]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-d]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-stars]][petgraph-crate-stars]
[![badge][petgraph-crate-badge-open-issues]][petgraph-crate-open-issues]

グラフ

###### Version

v0.5.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@bluss][petgraph-crate-bluss]氏が管理している

###### Details

[`Graph`][petgraph-crate-graph], [`StableGraph`][petgraph-crate-stable-graph], [`GraphMap`][petgraph-crate-graph-map], [`Csr`][petgraph-crate-csr]に加え[`UnionFind`][petgraph-crate-union-find]を提供する。
またv0.5.0で[`MatrixGraph`][petgraph-crate-matrix-graph]が追加された。

[Boostのグラフ関連][petgraph-crate-boost]や今回Pythonへの導入が確定（？）した[NetworkX][petgraph-crate-networkx]のようなもの。
[グラフをgraphviz形式で表示する][petgraph-crate-dot]機能もあり、グラフの形がわからなくなったときにさっと図示できる。

TODO: BoostやNetworkXとの比較

###### Examples

- [`examples/abc054-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc054-c.rs)
- [`examples/abc073-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc073-d.rs)
- [`examples/atc001-b.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/atc001-b.rs)

[petgraph-crate-latest]:            https://crates.io/crates/petgraph
[petgraph-crate-docs]:              https://docs.rs/petgraph
[petgraph-crate-stars]:             https://github.com/petgraph/petgraph/stargazers
[petgraph-crate-open-issues]:       https://github.com/petgraph/petgraph/issues
[petgraph-crate-badge-v]:           https://img.shields.io/crates/v/petgraph?label=latest
[petgraph-crate-badge-docs]:        https://docs.rs/petgraph/badge.svg
[petgraph-crate-badge-l]:           https://img.shields.io/crates/l/petgraph
[petgraph-crate-badge-d]:           https://img.shields.io/crates/d/petgraph
[petgraph-crate-badge-stars]:       https://img.shields.io/github/stars/petgraph/petgraph?style=social
[petgraph-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/petgraph/petgraph?style=social

[petgraph-crate-bluss]:        https://github.com/bluss
[petgraph-crate-graph]:        https://docs.rs/petgraph/0.5/petgraph/graph/struct.Graph.html
[petgraph-crate-stable-graph]: https://docs.rs/petgraph/0.5/petgraph/stable_graph/struct.StableGraph.html
[petgraph-crate-graph-map]:    https://docs.rs/petgraph/0.5/petgraph/graphmap/struct.GraphMap.html
[petgraph-crate-matrix-graph]: https://docs.rs/petgraph/0.5/petgraph/matrix_graph/struct.MatrixGraph.html
[petgraph-crate-csr]:          https://docs.rs/petgraph/0.5/petgraph/csr/struct.Csr.html
[petgraph-crate-union-find]:   https://docs.rs/petgraph/0.5/petgraph/unionfind/struct.UnionFind.html
[petgraph-crate-boost]:        https://www.boost.org/doc/libs/1_71_0/libs/graph/doc/graph_concepts.html
[petgraph-crate-networkx]:     https://networkx.github.io/documentation/stable/
[petgraph-crate-dot]:          https://docs.rs/petgraph/0.5/petgraph/dot/struct.Dot.html

##### euclid

[![badge][euclid-crate-badge-v]][euclid-crate-latest]
[![badge][euclid-crate-badge-docs]][euclid-crate-docs]
[![badge][euclid-crate-badge-l]][euclid-crate-latest]
[![badge][euclid-crate-badge-d]][euclid-crate-latest]
[![badge][euclid-crate-badge-stars]][euclid-crate-stars]
[![badge][euclid-crate-badge-open-issues]][euclid-crate-open-issues]

幾何

###### Version

v0.20.7

###### How popular

- リポジトリが[@servo][euclid-crate-servo]下にある

###### Details

TODO

[euclid-crate-latest]:            https://crates.io/crates/euclid
[euclid-crate-docs]:              https://docs.rs/euclid
[euclid-crate-stars]:             https://github.com/servo/euclid/stargazers
[euclid-crate-open-issues]:       https://github.com/servo/euclid/issues
[euclid-crate-badge-v]:           https://img.shields.io/crates/v/euclid?label=latest
[euclid-crate-badge-docs]:        https://docs.rs/euclid/badge.svg
[euclid-crate-badge-l]:           https://img.shields.io/crates/l/euclid
[euclid-crate-badge-d]:           https://img.shields.io/crates/d/euclid
[euclid-crate-badge-stars]:       https://img.shields.io/github/stars/servo/euclid?style=social
[euclid-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/servo/euclid?style=social

[euclid-crate-servo]: https://github.com/servo

##### primal

[![badge][primal-crate-badge-v]][primal-crate-latest]
[![badge][primal-crate-badge-docs]][primal-crate-docs]
[![badge][primal-crate-badge-l]][primal-crate-latest]
[![badge][primal-crate-badge-d]][primal-crate-latest]
[![badge][primal-crate-badge-stars]][primal-crate-stars]
[![badge][primal-crate-badge-open-issues]][primal-crate-open-issues]

素数

###### Version

v0.2.3

###### Sub-crates

- primal-check v0.2.3    [![badge][primal-crate-primal-check-crate-badge-v]][primal-crate-primal-check-crate-latest]        [![badge][primal-crate-primal-check-crate-badge-d]][primal-crate-primal-check-crate-latest]
- primal-estimate v0.2.1 [![badge][primal-crate-primal-estimate-crate-badge-v]][primal-crate-primal-estimate-crate-latest]  [![badge][primal-crate-primal-estimate-crate-badge-d]][primal-crate-primal-estimate-crate-latest]
- primal-sieve v0.2.9    [![badge][primal-crate-primal-sieve-crate-badge-v]][primal-crate-primal-sieve-crate-latest]        [![badge][primal-crate-primal-sieve-crate-badge-d]][primal-crate-primal-sieve-crate-latest]

###### How popular

-

###### Details

`primal-check`は[`miller_rabin`][primal-crate-primal-check-crate-miller-rabin], [`as_prime_power`][primal-crate-primal-check-crate-as-prime-power], [`as_perfect_power`][primal-crate-primal-check-crate-as-perfect-power]を提供する。

`primal-estimate`は[`nth_prime`][primal-crate-primal-estimate-crate-nth-prime], [`prime_pi`][primal-crate-primal-estimate-crate-prime-pi]を提供する。

`primal-sieve`は[`Primes`][primal-crate-primal-sieve-crate-primes], [`Sieve`][primal-crate-primal-sieve-crate-sieve],  [`StreamingSieve`][primal-crate-primal-sieve-crate-streaming-sieve]を提供する。

###### Examples

```rust
use primal::Sieve;

let sieve = Sieve::new(100);

assert!(sieve.is_prime(97));
assert_eq!(sieve.nth_prime(25), 97);
assert_eq!(sieve.prime_pi(97), 25);
itertools::assert_equal(sieve.primes_from(10).take(3), vec![11, 13, 17]);
assert_eq!(sieve.factor(991 << 54), Ok(vec![(2, 54), (991, 1)]));
```

[primal-crate-latest]:            https://crates.io/crates/primal
[primal-crate-docs]:              https://docs.rs/primal
[primal-crate-stars]:             https://github.com/huonw/primal/stargazers
[primal-crate-open-issues]:       https://github.com/huonw/primal/issues
[primal-crate-badge-v]:           https://img.shields.io/crates/v/primal?label=latest
[primal-crate-badge-docs]:        https://docs.rs/primal/badge.svg
[primal-crate-badge-l]:           https://img.shields.io/crates/l/primal
[primal-crate-badge-d]:           https://img.shields.io/crates/d/primal
[primal-crate-badge-stars]:       https://img.shields.io/github/stars/huonw/primal?style=social
[primal-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/huonw/primal?style=social

[primal-crate-primal-check-crate-current]:          https://crates.io/crates/primal-check/0.2.3
[primal-crate-primal-estimate-crate-current]:       https://crates.io/crates/primal-estimate/0.2.1
[primal-crate-primal-sieve-crate-current]:          https://crates.io/crates/primal-sieve/0.2.9
[primal-crate-primal-check-crate-latest]:           https://crates.io/crates/primal-check
[primal-crate-primal-estimate-crate-latest]:        https://crates.io/crates/primal-estimate
[primal-crate-primal-sieve-crate-latest]:           https://crates.io/crates/primal-sieve
[primal-crate-primal-check-crate-badge-v]:          https://img.shields.io/crates/v/primal-check?label=latest
[primal-crate-primal-estimate-crate-badge-v]:       https://img.shields.io/crates/v/primal-estimate?label=latest
[primal-crate-primal-sieve-crate-badge-v]:          https://img.shields.io/crates/v/primal-sieve?label=latest
[primal-crate-primal-check-crate-badge-d]:          https://img.shields.io/crates/d/primal-check
[primal-crate-primal-estimate-crate-badge-d]:       https://img.shields.io/crates/d/primal-estimate
[primal-crate-primal-sieve-crate-badge-d]:          https://img.shields.io/crates/d/primal-sieve

[primal-crate-primal-check-crate]:                  https://crates.io/crates/primal-check
[primal-crate-primal-check-crate-badge-v]:          https://img.shields.io/crates/v/primal-check
[primal-crate-primal-check-crate-miller-rabin]:     https://docs.rs/primal-check/0.2/primal_check/fn.miller_rabin.html
[primal-crate-primal-check-crate-as-prime-power]:   https://docs.rs/primal-check/0.2/primal_check/fn.as_prime_power.html
[primal-crate-primal-check-crate-as-perfect-power]: https://docs.rs/primal-check/0.2/primal_check/fn.as_perfect_power.html
[primal-crate-primal-estimate-crate]:               https://crates.io/crates/primal-estimate
[primal-crate-primal-estimate-crate-badge-v]:       https://img.shields.io/crates/v/primal-estimate
[primal-crate-primal-estimate-crate-nth-prime]:     https://docs.rs/primal-estimate/0.2/primal_estimate/fn.nth_prime.html
[primal-crate-primal-estimate-crate-prime-pi]:      https://docs.rs/primal-estimate/0.2/primal_estimate/fn.prime_pi.html
[primal-crate-primal-sieve-crate]:                  https://crates.io/crates/primal-sieve
[primal-crate-primal-sieve-crate-badge-v]:          https://img.shields.io/crates/v/primal-sieve
[primal-crate-primal-sieve-crate-primes]:           https://docs.rs/primal-sieve/0.2/primal_sieve/struct.Primes.html
[primal-crate-primal-sieve-crate-sieve]:            https://docs.rs/primal-sieve/0.2/primal_sieve/struct.Sieve.html
[primal-crate-primal-sieve-crate-streaming-sieve]:  https://docs.rs/primal-sieve/0.2/primal_sieve/struct.StreamingSieve.html

##### indexmap

[![badge][indexmap-crate-badge-v]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-docs]][indexmap-crate-docs]
[![badge][indexmap-crate-badge-l]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-d]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-stars]][indexmap-crate-stars]
[![badge][indexmap-crate-badge-open-issues]][indexmap-crate-open-issues]

挿入順を保持するhash table

###### Version

v1.3.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@bluss][indexmap-crate-bluss]氏が管理している
- [rust-lang/rust][indexmap-crate-rust-lang-rust]で使われている

###### Details

[`IndexMap`][indexmap-crate-index-map], [`IndexSet`][indexmap-crate-index-set]とそれらの[maplit](#maplit)風のコンストラクタ用マクロ[`indexmap!`][indexmap-crate-indexmap], [`indexset!`][indexmap-crate-indexset]を提供する。

C++の[`boost::multi_index::multi_index_container`][indexmap-crate-boost-multi-index-containers] (を使ったもの)やJavaの[`java.util.LinkedHashMap`][indexmap-crate-java-linked-hash-map]、C#の[`System.Collections.Specialized.OrderedDictionary`][indexmap-crate-csharp-ordered-dictionary]、Pythonの[`collections.OrderedDict`][indexmap-crate-python-ordered-dict]のようなもの。

前は[ordermap][indexmap-crate-ordermap-crate]という名前のクレートだった。~~こちらも2019-12-15+09:00現在、Playgroundで利用可能である。~~

[indexmap-crate-latest]:            https://crates.io/crates/indexmap
[indexmap-crate-docs]:              https://docs.rs/indexmap
[indexmap-crate-stars]:             https://github.com/bluss/indexmap/stargazers
[indexmap-crate-open-issues]:       https://github.com/bluss/indexmap/issues
[indexmap-crate-badge-v]:           https://img.shields.io/crates/v/indexmap?label=latest
[indexmap-crate-badge-docs]:        https://docs.rs/indexmap/badge.svg
[indexmap-crate-badge-l]:           https://img.shields.io/crates/l/indexmap
[indexmap-crate-badge-d]:           https://img.shields.io/crates/d/indexmap
[indexmap-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/indexmap?style=social
[indexmap-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/indexmap?style=social

[indexmap-crate-bluss]:                        https://github.com/bluss
[indexmap-crate-rust-lang-rust]:               https://github.com/rust-lang/rust
[indexmap-crate-index-map]:                    https://docs.rs/indexmap/1/indexmap/map/struct.IndexMap.html
[indexmap-crate-index-set]:                    https://docs.rs/indexmap/1/indexmap/set/struct.IndexSet.html
[indexmap-crate-indexmap]:                     https://docs.rs/indexmap/1/indexmap/macro.indexmap.html
[indexmap-crate-indexset]:                     https://docs.rs/indexmap/1/indexmap/macro.indexset.html
[indexmap-crate-boost-multi-index-containers]: https://www.boost.org/doc/libs/1_71_0/libs/multi_index/doc/index.html
[indexmap-crate-java-linked-hash-map]:         https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html
[indexmap-crate-csharp-ordered-dictionary]:    https://docs.microsoft.com/en-us/dotnet/api/system.collections.specialized.ordereddictionary?view=netframework-4.8
[indexmap-crate-python-ordered-dict]:          https://docs.python.org/3.8/library/collections.html#collections.OrderedDict
[indexmap-crate-ordermap-crate]:               https://crates.io/crates/ordermap

##### regex

[![badge][regex-crate-badge-v]][regex-crate-latest]
[![badge][regex-crate-badge-docs]][regex-crate-docs]
[![badge][regex-crate-badge-l]][regex-crate-latest]
[![badge][regex-crate-badge-d]][regex-crate-latest]
[![badge][regex-crate-badge-stars]][regex-crate-stars]
[![badge][regex-crate-badge-open-issues]][regex-crate-open-issues]

正規表現

###### Version

v1.3.3

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [pre 1.0時代に`libregex`としてRust本体にバンドルされていた][regex-crate-rust-issue]
- リポジトリが[@rust-lang][regex-crate-rust-lang]にある
- [clippy(公式のlinter)にこのクレート用のルールがある][regex-crate-clippy-rules-regex]
- [CodinGameで使用可能][regex-crate-codingame-faq]

###### Details

`str`用の[`regex::Regex`][regex-crate-regex-regex]と`[u8]`用の[`regex::bytes::Regex`][regex-crate-regex-regex-bytes-regex]を提供する。

通常のコーディングでは[lazy\_static](#lazy_static)(あるいは[once\_cell][regex-crate-once-cell-crate])を用いるのが一般的。

###### Examples

- [`examples/arc065-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/arc065-c.rs)

[regex-crate-latest]:            https://crates.io/crates/regex
[regex-crate-docs]:              https://docs.rs/regex
[regex-crate-stars]:             https://github.com/rust-lang/regex/stargazers
[regex-crate-open-issues]:       https://github.com/rust-lang/regex/issues
[regex-crate-badge-v]:           https://img.shields.io/crates/v/regex?label=latest
[regex-crate-badge-docs]:        https://docs.rs/regex/badge.svg
[regex-crate-badge-l]:           https://img.shields.io/crates/l/regex
[regex-crate-badge-d]:           https://img.shields.io/crates/d/regex
[regex-crate-badge-stars]:       https://img.shields.io/github/stars/rust-lang/regex?style=social
[regex-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-lang/regex?style=social

[regex-crate-rust-issue]:              https://github.com/rust-lang/rust/pull/21458
[regex-crate-rust-lang]:               https://github.com/rust-lang
[regex-crate-clippy-rules-regex]:      https://rust-lang.github.io/rust-clippy/master/index.html#regex
[regex-crate-once-cell-crate]:         https://crates.io/crates/once_cell
[regex-crate-codingame-faq]:           https://www.codingame.com/faq
[regex-crate-regex-regex]:             https://docs.rs/regex/1/regex/struct.Regex.html
[regex-crate-regex-regex-bytes-regex]: https://docs.rs/regex/1/regex/bytes/index.html

##### nom

[![badge][nom-crate-badge-v]][nom-crate-latest]
[![badge][nom-crate-badge-docs]][nom-crate-docs]
[![badge][nom-crate-badge-l]][nom-crate-latest]
[![badge][nom-crate-badge-d]][nom-crate-latest]
[![badge][nom-crate-badge-stars]][nom-crate-stars]
[![badge][nom-crate-badge-open-issues]][nom-crate-open-issues]

パーサーコンビネータ

###### Version

v5.0.1

###### How popular

- ~~2019-12-15+09:00現在Rust Playgroundで使用可能~~ (外れました)

###### Details

Rustにはパーサーコンビネータのライブラリがいくつかあるがその中でのデファクトスタンダード。

v5より前はマクロによるDSLで記述する形だったがv5から関数で構成する形になった。
ググるときは注意。

[AtCoder上の構文解析問題リスト - Qiita](https://qiita.com/phocom/items/d7fdf6b885ac9cb7734a)

[Rustのパーサコンビネータライブラリnom 5.0を使ってみた - Qiita](https://qiita.com/dalance/items/7e6a5ea3befb8e0cec5e)

###### Examples

[nom-crate-latest]:            https://crates.io/crates/nom
[nom-crate-docs]:              https://docs.rs/nom
[nom-crate-stars]:             https://github.com/Geal/nom/stargazers
[nom-crate-open-issues]:       https://github.com/Geal/nom/issues
[nom-crate-badge-v]:           https://img.shields.io/crates/v/nom?label=latest
[nom-crate-badge-docs]:        https://docs.rs/nom/badge.svg
[nom-crate-badge-l]:           https://img.shields.io/crates/l/nom
[nom-crate-badge-d]:           https://img.shields.io/crates/d/nom
[nom-crate-badge-stars]:       https://img.shields.io/github/stars/Geal/nom?style=social
[nom-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/Geal/nom?style=social

##### aho-corasick

[![badge][aho-corasick-crate-badge-v]][aho-corasick-crate-latest]
[![badge][aho-corasick-crate-badge-docs]][aho-corasick-crate-docs]
[![badge][aho-corasick-crate-badge-l]][aho-corasick-crate-latest]
[![badge][aho-corasick-crate-badge-d]][aho-corasick-crate-latest]
[![badge][aho-corasick-crate-badge-stars]][aho-corasick-crate-stars]
[![badge][aho-corasick-crate-badge-open-issues]][aho-corasick-crate-open-issues]

Aho–Corasick

###### Version

v0.7.6

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@BurntSushi][aho-corasick-crate-burntsushi]氏が管理している

###### Details

[`AhoCorasick`][aho-corasick-crate-aho-corasick], [`AhoCorasickBuilder`][aho-corasick-crate-aho-corasick-builder]を提供する。

[`regex`](#regex)の依存。
外すこともできるが[その場合マッチが数倍遅くなるらしい][aho-corasick-crate-performance-features]。

[aho-corasick-crate-latest]:            https://crates.io/crates/aho-corasick
[aho-corasick-crate-docs]:              https://docs.rs/aho-corasick
[aho-corasick-crate-stars]:             https://github.com/BurntSushi/aho-corasick/stargazers
[aho-corasick-crate-open-issues]:       https://github.com/BurntSushi/aho-corasick/issues
[aho-corasick-crate-badge-v]:           https://img.shields.io/crates/v/aho-corasick?label=latest
[aho-corasick-crate-badge-docs]:        https://docs.rs/aho-corasick/badge.svg
[aho-corasick-crate-badge-l]:           https://img.shields.io/crates/l/aho-corasick
[aho-corasick-crate-badge-d]:           https://img.shields.io/crates/d/aho-corasick
[aho-corasick-crate-badge-stars]:       https://img.shields.io/github/stars/BurntSushi/aho-corasick?style=social
[aho-corasick-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/BurntSushi/aho-corasick?style=social

[aho-corasick-crate-burntsushi]:           https://github.com/BurntSushi
[aho-corasick-crate-aho-corasick]:         https://docs.rs/aho-corasick/0.7.6/aho_corasick/struct.AhoCorasick.html
[aho-corasick-crate-aho-corasick-builder]: https://docs.rs/aho-corasick/0.7.6/aho_corasick/struct.AhoCorasickBuilder.html
[aho-corasick-crate-rev-deps]:             https://crates.io/crates/aho-corasick/reverse_dependencies
[aho-corasick-crate-performance-features]: https://docs.rs/regex/1.3.1/regex/index.html#performance-features

##### strsim

[![badge][strsim-crate-badge-v]][strsim-crate-latest]
[![badge][strsim-crate-badge-docs]][strsim-crate-docs]
[![badge][strsim-crate-badge-l]][strsim-crate-latest]
[![badge][strsim-crate-badge-d]][strsim-crate-latest]
[![badge][strsim-crate-badge-stars]][strsim-crate-stars]
[![badge][strsim-crate-badge-open-issues]][strsim-crate-open-issues]

> Implementations of string similarity metrics.

###### Version

v0.9.3

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

`hamming`や`jaro`等2つの`str`の"similarity"を計算する関数を多数提供する。

[strsim-crate-latest]:            https://crates.io/crates/strsim
[strsim-crate-docs]:              https://docs.rs/strsim
[strsim-crate-stars]:             https://github.com/dguo/strsim-rs/stargazers
[strsim-crate-open-issues]:       https://github.com/dguo/strsim-rs/issues
[strsim-crate-badge-v]:           https://img.shields.io/crates/v/strsim?label=latest
[strsim-crate-badge-docs]:        https://docs.rs/strsim/badge.svg
[strsim-crate-badge-l]:           https://img.shields.io/crates/l/strsim
[strsim-crate-badge-d]:           https://img.shields.io/crates/d/strsim
[strsim-crate-badge-stars]:       https://img.shields.io/github/stars/dguo/strsim-rs?style=social
[strsim-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/dguo/strsim-rs?style=social

##### lazy\_static

[![badge][lazy-static-crate-badge-v]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-docs]][lazy-static-crate-docs]
[![badge][lazy-static-crate-badge-l]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-d]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-stars]][lazy-static-crate-stars]
[![badge][lazy-static-crate-badge-open-issues]][lazy-static-crate-open-issues]

staticアイテムの遅延初期化

###### Version

v1.4.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@rust-lang-nursery][lazy-static-crate-rust-lang-nursery]下で管理されている
- [rust-lang/rust][lazy-static-crate-rust-lang-rust]で使われている
- [rust-lang/cargo][lazy-static-crate-rust-lang-cargo]で使われている

###### Details

[Rustのstaticいろいろ - 簡潔なQ][lazy-static-crate-hatenablog-static-items]

[`lazy_static!`][lazy-static-crate-lazy-static]を提供する。

Rustではthread safetyとmutabilityの制限が厳しいので他の言語のような感覚で使えるグローバル変数というのは無い。
Rust入門者にとっては`static mut`がそれのように見えるかもしれないが[2018 editionで『デフォルトでエラー』を越えて機能ごと削除しようと提案された][lazy-static-crate-rust-issue-53639]程度には危険かつ嬉しくないものと見做されている。

[競技プログラミングにてミュータブルなグローバル変数を使ってみたら書くスピードが上がりそう - Qiita](https://qiita.com/Cassin01/items/a2b67e200e87b61f41fa)

↓

[static mutの危険性 - Qiita](https://qiita.com/qnighy/items/46dbf8d2aff7c2531f4e) ※ [Rust 1.39で`const_vec_new`は安定化された][lazy-static-crate-playground]

では入門者ではない人はどうなのかというとプログラミングコンテストでもそれ以外でも**基本的には**グローバルな状態を避け、明示的に引数で引き回す傾向にある。
なのでグローバル変数のようなものは他の言語と比べれば見る機会はそう多くはない。
実際AtCoderのいくつかのコンテストでのRustのコードを[見た][lazy-static-crate-atcoder-submissions]限り`static mut`も`thread_local!`も使っている人は極僅かだった(TODO: Codeforces等はどうなのか)。

とはいえ普段のコンテストのときのような小さいコードを短時間で書くときはグローバル変数が欲しくなるような人はそれなりにいると考えられる。
特にRust入門者にとっては。
グローバルな状態を持ちたくなったとき`static mut`の他には上での記事の分類のうち2つ、その状態に触れるスレッドが一つなら4つの選択肢がある。

- 静的変数 (`static`)
    - 非スコープ借用される静的変数
        - 組み込み `static`
        - `lazy_static!`
    - スコープ借用される静的変数
        - `thread_local!`
        - `scoped_thread_local!`

※ 上の記事での分類

組み込み`static`は`std::sync::atomic::Atomic*`くらいしか使えない。

`thread_local!`は良さそうだが`LocalKey<RefCell<_>>`は中身を1つ呼ぶごとにネストを一段深くする必要がある。
なぜならthread localなオブジェクトはスレッドの終了時にデストラクトされる**かもしれず**、`&'static _`の形で持ち出せると危険であるため。
逆に(`lazy_static!`と比較しての)メリットとしてはパフォーマンスの向上とデッドロック (TLE)がパニック (RE)になることである。

ネストを生じない方法でやる方法はあるにはあり、`RefCell`のようなインターフェイスを提供する[`ref_thread_local`][lazy-static-crate-ref-thread-local-crate]というクレートがあるが以下の理由により提案に入れていない。

- `v0.0.0`である。補足すると`cargo new`で作られるパッケージのデフォルトのバージョンは`0.1.0`でありわざわざ下げている。インパクトが強く使う側の不安を誘いそう
- デザイン自体は安全そうに見えるが実装が本当に完全にsoundかどうか判断がつかない
- 総DL数が[![badge][lazy-static-crate-ref-thread-local-crate-badge-d]][lazy-static-crate-ref-thread-local-crate]でreverse dependenciesは2。低くはないものの上2つを考えると微妙

`scoped_thread_local!`は(TODO: 多分不要)

そして最後に`lazy_static!`だが他の3つのようなデメリットが無く、また(競プロ以外で)Rustを使っている人にとっては馴染み深い。
lazy\_staticクレートを導入することでユーザに選択肢を与えることができる。

ちなみに[regex](#regex)では[`lazy_static!`の上で`Regex`のコンパイルを行なうことを推奨][lazy-static-crate-regex-crate-example]している。
人によってはこれをスニペットにしているかもしれない。

同様な機能を提供するクレートとして[once\_cell][lazy-static-crate-once-cell-crate]というのもある。

参考:

###### Examples

Before:

```rust
static mut VALUES: Vec<i32> = Vec::new();

unsafe {
    VALUES.extend_from_slice(&[1, 2, 3, 4]);
    assert_eq!(&*VALUES, &[1, 2, 3, 4]);
}
```

After:

```rust
use lazy_static::lazy_static;
use std::sync::Mutex;

lazy_static! {
    static ref VALUES: Mutex<Vec<i32>> = Mutex::default();
}

let mut values = VALUES.lock().unwrap();
values.extend_from_slice(&[1, 2, 3, 4]);
assert_eq!(&*values, &[1, 2, 3, 4]);
```

- [`examples/arc065-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/arc065-c.rs)

[lazy-static-crate-docs]:              https://docs.rs/lazy_static
[lazy-static-crate-latest]:            https://crates.io/crates/lazy_static
[lazy-static-crate-stars]:             https://github.com/rust-lang-nursery/lazy-static.rs/stargazers
[lazy-static-crate-open-issues]:       https://github.com/rust-lang-nursery/lazy-static.rs/issues
[lazy-static-crate-badge-v]:           https://img.shields.io/crates/v/lazy_static?label=latest
[lazy-static-crate-badge-docs]:        https://docs.rs/lazy_static/badge.svg
[lazy-static-crate-badge-l]:           https://img.shields.io/crates/l/lazy_static
[lazy-static-crate-badge-d]:           https://img.shields.io/crates/d/lazy_static
[lazy-static-crate-badge-stars]:       https://img.shields.io/github/stars/rust-lang-nursery/lazy-static.rs?style=social
[lazy-static-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-lang-nursery/lazy-static.rs?style=social

[lazy-static-crate-rust-lang-nursery]:              https://github.com/rust-lang-nursery
[lazy-static-crate-rust-lang-rust]:                 https://github.com/rust-lang/rust
[lazy-static-crate-rust-lang-cargo]:                https://github.com/rust-lang/cargo
[lazy-static-crate-hatenablog-static-items]:        https://qnighy.hatenablog.com/entry/2018/06/17/190000
[lazy-static-crate-lazy-static]:                    https://docs.rs/lazy_static/1/lazy_static/macro.lazy_static.html
[lazy-static-crate-rust-issue-53639]:               https://github.com/rust-lang/rust/issues/53639
[lazy-static-crate-atcoder-submissions]:            https://gist.github.com/qryxip/d154944658df7d31e926993d675378a3
[lazy-static-crate-ref-thread-local-crate]:         https://crates.io/crates/ref_thread_local
[lazy-static-crate-ref-thread-local-crate-badge-d]: https://img.shields.io/crates/d/ref_thread_local?label=
[lazy-static-crate-once-cell-crate]:                https://crates.io/crates/once_cell
[lazy-static-crate-regex-crate-example]:            https://docs.rs/regex/1.3.1/regex/#example-avoid-compiling-the-same-regex-in-a-loop
[lazy-static-crate-playground]:                     https://play.rust-lang.org/?version=stable&mode=debug&edition=2018&gist=12711de332c244afba865e04b7e8b89e

##### approx

[![badge][approx-crate-badge-v]][approx-crate-latest]
[![badge][approx-crate-badge-docs]][approx-crate-docs]
[![badge][approx-crate-badge-l]][approx-crate-latest]
[![badge][approx-crate-badge-d]][approx-crate-latest]
[![badge][approx-crate-badge-stars]][approx-crate-stars]
[![badge][approx-crate-badge-open-issues]][approx-crate-open-issues]

浮動小数点数の比較

###### Version

v0.3.2

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

[`AbsDiffEq`][approx-crate-abs-diff-eq], [`RelativeEq`][approx-crate-relative-eq], [`UlpsEq`][approx-crate-ulps-eq]及び`{, assert_}{abs_diff, relative, ulps}_{eq, ne}!`マクロを提供する。

TODO: 必要となるとき

[approx-crate-latest]:            https://crates.io/crates/approx
[approx-crate-docs]:              https://docs.rs/approx
[approx-crate-stars]:             https://github.com/brendanzab/approx/stargazers
[approx-crate-open-issues]:       https://github.com/brendanzab/approx/issues
[approx-crate-badge-v]:           https://img.shields.io/crates/v/approx?label=latest
[approx-crate-badge-docs]:        https://docs.rs/approx/badge.svg
[approx-crate-badge-l]:           https://img.shields.io/crates/l/approx
[approx-crate-badge-d]:           https://img.shields.io/crates/d/approx
[approx-crate-badge-stars]:       https://img.shields.io/github/stars/brendanzab/approx?style=social
[approx-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/brendanzab/approx?style=social

[approx-crate-abs-diff-eq]: https://docs.rs/approx/0.3/approx/trait.AbsDiffEq.html
[approx-crate-relative-eq]: https://docs.rs/approx/0.3/approx/trait.RelativeEq.html
[approx-crate-ulps-eq]:     https://docs.rs/approx/0.3/approx/trait.UlpsEq.html

##### ordered-float

[![badge][ordered-float-crate-badge-v]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-docs]][ordered-float-crate-docs]
[![badge][ordered-float-crate-badge-l]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-d]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-stars]][ordered-float-crate-stars]
[![badge][ordered-float-crate-badge-open-issues]][ordered-float-crate-open-issues]

`Ord`/`Eq`を実装する[`NotNan<f64>`][ordered-float-not-nan], [`OrderedFloat<f64>`][ordered-float-ordered-float]

###### Version

v1.0.2

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

Rustの比較演算子用のインターフェイスには[`Eq`][ordered-float-crate-partial-eq], [`Ord`][ordered-float-crate-partial-ord]の他に[`PartialEq`][ordered-float-crate-ord], [`PartialEq`][ordered-float-crate-ord]がある。
具体的な要請はリンク先参照。
比較演算子には`PartialEq`と`PartialOrd`が使われる。

何故このような区分があるのかというと一つは浮動小数点数のためである。
`f32`, `f64`は`PartialEq`, `PartialOrd`であるが`Eq`, `Ord`ではない。
というのもIEEE 754においては`==`の反射律すら期待してはならないからである。
他の言語においても配列のソートや順序を使うデータ構造の構築に`NaN`を混ぜるとその結果は保証されない。
[C++に至っては鼻から悪魔が出てくる][ordered-float-crate-qnighys-blog]。

Rustではこのような関数やデータ構造に要素がtotal orderであることを要求することで『浮動小数点数をソートしたら何か変』という事態を防いでいる。
で、我々Rustユーザーがソート等にどうやって浮動小数点数を使うのかというと..ソートに関しては以下のようにすればいい。
この場合、`NaN`が混じっていると`.unwrap()`の部分でpanicする。

```rust
let mut xs = vec![2.0, 1.0, 0.0];
xs.sort_by(|a, b| a.partial_cmp(b).unwrap());
```

これが[`BTreeMap`][ordered-float-b-tree-map]や[`BinaryHeap`][ordered-float-binary-heap]等のデータ構造になるとこうはいかない。
`f64`に対するnewtypeが必要になる。

`ordered-float`は[`NotNan`][ordered-float-not-nan]と[`OrderedFloat`][ordered-float-ordered-float]を提供する。
これらは普通に四則演算したりprintできる。
自分でやるとただラップするだけでも結構しんどい。
そして本提案リストにある[`num-derive`](#num-derive)や[`derive_more`](#derive_more)は実装自体のカスタマイズができないのであまり助けにならない。

`NotNan`は中身として`NaN`を拒否する。
四則演算の結果`NaN`になったのなら整数型と同様にpanicする。
ただしこちらはrelease buildでもチェックされる。

`OrderedFloat`は`NaN`を許容するがそれを『最大の値であり、自身と等しい』としている。

###### Examples

Before:

```rust
use itertools::Itertools as _;

use std::cmp;
use std::collections::BTreeSet;

#[derive(PartialEq, PartialOrd, Debug)]
struct DirtyOrd(f64);

// The inner value cannot be `NaN`... probably!
impl Eq for DirtyOrd {}

impl Ord for DirtyOrd {
    fn cmp(&self, rhs: &Self) -> cmp::Ordering {
        self.partial_cmp(rhs).unwrap()
    }
}

let mut set = BTreeSet::new();
set.insert(DirtyOrd(10.0 + 1.1));
set.insert(DirtyOrd(30.0 + 3.3));
set.insert(DirtyOrd(20.0 + 2.2));

assert_eq!(set.iter().map(|DirtyOrd(x)| x).join(" "), "11.1 22.2 33.3");
```

After:

```rust
use itertools::Itertools as _;
use ordered_float::NotNan;

use std::collections::BTreeSet;

let mut set = BTreeSet::new();
set.insert("10.0".parse::<NotNan<_>>().unwrap() + 1.1);
set.insert("30.0".parse::<NotNan<_>>().unwrap() + 3.3);
set.insert("20.0".parse::<NotNan<_>>().unwrap() + 2.2);

assert_eq!(set.iter().join(" "), "11.1 22.2 33.3");
```

[ordered-float-crate-latest]:            https://crates.io/crates/ordered-float
[ordered-float-crate-docs]:              https://docs.rs/ordered-float
[ordered-float-crate-stars]:             https://github.com/reem/rust-ordered-float/stargazers
[ordered-float-crate-open-issues]:       https://github.com/reem/rust-ordered-float/issues
[ordered-float-crate-badge-v]:           https://img.shields.io/crates/v/ordered-float?label=latest
[ordered-float-crate-badge-docs]:        https://docs.rs/ordered-float/badge.svg
[ordered-float-crate-badge-l]:           https://img.shields.io/crates/l/ordered-float
[ordered-float-crate-badge-d]:           https://img.shields.io/crates/d/ordered-float
[ordered-float-crate-badge-stars]:       https://img.shields.io/github/stars/reem/rust-ordered-float?style=social
[ordered-float-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/reem/rust-ordered-float?style=social

[ordered-float-not-nan]:            https://docs.rs/ordered-float/1/ordered_float/struct.NotNan.html
[ordered-float-ordered-float]:      https://docs.rs/ordered-float/1/ordered_float/struct.OrderedFloat.html
[ordered-float-crate-partial-eq]:   https://doc.rust-lang.org/stable/std/cmp/trait.PartialEq.html
[ordered-float-crate-partial-ord]:  https://doc.rust-lang.org/stable/std/cmp/trait.PartialOrd.html
[ordered-float-crate-eq]:           https://doc.rust-lang.org/stable/std/cmp/trait.Eq.html
[ordered-float-crate-ord]:          https://doc.rust-lang.org/stable/std/cmp/trait.Ord.html
[ordered-float-crate-qnighys-blog]: https://qnighy.hatenablog.com/entry/20100715/1279160054
[ordered-float-b-tree-map]:         https://doc.rust-lang.org/stable/std/collections/struct.BTreeMap.html
[ordered-float-binary-heap]:        https://doc.rust-lang.org/stable/std/collections/struct.BinaryHeap.html

##### ascii

[![badge][ascii-crate-badge-v]][ascii-crate-latest]
[![badge][ascii-crate-badge-docs]][ascii-crate-docs]
[![badge][ascii-crate-badge-l]][ascii-crate-latest]
[![badge][ascii-crate-badge-d]][ascii-crate-latest]
[![badge][ascii-crate-badge-stars]][ascii-crate-stars]
[![badge][ascii-crate-badge-open-issues]][ascii-crate-open-issues]

ASCII文字列

###### Version

v1.0.0

###### How popular

- [pre 1.0時代`std`の一部だった歴史を持つ][ascii-crate-history]。

###### Details

[`AsciiChar`][ascii-crate-ascii-char], [`AsciiStr`][ascii-crate-ascii-str], [`AsciiString`][ascii-crate-ascii-string]を提供する。
それぞれの表現は`u8`, `[u8]`, `Vec<u8>`であり、チェック以外のオーバーヘッドは生じない。

`std`の範囲でASCII文字列を持つ方法には`str`, `String`と`[u8]`, `Vec<u8>`の2通りがある。
前者では`.as_bytes()[i]`とすれば`i`番目の文字を読むことができるが書き換えるのは面倒。
後者では楽にランダムアクセスできるが[`str`が持つメソッド][ascii-crate-str]が使えない。
`AsciiStr`, `AsciiString`はこの両方の長所を持つ。

###### Example

```rust
use ascii::{AsciiChar, AsciiStr};

let mut s = AsciiStr::from_ascii("abcde\n").unwrap().to_owned();
s[2] = AsciiChar::C;
assert_eq!(s, "abCde\n");
assert_eq!(s.trim_end(), "abCde");
```

TODO: 実際に嬉しい例があるはずだが見つからない!

[ascii-crate-latest]:            https://crates.io/crates/ascii
[ascii-crate-docs]:              https://docs.rs/ascii
[ascii-crate-stars]:             https://github.com/tomprogrammer/rust-ascii/stargazers
[ascii-crate-open-issues]:       https://github.com/tomprogrammer/rust-ascii/issues
[ascii-crate-badge-v]:           https://img.shields.io/crates/v/ascii?label=latest
[ascii-crate-badge-docs]:        https://docs.rs/ascii/badge.svg
[ascii-crate-badge-l]:           https://img.shields.io/crates/l/ascii
[ascii-crate-badge-d]:           https://img.shields.io/crates/d/ascii
[ascii-crate-badge-stars]:       https://img.shields.io/github/stars/tomprogrammer/rust-ascii?style=social
[ascii-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/tomprogrammer/rust-ascii?style=social

[ascii-crate-history]:      https://github.com/tomprogrammer/rust-ascii#history
[ascii-crate-ascii-char]:   https://docs.rs/ascii/1/ascii/enum.AsciiChar.html
[ascii-crate-ascii-str]:    https://docs.rs/ascii/1/ascii/enum.AsciiStr.html
[ascii-crate-ascii-string]: https://docs.rs/ascii/1/ascii/enum.AsciiString.html
[ascii-crate-str]:          https://doc.rust-lang.org/stable/std/primitive.str.html

##### permutohedron

[![badge][permutohedron-crate-badge-v]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-docs]][permutohedron-crate-docs]
[![badge][permutohedron-crate-badge-l]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-d]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-stars]][permutohedron-crate-stars]
[![badge][permutohedron-crate-badge-open-issues]][permutohedron-crate-open-issues]

Permutation生成

###### Version

v0.2.4

###### How popular

- [@bluss][permutohedron-crate-bluss]氏が管理している

###### Details

`[T] where T: Ord`の拡張メソッド`{prev, next}_permutation`と関数[`heap_recursive`][permutohedron-crate-heap-recursive]を提供する。

`heap_recursive`は名の通りHeapのアルゴリズムを使うもので`next_permutation`を連打するより少しだけパフォーマンスが良い。
また値の順序を要求しないので浮動小数点数でもそのまま使える（[`ordered-float`の項](#ordered-float)を参照）。
Rustにはdo-while文自体はないものの、下の例のような書きかたができるので順序が重要でない場合もどちらを使うかは好みと言えるだろう。
この関数は下で紹介する`superslice`には無い。

###### Examples

```rust
use permutohedron::LexicalPermutation as _;

let mut values = [1, 2, 3];
while {
    eprintln!("{:?}", values);
    values.next_permutation()
} {}
```

```rust
let mut values = [1, 2, 3];
permutohedron::heap_recursive(&mut values, |values| eprintln!("{:?}", values));
```

[permutohedron-crate-latest]:            https://crates.io/crates/permutohedron
[permutohedron-crate-docs]:              https://docs.rs/permutohedron
[permutohedron-crate-stars]:             https://github.com/bluss/permutohedron/stargazers
[permutohedron-crate-open-issues]:       https://github.com/bluss/permutohedron/issues
[permutohedron-crate-badge-v]:           https://img.shields.io/crates/v/permutohedron?label=latest
[permutohedron-crate-badge-docs]:        https://docs.rs/permutohedron/badge.svg
[permutohedron-crate-badge-l]:           https://img.shields.io/crates/l/permutohedron
[permutohedron-crate-badge-d]:           https://img.shields.io/crates/d/permutohedron
[permutohedron-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/permutohedron?style=social
[permutohedron-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/permutohedron?style=social

[permutohedron-crate-bluss]:          https://github.com/bluss
[permutohedron-crate-heap-recursive]: https://docs.rs/permutohedron/0.2/permutohedron/fn.heap_recursive.html

##### superslice

[![badge][superslice-crate-badge-v]][superslice-crate-latest]
[![badge][superslice-crate-badge-docs]][superslice-crate-docs]
[![badge][superslice-crate-badge-l]][superslice-crate-latest]
[![badge][superslice-crate-badge-d]][superslice-crate-latest]
[![badge][superslice-crate-badge-stars]][superslice-crate-stars]
[![badge][superslice-crate-badge-open-issues]][superslice-crate-open-issues]

スライスの強化

###### Version

v1.0.0

###### How popular

-

###### Details

スライスに対して以下の拡張メソッドを提供する。

- <code>&lt;\[\_\] as [Ext][superslice-crate-ext]&gt;::{lower, upper}\_bound{, \_by, \_by\_key}</code>

    Rust 1.17から[`BTreeSet::range`][superslice-crate-b-tree-set-range]が使えるのでC++のそれらよりは出番が無いかもしれない。

- <code>&lt;\[\_\] as [Ext][superslice-crate-ext]&gt;::equal\_range{, \_by, \_by\_key}</code>

    lower bound以上upper bound以下の範囲を返す。

- <code>&lt;\[\_\] as [Ext][superslice-crate-ext]&gt;::{next, prev}\_permutation</code>

    `permutohedron::heap_resursive`のようなものは提供していない。

- <code>&lt;\[\_\] as [Ext][superslice-crate-ext]&gt;::apply\_permutation</code>

     組み合わせ（`[isize]`）を『適用』する。

- <code>&lt;\[\_\] as [Ext][superslice-crate-ext]&gt;::apply\_inverse\_permutation</code>

     inverse permutation（`[isize]`）を『適用』する。

- <code>&lt;\[isize\] as [Ext2][superslice-crate-ext2]&gt;::invert\_permutation</code>

    inverse permutationを返す。

ちなみに前身の[`ordslice`][superslice-crate-ordslice-crate]のDL数は[![badge][superslice-crate-ordslice-crate-badge-d]][superslice-crate-ordslice-crate]。

###### Examples

- [`examples/arc084-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/arc084-c.rs)
- [`examples/abc142-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc142-c.rs)

[superslice-crate-latest]:            https://crates.io/crates/superslice
[superslice-crate-docs]:              https://docs.rs/superslice
[superslice-crate-stars]:             https://github.com/alkis/superslice-rs/stargazers
[superslice-crate-open-issues]:       https://github.com/alkis/superslice-rs/issues
[superslice-crate-badge-v]:           https://img.shields.io/crates/v/superslice?label=latest
[superslice-crate-badge-docs]:        https://docs.rs/superslice/badge.svg
[superslice-crate-badge-l]:           https://img.shields.io/crates/l/superslice
[superslice-crate-badge-d]:           https://img.shields.io/crates/d/superslice
[superslice-crate-badge-stars]:       https://img.shields.io/github/stars/alkis/superslice-rs?style=social
[superslice-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/alkis/superslice-rs?style=social

[superslice-crate-ext]:                    https://docs.rs/superslice/1/superslice/trait.Ext.html
[superslice-crate-ext2]:                   https://docs.rs/superslice/1/superslice/trait.Ext2.html
[superslice-crate-b-tree-set-range]:       https://doc.rust-lang.org/stable/std/collections/struct.BTreeSet.html#method.range
[superslice-crate-ordslice-crate]:         https://crates.io/crates/ordslice
[superslice-crate-ordslice-crate-badge-d]: https://img.shields.io/crates/d/ordslice?label=

##### itertools

[![badge][itertools-crate-badge-v]][itertools-crate-latest]
[![badge][itertools-crate-badge-docs]][itertools-crate-docs]
[![badge][itertools-crate-badge-l]][itertools-crate-latest]
[![badge][itertools-crate-badge-d]][itertools-crate-latest]
[![badge][itertools-crate-badge-stars]][itertools-crate-stars]
[![badge][itertools-crate-badge-open-issues]][itertools-crate-open-issues]

イテレータの強化

###### Version

v0.8.2

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@bluss][itertools-crate-bluss]氏が管理している
- [rust-lang/rust][itertools-crate-rust-lang-rust]で使われている
- [CodinGameで使用可能][itertools-crate-codingame-faq]

###### Details

[`Iterator`][itertools-crate-iterator]を拡張する[`Itertools`][itertools-crate-itertools]とその他の便利な関数やマクロを提供する。

Pythonの[more-itertools][itertools-crate-python-more-itertools]のようなもの。
itertoolsの名に因んでいるとはいえ単純に対応するものではなく、互いに存在しないものや対応していても名前が違う場合がある。

Pythonの標準ライブラリの方のitertoolsにもある[`permutations`][itertools-crate-itertools-permutations], [`combinations`][itertools-crate-itertools-combinations], [`zip_longest`][itertools-crate-itertools-zip-longest]の他[`more_itertools.ichunked`][itertools-crate-more-itertools-ichunked]のような[`chunks`][itertools-crate-itertools-chunks],
[`more_itertools.intersperse`][itertools-crate-more-itertools-intersperse]のような[`intersperse`][itertools-crate-itertools-intersperse],
[`more_itertools.padded`][itertools-crate-more-itertools-padded]のような[`pad_using`][itertools-crate-itertools-pad-using],
[`more_itertools.interleave`][itertools-crate-more-itertools-interleave]と[`more_itertools.interleave_longest`][itertools-crate-more-itertools-interleave-longest]のような[`interleave_shortest`][itertools-crate-itertools-interleave-shortest]と[`interleave`][itertools-crate-itertools-interleave],
Rustならではの[`coalesce`][itertools-crate-itertools-coalesce], [`set_from`][itertools-crate-itertools-set-from],
単純な略式メソッドの[`collect_vec`][itertools-crate-itertools-collect-vec]等々多彩なメソッドが使えるようになる。

- [itertoolsの紹介 - κeenのHappy Hacκing Blog](https://keens.github.io/blog/2019/12/06/itertoolsnoshoukai/)
- [Pythonで競プロをやる時にそこそこ使う書き方（itertools編） - Qiita](https://qiita.com/uni745e/items/9823ce5cd9c279a12d8a)

###### Examples

- [`examples/abc054-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc054-c.rs)
- [`examples/abc073-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc073-d.rs)
- [`examples/abc142-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc142-c.rs)
- [`examples/abc150-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc150-d.rs)
- [`examples/abc151-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc151-d.rs)
- [`examples/apg4b-ex25.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/apg4b-ex25.rs)
- [`examples/practice-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-naive.rs)
- [`examples/practice-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-proconio.rs)
- [`examples/practice-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-text-io.rs)
- [`examples/practice-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-whiteread.rs)

[itertools-crate-latest]:            https://crates.io/crates/itertools
[itertools-crate-docs]:              https://docs.rs/itertools
[itertools-crate-stars]:             https://github.com/rust-itertools/itertools/stargazers
[itertools-crate-open-issues]:       https://github.com/rust-itertools/itertools/issues
[itertools-crate-badge-v]:           https://img.shields.io/crates/v/itertools?label=latest
[itertools-crate-badge-docs]:        https://docs.rs/itertools/badge.svg
[itertools-crate-badge-l]:           https://img.shields.io/crates/l/itertools
[itertools-crate-badge-d]:           https://img.shields.io/crates/d/itertools
[itertools-crate-badge-stars]:       https://img.shields.io/github/stars/rust-itertools/itertools?style=social
[itertools-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-itertools/itertools?style=social

[itertools-crate-bluss]:                             https://github.com/bluss
[itertools-crate-rust-lang-rust]:                    https://github.com/rust-lang/rust
[itertools-crate-codingame-faq]:                     https://www.codingame.com/faq
[itertools-crate-iterator]:                          https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html
[itertools-crate-itertools]:                         https://docs.rs/itertools/0.8/itertools/trait.Itertools.html
[itertools-crate-python-more-itertools]:             https://pypi.org/project/more-itertools
[itertools-crate-itertools-permutations]:            https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.permutations
[itertools-crate-itertools-combinations]:            https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.combinations
[itertools-crate-itertools-zip-longest]:             https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.zip_longest
[itertools-crate-more-itertools-ichunked]:           https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.ichunked
[itertools-crate-itertools-chunks]:                  https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.chunks
[itertools-crate-more-itertools-intersperse]:        https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.intersperse
[itertools-crate-itertools-intersperse]:             https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.intersperse
[itertools-crate-more-itertools-padded]:             https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.padded
[itertools-crate-itertools-pad-using]:               https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.pad_using
[itertools-crate-more-itertools-interleave]:         https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.interleave
[itertools-crate-more-itertools-interleave-longest]: https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.interleave_longest
[itertools-crate-itertools-interleave-shortest]:     https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.interleave_shortest
[itertools-crate-itertools-interleave]:              https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.interleave
[itertools-crate-itertools-set-from]:                https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.set_from
[itertools-crate-itertools-coalesce]:                https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.coalesce
[itertools-crate-itertools-collect-vec]:             https://docs.rs/itertools/0.8/itertools/trait.Itertools.html#method.collect_vec

##### itertools-num

[![badge][itertools-num-crate-badge-v]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-docs]][itertools-num-crate-docs]
[![badge][itertools-num-crate-badge-l]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-d]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-stars]][itertools-num-crate-stars]
[![badge][itertools-num-crate-badge-open-issues]][itertools-num-crate-open-issues]

###### Version

v0.1.3

###### How popular

- [@bluss][itertools-num-crate-bluss]氏が管理している

###### Details

[`ItertoolsNum::cumsum`][itertools-num-crate-itertools-num-cumsum], [`linspace`][itertools-num-crate-linspace]の2つを提供する。
これだけ。
[itertools](#itertools)クレートと同じ作者だが分離されている理由はよくわからない。

それぞれPythonの[`itertools.accumulate`][itertools-num-crate-python-itertools-accumulate] or [`numpy.cumsum`][itertools-num-crate-python-numpy-cumsum], [`numpy.linspace`][itertools-num-crate-python-numpy-linspace]のようなもの。

###### Examples

```diff
+use itertools_num::ItertoolsNum as _;
+
 static XS: &[u32] = &[1, 2, 3, 4, 5];
-let cumsum = XS
-    .iter()
-    .scan(0, |sum, x| {
-        *sum += x;
-        Some(*sum)
-    })
-    .collect::<Vec<_>>();
+let cumsum = XS.iter().cumsum().collect::<Vec<u32>>();
 assert_eq!(cumsum, &[1, 3, 6, 10, 15]);

 const START: f64 = 2.0;
 const STOP: f64 = 3.0;
 const NUM: usize = 5;
-let linspace = (0..NUM)
-    .map(|i| START + (STOP - START) * (i as f64) / ((NUM - 1) as f64))
-    .collect::<Vec<_>>();
+let linspace = itertools_num::linspace(START, STOP, NUM).collect::<Vec<_>>();
 assert_eq!(linspace, &[2.0, 2.25, 2.5, 2.75, 3.0]);
```

[itertools-num-crate-latest]:            https://crates.io/crates/itertools-num
[itertools-num-crate-docs]:              https://docs.rs/itertools-num
[itertools-num-crate-stars]:             https://github.com/bluss/itertools-num/stargazers
[itertools-num-crate-open-issues]:       https://github.com/bluss/itertools-num/issues
[itertools-num-crate-badge-v]:           https://img.shields.io/crates/v/itertools-num?label=latest
[itertools-num-crate-badge-docs]:        https://docs.rs/itertools-num/badge.svg
[itertools-num-crate-badge-l]:           https://img.shields.io/crates/l/itertools-num
[itertools-num-crate-badge-d]:           https://img.shields.io/crates/d/itertools-num
[itertools-num-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/itertools-num?style=social
[itertools-num-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/itertools-num?style=social

[itertools-num-crate-bluss]:                       https://github.com/bluss
[itertools-num-crate-itertools-num-cumsum]:        https://docs.rs/itertools-num/0.1/itertools_num/trait.ItertoolsNum.html#method.cumsum
[itertools-num-crate-linspace]:                    https://docs.rs/itertools-num/0.1/itertools_num/fn.linspace.html
[itertools-num-crate-python-itertools-accumulate]: https://docs.python.org/3.8/library/itertools.html#itertools.accumulate
[itertools-num-crate-python-numpy-cumsum]:         https://numpy.org/doc/1.17/reference/generated/numpy.cumsum.html
[itertools-num-crate-python-numpy-linspace]:       https://numpy.org/doc/1.17/reference/generated/numpy.linspace.html

##### take\_mut

[![badge][take-mut-crate-badge-v]][take-mut-crate-latest]
[![badge][take-mut-crate-badge-docs]][take-mut-crate-docs]
[![badge][take-mut-crate-badge-l]][take-mut-crate-latest]
[![badge][take-mut-crate-badge-d]][take-mut-crate-latest]
[![badge][take-mut-crate-badge-stars]][take-mut-crate-stars]
[![badge][take-mut-crate-badge-open-issues]][take-mut-crate-open-issues]

`&mut T`から`T`を『借りる』

###### Version

v0.2.2

###### How popular

-

###### Details

[`take`][take-mut-crate-take]と[`take_or_recover`][take-mut-crate-take-or-recover]を提供する。

`take`は`&mut T`から`T`を『借りて』`T -> T`の関数に適応する。
返せないとき、すなわちpanicした場合プログラムをabortさせる。

参考: [Rustのパニック機構][take-mut-crate-qnighys-hatenablog]

[take-mut-crate-latest]:            https://crates.io/crates/take_mut
[take-mut-crate-docs]:              https://docs.rs/take_mut
[take-mut-crate-stars]:             https://github.com/Sgeo/take_mut/stargazers
[take-mut-crate-open-issues]:       https://github.com/Sgeo/take_mut/issues
[take-mut-crate-badge-v]:           https://img.shields.io/crates/v/take_mut?label=latest
[take-mut-crate-badge-docs]:        https://docs.rs/take_mut/badge.svg
[take-mut-crate-badge-l]:           https://img.shields.io/crates/l/take_mut
[take-mut-crate-badge-d]:           https://img.shields.io/crates/d/take_mut
[take-mut-crate-badge-stars]:       https://img.shields.io/github/stars/Sgeo/take_mut?style=social
[take-mut-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/Sgeo/take_mut?style=social

[take-mut-crate-take]:               https://docs.rs/take_mut/0.2/take_mut/fn.take.html
[take-mut-crate-take-or-recover]:    https://docs.rs/take_mut/0.2/take_mut/fn.take_or_recover.html
[take-mut-crate-qnighys-hatenablog]: https://qnighy.hatenablog.com/entry/2018/02/18/223000

##### defmac

[![badge][defmac-crate-badge-v]][defmac-crate-latest]
[![badge][defmac-crate-badge-docs]][defmac-crate-docs]
[![badge][defmac-crate-badge-l]][defmac-crate-latest]
[![badge][defmac-crate-badge-d]][defmac-crate-latest]
[![badge][defmac-crate-badge-stars]][defmac-crate-stars]
[![badge][defmac-crate-badge-open-issues]][defmac-crate-open-issues]

1行で書ける`macro_rules`

###### Version

v0.2.1

###### How popular

- [@bluss][defmac-crate-bluss]氏が管理している

###### Details

マクロを生み出すマクロ[`defmac!`][defmac-crate-defmac]を提供する。

~~このマクロにより[rustfmt][defmac-crate-rustfmt]下で（いくつかの場合を除き）最低5行を要する`macro_rules`を1行で記述し、視認性を高めることが可能になる。~~
rustfmtは _MacroTranscriber_ が`{..}`以外の場合`macro_rules`のフォーマットを行なわない。

```console
$ echo 'macro_rules! hello{() => (println!("Hello!"))}' | rustfmt
macro_rules! hello {
    () => {
        println!("Hello!")
    };
}
$
$ echo 'macro_rules! hello(() => (println!("Hello!")));' | rustfmt
macro_rules! hello(() => (println!("Hello!")));
```

[Macros By Example - The Rust Reference](https://doc.rust-lang.org/stable/reference/macros-by-example.html)

また[パターン][defmac-crate-rust-book-ch-18]で引数を与えることもできる。
(`match (..) { (..) => .. }`と展開するマクロになる)

Rustでは`&mut _`を[巻き込む][defmac-crate-rust-book-ch-13]クロージャはその対象を専有する必要があるが、`macro_rules!`の場合名前さえ見えていれば良いので競技プログラミングに限らずともクロージャの代用としてよく使われる。（[例][defmac-crate-termcolor-impl]）

###### Examples

```diff
+use defmac::defmac;
+
-macro_rules! incr(($n:expr) => (st += $n));
+defmac!(incr n => st += n);

 incr!(1);
 assert_eq!(st, 1);
```

[defmac-crate-latest]:            https://crates.io/crates/defmac
[defmac-crate-docs]:              https://docs.rs/defmac
[defmac-crate-stars]:             https://github.com/bluss/defmac/stargazers
[defmac-crate-open-issues]:       https://github.com/bluss/defmac/issues
[defmac-crate-badge-v]:           https://img.shields.io/crates/v/defmac?label=latest
[defmac-crate-badge-docs]:        https://docs.rs/defmac/badge.svg
[defmac-crate-badge-l]:           https://img.shields.io/crates/l/defmac
[defmac-crate-badge-d]:           https://img.shields.io/crates/d/defmac
[defmac-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/defmac?style=social
[defmac-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/defmac?style=social

[defmac-crate-bluss]:           https://github.com/bluss
[defmac-crate-defmac]:          https://docs.rs/defmac/0.2/defmac/macro.defmac.html
[defmac-crate-rustfmt]:         https://github.com/rust-lang/rustfmt
[defmac-crate-rust-book-ch-18]: https://doc.rust-lang.org/book/ch18-00-patterns.html
[defmac-crate-rust-book-ch-13]: https://doc.rust-lang.org/book/ch13-01-closures.html#capturing-the-environment-with-closures
[defmac-crate-termcolor-impl]:  https://docs.rs/termcolor/1.1.0/src/termcolor/lib.rs.html#1340-1448

##### matches

[![badge][matches-crate-badge-v]][matches-crate-latest]
[![badge][matches-crate-badge-docs]][matches-crate-docs]
[![badge][matches-crate-badge-l]][matches-crate-latest]
[![badge][matches-crate-badge-d]][matches-crate-latest]
[![badge][matches-crate-badge-stars]][matches-crate-stars]
[![badge][matches-crate-badge-open-issues]][matches-crate-open-issues]

パターンを`bool`式に

###### Version

v0.1.8

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [Rust 1.42から`std::matches!`が使えるようになる予定][matches-crate-rust-pull-67659]

###### Details

[`matches!`][matches-crate-matches], [`assert_matches!`][matches-crate-assert-matches], [`debug_assert_matches!`][matches-crate-debug-assert-matches]を提供する。

`matches!`によって

```rust
let p = match x {
    $pat => true,
    _ => false,
};
```

のようなものを

```rust
let p = matches!(x, $pat);
```

のようにできる。

`(debug_)assert_matches!`は`(debug_)assert!(matches!(..))`のショートカットのようなもの。
失敗時に対象の式の値を表示してくれる点が異なる。

[実装は非常に簡素][matches-crate-github-master-main-rs]。
テストを抜けば29（= 9 + 9 + 11）行しかない。
多分本提案リストのなかで最小。

また[`core::matches!` (i.e. `std::matches!`)][matches-crate-core-matches]というのが[Rust 1.42から使える予定][matches-crate-rust-pull-67659]。現在のnightlyのRustで使うことができる。
こちらは`if`節ガートがサポートされている。

###### Examples

```diff
-let p = 'a' <= c && 'z' <= c || '0' <= c && c <= '9' || c == '-' || c == '_';
+let p = matches::matches!(c, 'a'..='z' | '0'..='9' | '-' | '_');
```

[matches-crate-latest]:            https://crates.io/crates/matches
[matches-crate-docs]:              https://docs.rs/matches
[matches-crate-stars]:             https://github.com/SimonSapin/rust-std-candidates/stargazers
[matches-crate-open-issues]:       https://github.com/SimonSapin/rust-std-candidates/issues
[matches-crate-badge-v]:           https://img.shields.io/crates/v/matches?label=latest
[matches-crate-badge-docs]:        https://docs.rs/matches/badge.svg
[matches-crate-badge-l]:           https://img.shields.io/crates/l/matches
[matches-crate-badge-d]:           https://img.shields.io/crates/d/matches
[matches-crate-badge-stars]:       https://img.shields.io/github/stars/SimonSapin/rust-std-candidates?style=social
[matches-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/SimonSapin/rust-std-candidates?style=social

[matches-crate-rust-pull-67659]:       https://github.com/rust-lang/rust/pull/67659
[matches-crate-matches]:               https://docs.rs/matches/0.1/matches/macro.matches.html
[matches-crate-assert-matches]:        https://docs.rs/matches/0.1/matches/macro.assert_matches.html
[matches-crate-debug-assert-matches]:  https://docs.rs/matches/0.1/matches/macro.debug_assert_matches.html
[matches-crate-github-master-main-rs]: https://github.com/SimonSapin/rust-std-candidates/blob/master/matches/lib.rs
[matches-crate-core-matches]:          https://doc.rust-lang.org/nightly/core/macro.matches.html

##### if\_chain

[![badge][if-chain-crate-badge-v]][if-chain-crate-latest]
[![badge][if-chain-crate-badge-docs]][if-chain-crate-docs]
[![badge][if-chain-crate-badge-l]][if-chain-crate-latest]
[![badge][if-chain-crate-badge-d]][if-chain-crate-latest]
[![badge][if-chain-crate-badge-stars]][if-chain-crate-stars]
[![badge][if-chain-crate-badge-open-issues]][if-chain-crate-open-issues]

`if`と`if let`を『まとめる』マクロ`if_chain!`

###### Version

v1.0.0

###### How popular

-

###### Details

[`if_chain!`][if-chain-crate-if-chain]を提供する。

100行に満たないシンプルな`macro_rules`だが以外と使いどころが多く、長い間使われ続けている。
`else`節が必要無くともインデントを2段までに抑える効果がある。

###### Examples

Before:

```rust
let x: Option<i32> = todo!();

if let Some(x) = x {
    if p(x) {
        f(x);
    } else {
        g();
    }
} else {
    g();
}
```

After:

```rust
use if_chain::if_chain;

let x: Option<i32> = todo!();

if_chain! {
    if let Some(x) = x;
    if p(x);
    then {
        f(x);
    } else {
        g();
    }
}
```

[if-chain-crate-latest]:            https://crates.io/crates/if_chain
[if-chain-crate-docs]:              https://docs.rs/if_chain
[if-chain-crate-stars]:             https://github.com/lambda-fairy/if_chain/stargazers
[if-chain-crate-open-issues]:       https://github.com/lambda-fairy/if_chain/issues
[if-chain-crate-badge-v]:           https://img.shields.io/crates/v/if_chain?label=latest
[if-chain-crate-badge-docs]:        https://docs.rs/if_chain/badge.svg
[if-chain-crate-badge-l]:           https://img.shields.io/crates/l/if_chain
[if-chain-crate-badge-d]:           https://img.shields.io/crates/d/if_chain
[if-chain-crate-badge-stars]:       https://img.shields.io/github/stars/lambda-fairy/if_chain?style=social
[if-chain-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/lambda-fairy/if_chain?style=social

[if-chain-crate-if-chain]: https://docs.rs/if_chain/1/if_chain/macro.if_chain.html

##### maplit

[![badge][maplit-crate-badge-v]][maplit-crate-latest]
[![badge][maplit-crate-badge-docs]][maplit-crate-docs]
[![badge][maplit-crate-badge-l]][maplit-crate-latest]
[![badge][maplit-crate-badge-d]][maplit-crate-latest]
[![badge][maplit-crate-badge-stars]][maplit-crate-stars]
[![badge][maplit-crate-badge-open-issues]][maplit-crate-open-issues]

`BTreeMap`, `BTreeSet`, `HashMap`, `HashSet`用のマクロ

###### Version

v1.0.2

###### How popular

- [@bluss][maplit-crate-bluss]氏が管理している

###### Details

`Vec<_>`には`vec![a, b, c]`のように構成できるが`std`は現在上記の4つに対してそのようなコンストラクタを提供していない。
このクレートは`vec!`に似た`btreemap!`, `btreeset!`, `hashmap!`, `hashset!`を提供する。

また各key, valueを指定の関数に通す[`convert_args!`][maplit-crate-convert-args]も提供する。

かなりポピュラーなクレートであり、コレクションっぽいデータ構造を提供するクレートは大抵これに似た形式のmacroを用意している。
また[RFCsにこんな提案がある][maplit-crate-rfcs]。
pre 1.0時代からあって現在もcloseされていない。もしかしたら標準ライブラリに似たようなのが入るかもしれない。

###### Examples

```diff
-use std::collections::HashMap;
+use maplit::hashmap;

-let mut map = HashMap::new();
-map.insert("foo", 10);
-map.insert("bar", 20);
-map.insert("baz", 30);
+let map = hashmap!(
+    "foo" => 10,
+    "bar" => 20,
+    "baz" => 30,
+);
```

- [`examples/practice-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-naive.rs)
- [`examples/practice-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-proconio.rs)
- [`examples/practice-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-text-io.rs)
- [`examples/practice-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-whiteread.rs)

[maplit-crate-latest]:            https://crates.io/crates/maplit
[maplit-crate-docs]:              https://docs.rs/maplit
[maplit-crate-stars]:             https://github.com/bluss/maplit/stargazers
[maplit-crate-open-issues]:       https://github.com/bluss/maplit/issues
[maplit-crate-badge-v]:           https://img.shields.io/crates/v/maplit?label=latest
[maplit-crate-badge-docs]:        https://docs.rs/maplit/badge.svg
[maplit-crate-badge-l]:           https://img.shields.io/crates/l/maplit
[maplit-crate-badge-d]:           https://img.shields.io/crates/d/maplit
[maplit-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/maplit?style=social
[maplit-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/maplit?style=social

[maplit-crate-bluss]:        https://github.com/bluss
[maplit-crate-convert-args]: https://docs.rs/maplit/1/maplit/macro.convert_args.html
[maplit-crate-rfcs]:         https://github.com/rust-lang/rfcs/issues/542

##### derive\_more

[![badge][derive-more-crate-badge-v]][derive-more-crate-latest]
[![badge][derive-more-crate-badge-docs]][derive-more-crate-docs]
[![badge][derive-more-crate-badge-l]][derive-more-crate-latest]
[![badge][derive-more-crate-badge-d]][derive-more-crate-latest]
[![badge][derive-more-crate-badge-stars]][derive-more-crate-stars]
[![badge][derive-more-crate-badge-open-issues]][derive-more-crate-open-issues]

`std`のトレイトに対応するderive macro

###### Version

v0.99.2

###### How popular

-

###### Details

structやenumに`From`, `Index`, `Deref`, `Add`, `IntoIterator`等`std`のトレイトの内derive macroが用意されていないものに対するderive macroを提供する。

バージョンが0.15から0.99に飛んでいるがこれはAPIにbreaking changeを入れる予定はもう無いがdependencyに0未満のものが含まれているからだと思われる。
(TODO: この慣習どこ由来?)

`Display`以外実装のカスタマイズはできないので条件付きのnewtypeには使えなさそうに見えるが、`Into`や`Deref`, `Index`等カスタマイズの必要性の無いものは普通に使える。

###### Examples

```diff
-use std::fmt::{self, Display};
-use std::iter::Sum;
-use std::ops::{Add, AddAssign, Sub, SubAssign};
+use derive_more::{Add, AddAssign, Display, Sub, SubAssign, Sum};

-#[derive(Clone, Copy)]
+#[derive(Display, Clone, Copy, Add, AddAssign, Sub, SubAssign, Sum)]
+#[display(fmt = "{} {}", _0, _1)]
 struct Vector2(f64, f64);
-
-#[rustfmt::skip] impl Display for Vector2 { fn fmt(&self, fmt: &mut fmt::Formatter) -> fmt::Result { write!(fmt, "{} {}", self.0, self.1) } }
-#[rustfmt::skip] impl Add for Vector2 { type Output = Self; fn add(self, rhs: Self) -> Self { Self(self.0 + rhs.0, self.1 + rhs.1) } }
-#[rustfmt::skip] impl Sub for Vector2 { type Output = Self; fn sub(self, rhs: Self) -> Self { Self(self.0 - rhs.0, self.1 - rhs.1) } }
-#[rustfmt::skip] impl AddAssign for Vector2 { fn add_assign(&mut self, rhs: Self) { *self = *self + rhs; } }
-#[rustfmt::skip] impl SubAssign for Vector2 { fn sub_assign(&mut self, rhs: Self) { *self = *self - rhs; } }
-#[rustfmt::skip] impl Sum for Vector2 { fn sum<I: Iterator<Item = Self>>(iter: I) -> Self { iter.fold(Self(0.0, 0.0), Add::add) } }
```

```diff
-use std::fmt::{self, Display};
-use std::ops::Deref;
+use derive_more::{Deref, Display};

-#[derive(Clone, Copy)]
+#[derive(Display, Deref, Clone, Copy)]
 struct Z {
     repr: u64,
 }

 impl Z {
     fn new(val: u64) -> Self {
         let repr = val % 1_000_000_007;
         Self { repr }
     }
 }

-#[rustfmt::skip] impl Display for Z { fn fmt(&self, fmt: &mut fmt::Formatter) -> fmt::Result { Display::fmt(&**self, fmt) } }
-#[rustfmt::skip] impl Deref for Z { type Target = u64; fn deref(&self) -> &u64 { &self.repr } }
-
 let x = Z::new(1_000_000_008);
 let _: u64 = *x;
 println!("{}", x);
```

- [`examples/abc129-f.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc129-f.rs)

[derive-more-crate-latest]:            https://crates.io/crates/derive_more
[derive-more-crate-docs]:              https://docs.rs/derive_more
[derive-more-crate-stars]:             https://github.com/JelteF/derive_more/stargazers
[derive-more-crate-open-issues]:       https://github.com/JelteF/derive_more/issues
[derive-more-crate-badge-v]:           https://img.shields.io/crates/v/derive_more?label=latest
[derive-more-crate-badge-docs]:        https://docs.rs/derive_more/badge.svg
[derive-more-crate-badge-l]:           https://img.shields.io/crates/l/derive_more
[derive-more-crate-badge-d]:           https://img.shields.io/crates/d/derive_more
[derive-more-crate-badge-stars]:       https://img.shields.io/github/stars/JelteF/derive_more?style=social
[derive-more-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/JelteF/derive_more?style=social

##### derive-new

[![badge][derive-new-crate-badge-v]][derive-new-crate-latest]
[![badge][derive-new-crate-badge-docs]][derive-new-crate-docs]
[![badge][derive-new-crate-badge-l]][derive-new-crate-latest]
[![badge][derive-new-crate-badge-d]][derive-new-crate-latest]
[![badge][derive-new-crate-badge-stars]][derive-new-crate-stars]
[![badge][derive-new-crate-badge-open-issues]][derive-new-crate-open-issues]

メソッド`new`を生やすderive macro

###### Version

v0.5.8

###### How popular

-

###### Details

`#[derive(derive_new::new)]`でメソッド`new`が生える。`#[derive(Default)]`や`#[derive(derive_more::Constructor)]`とは違いある程度のカスタマイズが可能。

###### Examples

```diff
+use derive_new::new;
+
+#[derive(new)]
 struct Item {
     param1: i32,
     param2: Vec<i32>,
 }

-let item = Item {
-    param1: 42,
-    param2: vec![1, 2, 3],
-};
+let item = Item::new(42, vec![1, 2, 3]);
```

[derive-new-crate-latest]:            https://crates.io/crates/derive-new
[derive-new-crate-docs]:              https://docs.rs/derive-new
[derive-new-crate-stars]:             https://github.com/nrc/derive-new/stargazers
[derive-new-crate-open-issues]:       https://github.com/nrc/derive-new/issues
[derive-new-crate-badge-v]:           https://img.shields.io/crates/v/derive-new?label=latest
[derive-new-crate-badge-docs]:        https://docs.rs/derive-new/badge.svg
[derive-new-crate-badge-l]:           https://img.shields.io/crates/l/derive-new
[derive-new-crate-badge-d]:           https://img.shields.io/crates/d/derive-new
[derive-new-crate-badge-stars]:       https://img.shields.io/github/stars/nrc/derive-new?style=social
[derive-new-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/nrc/derive-new?style=social

##### either

[![badge][either-crate-badge-v]][either-crate-latest]
[![badge][either-crate-badge-docs]][either-crate-docs]
[![badge][either-crate-badge-l]][either-crate-latest]
[![badge][either-crate-badge-d]][either-crate-latest]
[![badge][either-crate-badge-stars]][either-crate-stars]
[![badge][either-crate-badge-open-issues]][either-crate-open-issues]

即席enum `Either<L, R>`

###### Version

v1.5.3

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能

###### Details

即席`struct`としてのタプル `(A, B)`のように即席`enum`の`Either<A, B>`として扱える。
定義が極めてシンプルで小さいため様々なところで使われ、re-exportされている。
というより[`itertools`](#itertools)がre-exportしているのでこのクレートの名前を隠す必要が無い。

ちなみに[即席直和型を専用構文付きで入れようという議論がpre 1.0時代からある][either-crate-rfc]。

###### Examples

```diff
-enum Either<L, R> {
-    Left(L),
-    Right(L),
-}
+use either::Either;
```

[either-crate-latest]:            https://crates.io/crates/either
[either-crate-docs]:              https://docs.rs/either
[either-crate-stars]:             https://github.com/bluss/either/stargazers
[either-crate-open-issues]:       https://github.com/bluss/either/issues
[either-crate-badge-v]:           https://img.shields.io/crates/v/either?label=latest
[either-crate-badge-docs]:        https://docs.rs/either/badge.svg
[either-crate-badge-l]:           https://img.shields.io/crates/l/either
[either-crate-badge-d]:           https://img.shields.io/crates/d/either
[either-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/either?style=social
[either-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/either?style=social

[either-crate-rfc]: https://github.com/rust-lang/rfcs/issues/2414

##### im-rc

[![badge][im-rc-crate-badge-v]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-docs]][im-rc-crate-docs]
[![badge][im-rc-crate-badge-l]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-d]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-stars]][im-rc-crate-stars]
[![badge][im-rc-crate-badge-open-issues]][im-rc-crate-open-issues]

永続データ構造

###### Version

v14.1.0

###### How popular

- [rust-lang/cargo][im-rc-crate-rust-lang-cargo]で使われている

###### Details

<code>im_rc::{[HashMap][im-rc-crate-im-rc-hash-map], [HashSet][im-rc-crate-im-rc-hash-set], [OrdMap][im-rc-crate-im-rc-ord-map], [OrdSet][im-rc-crate-im-rc-ord-set], [Vector][im-rc-crate-im-rc-vector]}</code>を提供する。
それぞれ<code>std::{collections::{[HashMap][im-rc-crate-std-collections-hash-map], [HashSet][im-rc-crate-std-collections-hash-set], [BTreeMap][im-rc-crate-std-collections-b-tree-map], [BTreeSet][im-rc-crate-std-collections-b-tree-set]}, vec::[Vec][im-rc-crate-std-vec-vec]}</code>の永続データ構造版。

[`im`][im-rc-crate-im-crate]と`im-rc`に分けられているがその違いはデータ構造に使われる参照カウンタが前者は[`Arc`][im-rc-crate-std-sync-arc]、後者は[`Rc`][im-rc-crate-std-rc-rc]であることである。
これは`im-rc`のデータ型は[`Sync`][im-rc-crate-std-marker-sync]でも[`Send`][im-rc-crate-std-marker-send]でもなく複数のスレッドから参照するのはもちろん、他スレッドにmoveすることもできないことを意味している。
AtCoderにおいてはこれは問題にならないと考えられるため、`im`の方は提案から外してある。
`Rc`にすることで得られる恩恵は"20-25% increase in general performance"だそう。

###### Examples

```diff
-let mut map = maplit::hashmap!();
-map.insert("foo", 42);
+let map = im::hashmap!();
+let map = map.update("foo", 42);
```

[im-rc-crate-latest]:            https://crates.io/crates/im-rc
[im-rc-crate-docs]:              https://docs.rs/im-rc
[im-rc-crate-stars]:             https://github.com/bodil/im-rs/stargazers
[im-rc-crate-open-issues]:       https://github.com/bodil/im-rs/issues
[im-rc-crate-badge-v]:           https://img.shields.io/crates/v/im-rc?label=latest
[im-rc-crate-badge-docs]:        https://docs.rs/im-rc/badge.svg
[im-rc-crate-badge-l]:           https://img.shields.io/crates/l/im-rc
[im-rc-crate-badge-d]:           https://img.shields.io/crates/d/im-rc
[im-rc-crate-badge-stars]:       https://img.shields.io/github/stars/bodil/im-rs?style=social
[im-rc-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bodil/im-rs?style=social

[im-rc-crate-rust-lang-cargo]:            https://github.com/rust-lang/cargo
[im-rc-crate-im-rc-hash-map]:             https://docs.rs/im-rc/13/im_rc/struct.HashMap.html
[im-rc-crate-im-rc-hash-set]:             https://docs.rs/im-rc/13/im_rc/struct.HashSet.html
[im-rc-crate-im-rc-ord-map]:              https://docs.rs/im-rc/13/im_rc/struct.OrdMap.html
[im-rc-crate-im-rc-ord-set]:              https://docs.rs/im-rc/13/im_rc/struct.OrdSet.html
[im-rc-crate-im-rc-vector]:               https://docs.rs/im-rc/13/im_rc/enum.Vector.html
[im-rc-crate-std-collections-hash-map]:   https://doc.rust-lang.org/stable/std/collections/struct.HashMap.html
[im-rc-crate-std-collections-hash-set]:   https://doc.rust-lang.org/stable/std/collections/struct.HashSet.html
[im-rc-crate-std-collections-b-tree-map]: https://doc.rust-lang.org/stable/std/collections/struct.BTreeMap.html
[im-rc-crate-std-collections-b-tree-set]: https://doc.rust-lang.org/stable/std/collections/struct.BTreeSet.html
[im-rc-crate-std-vec-vec]:                https://doc.rust-lang.org/stable/std/vec/struct.Vec.html
[im-rc-crate-im-crate]:                   https://crates.io/crates/im
[im-rc-crate-std-sync-arc]:               https://doc.rust-lang.org/stable/std/sync/struct.Arc.html
[im-rc-crate-std-rc-rc]:                  https://doc.rust-lang.org/stable/std/rc/struct.Rc.html
[im-rc-crate-std-marker-sync]:            https://doc.rust-lang.org/stable/std/marker/trait.Sync.html
[im-rc-crate-std-marker-send]:            https://doc.rust-lang.org/stable/std/marker/trait.Send.html

##### fixedbitset

[![badge][fixedbitset-crate-badge-v]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-docs]][fixedbitset-crate-docs]
[![badge][fixedbitset-crate-badge-l]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-d]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-stars]][fixedbitset-crate-stars]
[![badge][fixedbitset-crate-badge-open-issues]][fixedbitset-crate-open-issues]

可変長bit set

###### Version

v0.2.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- [@bluss][fixedbitset-crate-bluss]氏が管理している

###### Details

[`FixedBitSet`][fixedbitset-crate-fixed-bit-set]を提供する。

C++の`std::bitset`というよりは[`boost::dynamic_bitset`][fixedbitset-crate-boost-dynamic-bitset]。

[だいぶ昔`std::collections::BitSet`というのが提案、実装されていたが却下されていたらしい][fixedbitset-crate-stackoverflow]。
その後(TODO: 後?)[`bit-set`][fixedbitset-crate-bit-set-crate]というクレートが登場し、`fixedbitset`はこれの後継。
(forkではない)
`bit-set`は今はdeprecatedだがPlayroundで使用できる。

さらに同様なクレートとして[`bit-vec`][fixedbitset-crate-bit-vec-crate], [`bitvec`][fixedbitset-crate-bitvec-crate]があり、`bit-vec`もPlaygroundで利用できる。

TODO: `bit-vec`, `bitvec`との違い

###### Examples

Before:

```rust
// 😧
let mut ps = vec![false; 10000];
```

After:

```rust
use fixedbitset::FixedBitSet;

// 😃
let mut ps = FixedBitSet::with_capacity(10000);
```

- [`examples/apg4b-ex25.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/apg4b-ex25.rs)
- [`examples/sumitrust2019-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/sumitrust2019-c.rs)

[fixedbitset-crate-latest]:            https://crates.io/crates/fixedbitset
[fixedbitset-crate-docs]:              https://docs.rs/fixedbitset
[fixedbitset-crate-stars]:             https://github.com/bluss/fixedbitset/stargazers
[fixedbitset-crate-open-issues]:       https://github.com/bluss/fixedbitset/issues
[fixedbitset-crate-badge-v]:           https://img.shields.io/crates/v/fixedbitset?label=latest
[fixedbitset-crate-badge-docs]:        https://docs.rs/fixedbitset/badge.svg
[fixedbitset-crate-badge-l]:           https://img.shields.io/crates/l/fixedbitset
[fixedbitset-crate-badge-d]:           https://img.shields.io/crates/d/fixedbitset
[fixedbitset-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/fixedbitset?style=social
[fixedbitset-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/fixedbitset?style=social

[fixedbitset-crate-bluss]:                https://github.com/bluss
[fixedbitset-crate-fixed-bit-set]:        https://docs.rs/fixedbitset/0.2/fixedbitset/struct.FixedBitSet.html
[fixedbitset-crate-boost-dynamic-bitset]: https://www.boost.org/doc/libs/1_71_0/libs/dynamic_bitset/dynamic_bitset.html
[fixedbitset-crate-stackoverflow]:        https://stackoverflow.com/questions/47853504/how-do-i-use-stdcollectionsbitset-in-stable-rust
[fixedbitset-crate-bit-set-crate]:        https://crates.io/crates/bit-set
[fixedbitset-crate-bit-vec-crate]:        https://crates.io/crates/bit-vec
[fixedbitset-crate-bitvec-crate]:         https://crates.io/crates/bitvec

##### bitset-fixed

[![badge][bitset-fixed-crate-badge-v]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-docs]][bitset-fixed-crate-docs]
[![badge][bitset-fixed-crate-badge-l]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-d]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-stars]][bitset-fixed-crate-stars]
[![badge][bitset-fixed-crate-badge-open-issues]][bitset-fixed-crate-open-issues]

可変長bit set

###### Version

v0.1.0

###### How popular

- **今回の2019年言語アップデートを聞いて作られたクレート。**

###### Details

TODO

[bitset-fixed-crate-latest]:            https://crates.io/crates/bitset-fixed
[bitset-fixed-crate-docs]:              https://docs.rs/bitset-fixed
[bitset-fixed-crate-stars]:             https://github.com/hatoo/bitset-fixed/stargazers
[bitset-fixed-crate-open-issues]:       https://github.com/hatoo/bitset-fixed/issues
[bitset-fixed-crate-badge-v]:           https://img.shields.io/crates/v/bitset-fixed?label=latest
[bitset-fixed-crate-badge-docs]:        https://docs.rs/bitset-fixed/badge.svg
[bitset-fixed-crate-badge-l]:           https://img.shields.io/crates/l/bitset-fixed
[bitset-fixed-crate-badge-d]:           https://img.shields.io/crates/d/bitset-fixed
[bitset-fixed-crate-badge-stars]:       https://img.shields.io/github/stars/hatoo/bitset-fixed?style=social
[bitset-fixed-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/hatoo/bitset-fixed?style=social

##### union-find

[![badge][union-find-crate-badge-v]][union-find-crate-latest]
[![badge][union-find-crate-badge-docs]][union-find-crate-docs]
[![badge][union-find-crate-badge-l]][union-find-crate-latest]
[![badge][union-find-crate-badge-d]][union-find-crate-latest]
[![badge][union-find-crate-badge-stars]][union-find-crate-stars]
[![badge][union-find-crate-badge-open-issues]][union-find-crate-open-issues]

union-find (a.k.a. disjoint-set)

###### Version

v0.3.2

###### How popular

-

###### Details

[union-find][union-find-crate-union-find]として[`QuickFindUf`][union-find-crate-quick-find-uf]と[`QuickUnionUf`][union-find-crate-quick-union-uf]、[各unionの表現][union-find-crate-union]として[`UnionByRank`][union-find-crate-union-by-rank]と[`UnionByRankSize`][union-find-crate-union-by-rank-size], [`UnionBySize`][union-find-crate-union-by-size], [`UnionBySizeRank`][union-find-crate-union-by-size-rank]を提供する。

[`petgraph`の`UnionFind`][union-find-crate-petgraph-unionfind-union-find]と違い実装を2×4通りから選べる上、各unionのサイズを取得できる（`UnionByRank`以外なら）。

[union-find-crate-latest]:            https://crates.io/crates/union-find
[union-find-crate-docs]:              https://docs.rs/union-find
[union-find-crate-stars]:             https://github.com/gifnksm/union-find-rs/stargazers
[union-find-crate-open-issues]:       https://github.com/gifnksm/union-find-rs/issues
[union-find-crate-badge-v]:           https://img.shields.io/crates/v/union-find?label=latest
[union-find-crate-badge-docs]:        https://docs.rs/union-find/badge.svg
[union-find-crate-badge-l]:           https://img.shields.io/crates/l/union-find
[union-find-crate-badge-d]:           https://img.shields.io/crates/d/union-find
[union-find-crate-badge-stars]:       https://img.shields.io/github/stars/gifnksm/union-find-rs?style=social
[union-find-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/gifnksm/union-find-rs?style=social

[union-find-crate-union-find]:                    https://docs.rs/union-find/0.3/union_find/trait.UnionFind.html
[union-find-crate-union]:                         https://docs.rs/union-find/0.3/union_find/trait.Union.html
[union-find-crate-quick-find-uf]:                 https://docs.rs/union-find/0.3/union_find/struct.QuickFindUf.html
[union-find-crate-quick-union-uf]:                https://docs.rs/union-find/0.3/union_find/struct.QuickUnionUf.html
[union-find-crate-union-by-rank]:                 https://docs.rs/union-find/0.3/union_find/struct.UnionByRank.html
[union-find-crate-union-by-rank-size]:            https://docs.rs/union-find/0.3/union_find/struct.UnionByRankSize.html
[union-find-crate-union-by-size]:                 https://docs.rs/union-find/0.3/union_find/struct.UnionBySize.html
[union-find-crate-union-by-size-rank]:            https://docs.rs/union-find/0.3/union_find/struct.UnionBySizeRank.html
[union-find-crate-petgraph-unionfind-union-find]: https://docs.rs/petgraph/0.4/petgraph/unionfind/struct.UnionFind.html

#### 標準入力を扱うもの

このカテゴリに該当するクレートは標準入出力を改善するものです。

proconio, text\_io, whitereadの3つのクレートを提案します。
これらのうち高々一つが導入されることを想定していますが、whitereadよりtext\_io, text\_ioよりproconioが導入されることを希望しています。

これらを使った例を載せておきます。
(`-naive`は比較の為のクレートを使わない例です)

- [ABC057: B - Checkpoints](https://atcoder.jp/contests/abc057/tasks/abc057_b)
    - [`examples/abc057-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-naive.rs)
    - [`examples/abc057-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-proconio.rs)
    - [`examples/abc057-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-text-io.rs)
    - [`examples/abc057-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-whiteread.rs)
- [ABC118: B - Foods Loved by Everyone](https://atcoder.jp/contests/abc118/tasks/abc118_b)
    - [`examples/abc118-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-naive.rs)
    - [`examples/abc118-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-proconio.rs)
    - [`examples/abc118-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-text-io.rs)
    - [`examples/abc118-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-whiteread.rs)
- [ABC121: B - Can you solve this?](https://atcoder.jp/contests/abc121/tasks/abc121_b)
    - [`examples/abc121-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-naive.rs)
    - [`examples/abc121-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-proconio.rs)
    - [`examples/abc121-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-text-io.rs)
    - [`examples/abc121-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-whiteread.rs)
- [practice contest: A - Welcome to AtCoder](https://atcoder.jp/contests/practice/tasks/practice_1) （ログインが必要）
    - [`examples/practice-a-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-naive.rs)
    - [`examples/practice-a-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-proconio.rs)
    - [`examples/practice-a-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-text-io.rs)
    - [`examples/practice-a-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-whiteread.rs)
- [practice contest: B - Interactive Sorting](https://atcoder.jp/contests/practice/tasks/practice_2) （ログインが必要）
    - [`examples/practice-b-naive.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-naive.rs)
    - [`examples/practice-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-proconio.rs)
    - [`examples/practice-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-text-io.rs)
    - [`examples/practice-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-whiteread.rs)

また他の候補としては[scan-rules][crates-that-handle-stdin-scan-rules-crate], [scanlex][crates-that-handle-stdin-scanlex-crate], [scanner-rust][crates-that-handle-stdin-scanner-rust-crate]がありました。

[crates-that-handle-stdin-scan-rules-crate]:           https://crates.io/crates/scan-rules
[crates-that-handle-stdin-scanlex-crate]:              https://crates.io/crates/scanlex
[crates-that-handle-stdin-scanner-rust-crate]:         https://crates.io/crates/scanner-rust

##### proconio

[![badge][proconio-crate-badge-v]][proconio-crate-latest]
[![badge][proconio-crate-badge-docs]][proconio-crate-docs]
[![badge][proconio-crate-badge-l]][proconio-crate-latest]
[![badge][proconio-crate-badge-d]][proconio-crate-latest]
[![badge][proconio-crate-badge-stars]][proconio-crate-stars]
[![badge][proconio-crate-badge-open-issues]][proconio-crate-open-issues]

改良`input!`と`println!`を自動バッファリングにするattribute macro

###### Version

v0.3.4

###### How popular

- **今回の2019年言語アップデートを聞いて作られたクレート。**

###### Details

[`input!`][proconio-crate-input]と[`#[fastout]`][proconio-crate-fastout]を提供。

tanakh氏の[競プロの入力をスッキリ記述するマクロ][proconio-crate-qiita-tanakh-read-macros]を参考に作られている。
なお氏の`input!`マクロは[現在Mit Licenseで公開されている][proconio-crate-tanakh-competitive-rs]。
`proconio::input!`はオリジナルの`input!`に以下の機能を追加したもの。

- 入力を[行ごとに][proconio-crate-line-source]読むのか[EOFまで一度に][proconio-crate-once-source]読むのかを選べる。

    [デフォルトでdebug modeでは前者、release modeでは後者になる][proconio-crate-auto]。

- 読む入力を`str`や`File`に替えることができる。

    LLDB等のデバッガが使いやすくなるが、人によっては[`oj`][proconio-crate-oj]のようなツールのみを使っていてこの機能の出番は無いかもしれない。

    ```rust
    use proconio::input;
    use proconio::source::once::OnceSource;

    input! {
        from OnceSource::from("42"),
        k: u32,
    }
    assert_eq!(k, 42);
    ```

- 変数に`mut`を付けられる。

    ```rust
    use proconio::input;
    use proconio::source::once::OnceSource;

    input! {
        from OnceSource::from("42"),
        mut k: u32,
    }
    assert_eq!(k, 42);
    k -= 1;
    assert_eq!(k, 41);
    ```

- [`Readable`][proconio-crate-readable]というトレイトでマーカーと読む対象が対応付けられている。

     [`FromStr`][proconio-crate-from-str]である型は自身が対象の`Readable`である。
     そうではない`Readable`として文字列を`Vec<u8>`として受けとる`Bytes`, `Vec<char>`として受けとる`Chars`, 整数値を1-based indexと解釈して値を`-1`する`Usize1`, `Isize1`が用意されている。

    ```rust
    use proconio::input;
    use proconio::marker::Usize1;
    use proconio::source::once::OnceSource;

    input! {
        from OnceSource::from("3\n2 1 2"),
        g: [Usize1],
    }
    assert_eq!(g, &[1, 0, 1]);
    ```

また`#[fastout]`は[Rustで高速な標準出力 - κeenのHappy Hacκing Blog][proconio-crate-rustdekousokunahyoujunshutsuryoku]で紹介されているような`BufWriter`を使う方法を自動でやるようにできるマクロ。
関数内の`print!`と`println!`を置き換える。

`println!`は遅いので10^5個程の要素を出力しようとすると150msくらい持っていかれる。
致命的ではないものの精神的に良くないので大抵は`BufWriter`を使う。
ただこれはほんの少しだけ面倒。

```rust
use std::io::{self, BufWriter, Write as _};

fn main() {
    let ans: Vec<i64> = unimplemented!();

    let stdout = io::stdout();
    let mut stdout = BufWriter::new(stdout.lock());

    for ans in ans {
        // 間違えて`println!`を使わないように注意
        writeln!(stdout, "{}", ans).unwrap();
    }
    stdout.flush().unwrap();
}
```

```rust
// あるいは
use std::io::{self, BufWriter, StdoutLock, Write as _};

fn main() {
    let ans: Vec<i64> = unimplemented!();

    buf_print(|stdout| {
        macro_rules! println { ($($tt:tt)*) => { writeln!(stdout, $($tt)*).unwrap() }; }
        for ans in ans {
            println!("{}", ans);
        }
    });
}

fn buf_print(f: impl FnOnce(&mut BufWriter<StdoutLock>)) {
    let stdout = io::stdout();
    let mut stdout = BufWriter::new(stdout.lock());
    f(&mut stdout);
    stdout.flush().unwrap();
}
```

proconioなら`main()`に`#[proconio::fastout]`を付けるだけでいい。

```rust
#[proconio::fastout]
fn main() {
    let ans: Vec<i64> = unimplemented!();

    for ans in ans {
        println!("{}", ans);
    }
}
```

###### Examples

- [`examples/abc054-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc054-c.rs)
- [`examples/abc057-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-proconio.rs)
- [`examples/abc073-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc073-d.rs)
- [`examples/abc118-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-proconio.rs)
- [`examples/abc121-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-proconio.rs)
- [`examples/abc129-f.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc129-f.rs)
- [`examples/abc141-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc141-c.rs)
- [`examples/abc142-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc142-c.rs)
- [`examples/abc144-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc144-d.rs)
- [`examples/abc150-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc150-d.rs)
- [`examples/abc151-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc151-d.rs)
- [`examples/apg4b-ex25.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/apg4b-ex25.rs)
- [`examples/arc065-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/arc065-c.rs)
- [`examples/arc084-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/arc084-c.rs)
- [`examples/atc001-b.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/atc001-b.rs)
- [`examples/atc002-b.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/atc002-b.rs)
- [`examples/practice-a-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-proconio.rs)
- [`examples/practice-b-proconio.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-proconio.rs)
- [`examples/sumitrust2019-c.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/sumitrust2019-c.rs)

[proconio-crate-latest]:            https://crates.io/crates/proconio
[proconio-crate-docs]:              https://docs.rs/proconio
[proconio-crate-stars]:             https://github.com/statiolake/proconio-rs/stargazers
[proconio-crate-open-issues]:       https://github.com/statiolake/proconio-rs/issues
[proconio-crate-badge-v]:           https://img.shields.io/crates/v/proconio?label=latest
[proconio-crate-badge-docs]:        https://docs.rs/proconio/badge.svg
[proconio-crate-badge-l]:           https://img.shields.io/crates/l/proconio
[proconio-crate-badge-d]:           https://img.shields.io/crates/d/proconio
[proconio-crate-badge-stars]:       https://img.shields.io/github/stars/statiolake/proconio-rs?style=social
[proconio-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/statiolake/proconio-rs?style=social

[proconio-crate-input]:                             https://docs.rs/proconio/0.3/proconio/macro.input.html
[proconio-crate-fastout]:                           https://docs.rs/proconio-derive/0.1/proconio_derive/attr.fastout.html
[proconio-crate-qiita-tanakh-read-macros]:          https://qiita.com/tanakh/items/0ba42c7ca36cd29d0ac8
[proconio-crate-tanakh-competitive-rs]:             https://github.com/tanakh/competitive-rs
[proconio-crate-line-source]:                       https://docs.rs/proconio/0.3/proconio/source/line/struct.LineSource.html
[proconio-crate-once-source]:                       https://docs.rs/proconio/0.3/proconio/source/once/struct.OnceSource.html
[proconio-crate-auto]:                              https://docs.rs/proconio/0.3/proconio/source/auto/index.html
[proconio-crate-oj]:                                https://pypi.org/project/online-judge-tools
[proconio-crate-readable]:                          https://docs.rs/proconio/0.3/proconio/source/trait.Readable.html
[proconio-crate-from-str]:                          https://doc.rust-lang.org/stable/std/str/trait.FromStr.html
[proconio-crate-rustdekousokunahyoujunshutsuryoku]: https://keens.github.io/blog/2017/10/05/rustdekousokunahyoujunshutsuryoku

##### text\_io

[![badge][text-io-crate-badge-v]][text-io-crate-latest]
[![badge][text-io-crate-badge-docs]][text-io-crate-docs]
[![badge][text-io-crate-badge-l]][text-io-crate-latest]
[![badge][text-io-crate-badge-d]][text-io-crate-latest]
[![badge][text-io-crate-badge-stars]][text-io-crate-stars]
[![badge][text-io-crate-badge-open-issues]][text-io-crate-open-issues]

[`read!`][text-io-crate-read]マクロを提供。

###### Version

v0.1.7

###### How popular

-

###### Details

[現在"The MIT non-military non-spy License"なるライセンスで配布されている。][text-io-crate-license-issue]

`read!()` (引数無し)で[`FromStr`][text-io-crate-from-str]な値を1つずつ読める。
`scanf`っぽいことができるが空白文字区切りなら`read!()`しか使わないだろう。

問題点としては

- 仕組み上遅い

    [Rustの競プロ向け入力関数やマクロを高速化できるかやってみた][text-io-crate-tatsuya6502s-qiita-article]という記事と同様の方法で性能評価するとこうなった。

    | プログラム        | 内容                                                     | 所要時間(秒) |
    | ----------------- | -------------------------------------------------------- | -----------: |
    | main1a            | (記事本編) `read()`関数                                  |        7.751 |
    | main1b            | (記事本編) 改良版`reads()`, `readl()`メソッド            |        2.308 |
    | main1b改          | (記事本編) `main1b`で`str::from_utf8_unchecked()`を使用  |        1.953 |
    | main2a            | (記事本編) `get!()`マクロ                                |        2.550 |
    | main2b            | (記事本編) 改良版`get!()`マクロ                          |        2.127 |
    | main3a            | (コメント欄) `InputScanner<R: BufRead>`                  |        1.895 |
    | main3b            | (コメント欄) `InputScanOnce`                             |        1.658 |
    | tanakh-input-once | @tanakh氏のオリジナルの`input!` (EOFまで一度に)          |        2.021 |
    | tanakh-input-line | @tanakh氏のオリジナルの`input!` (行ごと)                 |        5.996 |
    | proconio          | `proconio`クレート                                       |        2.039 |
    | text-io           | `text_io`クレート                                        |       14.544 |
    | whiteread         | `whiteread`クレート                                      |        2.523 |
    | iostream          | C++ (g++ 9.2.0 with `-std=c++17 -O2`)の`iostream`        |        3.791 |
    | cstdio            | C++ (g++ 9.2.0 with `-std=c++17 -O2`)の`cstdio`          |        3.223 |

    また`read!()`は[実装上も単なる`read!("{}")`のエイリアス][text-io-crate-src]であり、パフォーマンスのための特殊化はされていない。

- 使うには`#[macro_use] extern crate text_io;`とするかglob importするか下のように`try_read, try_scan`ごと`use`する必要がある

- [Clippy][text-io-crate-clippy]のwarningを踏む。黙らせるには下のように`#allow(clippy::try_err)`とする必要がある

というのがあり、下2つは筆者(@qryxip)がこれらを解決するPull Requestを出してマージされたがおそらく[これ][text-io-crate-license-change]に反応があるまでversion bumpは行なわれないと思われる。


###### Examples

- [`examples/abc057-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-text-io.rs)
- [`examples/abc118-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-text-io.rs)
- [`examples/abc121-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-text-io.rs)
- [`examples/practice-a-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-text-io.rs)
- [`examples/practice-b-text-io.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-text-io.rs)

[text-io-crate-latest]:            https://crates.io/crates/text_io
[text-io-crate-docs]:              https://docs.rs/text_io
[text-io-crate-stars]:             https://github.com/oli-obk/rust-si/stargazers
[text-io-crate-open-issues]:       https://github.com/oli-obk/rust-si/issues
[text-io-crate-badge-v]:           https://img.shields.io/crates/v/text_io?label=latest
[text-io-crate-badge-docs]:        https://docs.rs/text_io/badge.svg
[text-io-crate-badge-l]:           https://img.shields.io/crates/l/text_io
[text-io-crate-badge-d]:           https://img.shields.io/crates/d/text_io
[text-io-crate-badge-stars]:       https://img.shields.io/github/stars/oli-obk/rust-si?style=social
[text-io-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/oli-obk/rust-si?style=social

[text-io-crate-read]:                       https://docs.rs/text_io/0.1/text_io/macro.read.html
[text-io-crate-license-issue]:              https://github.com/oli-obk/rust-si/issues/17
[text-io-crate-from-str]:                   https://doc.rust-lang.org/stable/std/str/trait.FromStr.html
[text-io-crate-tatsuya6502s-qiita-article]: https://qiita.com/tatsuya6502/items/cd448486f7ef7b5b8c7e#_reference-e19bea9b7408ca0ce322
[text-io-crate-src]:                        https://docs.rs/text_io/0.1.7/src/text_io/lib.rs.html#149
[text-io-crate-clippy]:                     https://github.com/rust-lang/rust-clippy
[text-io-crate-license-change]:             https://github.com/nakeep/rust-si/pull/1

##### whiteread

[![badge][whiteread-crate-badge-v]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-docs]][whiteread-crate-docs]
[![badge][whiteread-crate-badge-l]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-d]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-stars]][whiteread-crate-stars]
[![badge][whiteread-crate-badge-open-issues]][whiteread-crate-open-issues]

`std::cin`の使い勝手を再現したらしい。

###### Version

v0.5.0

###### How popular

-

###### Details

MSRV (Minimal supported Rust version)が~~1.15~~ 1.20 (v0.5.0で)であり、`whiteread`自身を単体のファイルに展開するCLIツール`whiteread-template`が付属している。
というよりむしろクレートとして提供されているのは[docs.rs][whiteread-crate-docs]に載せるためだけだと思われる。
競技プログラミングに特化したインターフェイスでありながら『実戦証明』された貴重なクレートであるとも言える。

###### Examples

- [`examples/abc057-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc057-b-whiteread.rs)
- [`examples/abc118-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc118-b-whiteread.rs)
- [`examples/abc121-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc121-b-whiteread.rs)
- [`examples/practice-a-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-a-whiteread.rs)
- [`examples/practice-b-whiteread.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/practice-b-whiteread.rs)

[whiteread-crate-latest]:            https://crates.io/crates/whiteread
[whiteread-crate-docs]:              https://docs.rs/whiteread
[whiteread-crate-stars]:             https://github.com/krdln/whiteread/stargazers
[whiteread-crate-open-issues]:       https://github.com/krdln/whiteread/issues
[whiteread-crate-badge-v]:           https://img.shields.io/crates/v/whiteread?label=latest
[whiteread-crate-badge-docs]:        https://docs.rs/whiteread/badge.svg
[whiteread-crate-badge-l]:           https://img.shields.io/crates/l/whiteread
[whiteread-crate-badge-d]:           https://img.shields.io/crates/d/whiteread
[whiteread-crate-badge-stars]:       https://img.shields.io/github/stars/krdln/whiteread?style=social
[whiteread-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/krdln/whiteread?style=social

#### 主に競技プログラミング用を想定したもの

このカテゴリに該当するクレートは、上の二つと後述する高速化に当てはまらないものです。利用範囲が主には競技プログラミングに限られるものの、競技プログラミングの面白さを損なわない範囲（ズルにならない範囲）で便利になるものになります。このカテゴリのクレートは利便性の面から導入を希望しますが、強く希望するものではありません。

##### modtype

[![badge][modtype-crate-badge-v]][modtype-crate-latest]
[![badge][modtype-crate-badge-docs]][modtype-crate-docs]
[![badge][modtype-crate-badge-l]][modtype-crate-latest]
[![badge][modtype-crate-badge-d]][modtype-crate-latest]
[![badge][modtype-crate-badge-stars]][modtype-crate-stars]
[![badge][modtype-crate-badge-open-issues]][modtype-crate-open-issues]

modint

###### Version

v0.7.0

###### How popular

- **今回の2019年言語アップデートを聞いて作られたクレート。**

###### Details

普通の整数型などと同じ感覚で扱うだけで自動的に`mod`を取ってくれる (参考: [C++での使用例][modtype-crate-example])

[modtype-crate-latest]:            https://crates.io/crates/modtype
[modtype-crate-docs]:              https://docs.rs/modtype
[modtype-crate-stars]:             https://github.com/qryxip/modtype/stargazers
[modtype-crate-open-issues]:       https://github.com/qryxip/modtype/issues
[modtype-crate-badge-v]:           https://img.shields.io/crates/v/modtype?label=latest
[modtype-crate-badge-docs]:        https://docs.rs/modtype/badge.svg
[modtype-crate-badge-l]:           https://img.shields.io/crates/l/modtype
[modtype-crate-badge-d]:           https://img.shields.io/crates/d/modtype
[modtype-crate-badge-stars]:       https://img.shields.io/github/stars/qryxip/modtype?style=social
[modtype-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/qryxip/modtype?style=social

[modtype-crate-example]: http://noshi91.hatenablog.com/entry/2019/03/31/174006

#### 高速化するもの

このカテゴリに該当するクレートは、Rustに標準で同等の機能をもつものが存在してもセキュリティなどの理由から高速性が犠牲になっている機能を置き換えるものです。利用シーンとしては主にマラソン形式のコンテストが想定されます。このカテゴリのクレートは今回のアップデートの趣旨に沿わない可能性が高いと認識しています。マラソンに対する扱いに変化があったときに再考していただけるよう、残してあります。

##### rustc-hash

[![badge][rustc-hash-crate-badge-v]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-docs]][rustc-hash-crate-docs]
[![badge][rustc-hash-crate-badge-l]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-d]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-stars]][rustc-hash-crate-stars]
[![badge][rustc-hash-crate-badge-open-issues]][rustc-hash-crate-open-issues]

高速なハッシュ関数

###### Version

v1.0.1

###### How popular

- リポジトリが[@rust-lang-nursery][rustc-hash-crate-rust-lang-nursery]下にある
- (名前からして当然だが) [rust-lang/rust][rustc-hash-crate-rust-lang-rust]で使われている

###### Details

名の通り`rustc`(とFirefox)で使われているハッシュ関数。
[`fnv`][rustc-hash-crate-fnv-crate]より速いらしい（[hatooさんのツイート][rustc-hash-crate-twitter-rustc-hash-perf]）

なお`nightly-2019-11-05`でベンチしたら以下の通りになった。

```console
$ cargo +nightly bench 2>/dev/null

running 12 tests
test bench_default_hasher         ... bench:   1,236,716 ns/iter (+/- 25,412)
test bench_default_hasher_80bytes ... bench:   5,129,332 ns/iter (+/- 89,715)
test bench_default_hasher_hashset ... bench:   5,001,261 ns/iter (+/- 87,264)
test bench_fnv                    ... bench:     916,566 ns/iter (+/- 1,850)
test bench_fnv_80bytes            ... bench:   9,169,264 ns/iter (+/- 40,484)
test bench_fnv_hashset            ... bench:   3,925,380 ns/iter (+/- 84,645)
test bench_metrohash              ... bench:     741,043 ns/iter (+/- 42,943)
test bench_metrohash_80bytes      ... bench:   4,102,943 ns/iter (+/- 207,716)
test bench_metrohash_hashset      ... bench:   3,858,755 ns/iter (+/- 71,850)
test bench_rustc_hash             ... bench:       8,555 ns/iter (+/- 44)
test bench_rustc_hash_80bytes     ... bench:   1,375,034 ns/iter (+/- 1,796)
test bench_rustc_hash_hashset     ... bench:   2,547,330 ns/iter (+/- 34,076)

test result: ok. 0 passed; 0 failed; 0 ignored; 12 measured; 0 filtered out

```

[rustc-hash-crate-latest]:            https://crates.io/crates/rustc-hash
[rustc-hash-crate-docs]:              https://docs.rs/rustc-hash
[rustc-hash-crate-stars]:             https://github.com/rust-lang-nursery/rustc-hash/stargazers
[rustc-hash-crate-open-issues]:       https://github.com/rust-lang-nursery/rustc-hash/issues
[rustc-hash-crate-badge-v]:           https://img.shields.io/crates/v/rustc-hash?label=latest
[rustc-hash-crate-badge-docs]:        https://docs.rs/rustc-hash/badge.svg
[rustc-hash-crate-badge-l]:           https://img.shields.io/crates/l/rustc-hash
[rustc-hash-crate-badge-d]:           https://img.shields.io/crates/d/rustc-hash
[rustc-hash-crate-badge-stars]:       https://img.shields.io/github/stars/rust-lang-nursery/rustc-hash?style=social
[rustc-hash-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-lang-nursery/rustc-hash?style=social

[rustc-hash-crate-rust-lang-nursery]:       https://github.com/rust-lang-nursery
[rustc-hash-crate-rust-lang-rust]:          https://github.com/rust-lang/rust
[rustc-hash-crate-fnv-crate]:               https://crates.io/crates/fnv
[rustc-hash-crate-twitter-rustc-hash-perf]: https://twitter.com/hatookov/status/1133744614412652545

##### smallvec

[![badge][smallvec-crate-badge-v]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-docs]][smallvec-crate-docs]
[![badge][smallvec-crate-badge-l]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-d]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-stars]][smallvec-crate-stars]
[![badge][smallvec-crate-badge-open-issues]][smallvec-crate-open-issues]

ある長さまで要素を『直に』持ち、残りをヒープアロケートする可変長配列

###### Version

v1.1.0

###### How popular

- 2020-01-07+09:00現在Rust Playgroundで使用可能
- リポジトリが[@servo][smallvec-crate-servo]下にある
- [rust-lang/rust][smallvec-crate-rust-lang-rust]で使われている

###### Details

C++の[`boost::container::small_vector`][smallvec-crate-boost-small-vector]のようなもの。
可変長が必要だが大半は要素数1か2、という場合に便利。

[`boost::container::static_vector`][smallvec-crate-boost-static-vector]のようなものを提供する[`arrayvec`][smallvec-crate-arrayvec-crate]というクレートがあり、こちらもPlaygroundで使用可能であるが`smallvec`で代用できると判断したため提案からは外してある。
こちらの用途としては要素数が高々定数個だがそれ未満の場合が普通にあるという場合に使える。

###### Examples

```diff
+use smallvec::SmallVec;
+
 use std::iter;

 let probably_single_values = (0..100)
     .map(|i| generate_values(i).collect())
-    .collect::<Vec<Vec<_>>>();
+    .collect::<Vec<SmallVec<[_; 1]>>>();
```

- [`examples/abc151-d.rs`](https://github.com/qryxip/atcoder-rust-base/blob/ja-all-enabled-more-tests/examples/abc151-d.rs)

[smallvec-crate-latest]:            https://crates.io/crates/smallvec
[smallvec-crate-docs]:              https://docs.rs/smallvec
[smallvec-crate-stars]:             https://github.com/servo/rust-smallvec/stargazers
[smallvec-crate-open-issues]:       https://github.com/servo/rust-smallvec/issues
[smallvec-crate-badge-v]:           https://img.shields.io/crates/v/smallvec?label=latest
[smallvec-crate-badge-docs]:        https://docs.rs/smallvec/badge.svg
[smallvec-crate-badge-l]:           https://img.shields.io/crates/l/smallvec
[smallvec-crate-badge-d]:           https://img.shields.io/crates/d/smallvec
[smallvec-crate-badge-stars]:       https://img.shields.io/github/stars/servo/rust-smallvec?style=social
[smallvec-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/servo/rust-smallvec?style=social

[smallvec-crate-servo]:               https://github.com/servo
[smallvec-crate-rust-lang-rust]:      https://github.com/rust-lang/rust
[smallvec-crate-boost-small-vector]:  https://www.boost.org/doc/libs/1_71_0/doc/html/boost/container/small_vector.html
[smallvec-crate-arrayvec-crate]:      https://crates.io/crates/arrayvec
[smallvec-crate-boost-static-vector]: https://www.boost.org/doc/libs/1_71_0/doc/html/boost/container/static_vector.html

##### jemallocator

[![badge][jemallocator-crate-badge-v]][jemallocator-crate-latest]
[![badge][jemallocator-crate-badge-docs]][jemallocator-crate-docs]
[![badge][jemallocator-crate-badge-l]][jemallocator-crate-latest]
[![badge][jemallocator-crate-badge-d]][jemallocator-crate-latest]
[![badge][jemallocator-crate-badge-stars]][jemallocator-crate-stars]
[![badge][jemallocator-crate-badge-open-issues]][jemallocator-crate-open-issues]

代替ヒープアロケータ

###### Version

v0.3.2

###### How popular

- [`apple-darwin`や`unknown-linux-gnu`ではRust 1.31.1までデフォルトのアロケータだった][jemallocator-crate-rust-1.32.0-release]。

###### Requirements

`pc-windows-msvc`ではビルドできないため`cfg(not(windows))`で指定。
[`pc-windows-gnu`向けにはAppVeyorが走っているがずっと真っ赤][jemallocator-crate-appveyor]。(下のほうは緑に見えるが`allow_failures`しただけで中身は赤)

###### Details

いくつもの問題によりRust 1.32.0からシステムアロケータに置きかえられたが、システムアロケータより速くなるケースは依然として存在する。 (TODO: 具体例)

[jemallocator-crate-latest]:            https://crates.io/crates/jemallocator
[jemallocator-crate-docs]:              https://docs.rs/jemallocator
[jemallocator-crate-stars]:             https://github.com/gnzlbg/jemallocator/stargazers
[jemallocator-crate-open-issues]:       https://github.com/gnzlbg/jemallocator/issues
[jemallocator-crate-badge-v]:           https://img.shields.io/crates/v/jemallocator?label=latest
[jemallocator-crate-badge-docs]:        https://docs.rs/jemallocator/badge.svg
[jemallocator-crate-badge-l]:           https://img.shields.io/crates/l/jemallocator
[jemallocator-crate-badge-d]:           https://img.shields.io/crates/d/jemallocator
[jemallocator-crate-badge-stars]:       https://img.shields.io/github/stars/gnzlbg/jemallocator?style=social
[jemallocator-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/gnzlbg/jemallocator?style=social

[jemallocator-crate-rust-1.32.0-release]: https://blog.rust-lang.org/2019/01/17/Rust-1.32.0.html#jemalloc-is-removed-by-default
[jemallocator-crate-appveyor]:            https://ci.appveyor.com/project/gnzlbg/jemallocator/history

##### jemalloc-ctl

[![badge][jemalloc-ctl-crate-badge-v]][jemalloc-ctl-crate-latest]
[![badge][jemalloc-ctl-crate-badge-docs]][jemalloc-ctl-crate-docs]
[![badge][jemalloc-ctl-crate-badge-l]][jemalloc-ctl-crate-latest]
[![badge][jemalloc-ctl-crate-badge-d]][jemalloc-ctl-crate-latest]
[![badge][jemalloc-ctl-crate-badge-stars]][jemalloc-ctl-crate-stars]
[![badge][jemalloc-ctl-crate-badge-open-issues]][jemalloc-ctl-crate-open-issues]

> A safe wrapper over `jemalloc`'s `mallctl*()` control and introspection APIs.

###### Version

v0.3.3

###### Requirements

[`jemallocator`](#jemallocator)と同様。

###### Details

TODO

[jemalloc-ctl-crate-latest]:            https://crates.io/crates/jemalloc-ctl
[jemalloc-ctl-crate-docs]:              https://docs.rs/jemalloc-ctl
[jemalloc-ctl-crate-stars]:             https://github.com/gnzlbg/jemallocator/stargazers
[jemalloc-ctl-crate-open-issues]:       https://github.com/gnzlbg/jemallocator/issues
[jemalloc-ctl-crate-badge-v]:           https://img.shields.io/crates/v/jemalloc-ctl?label=latest
[jemalloc-ctl-crate-badge-docs]:        https://docs.rs/jemalloc-ctl/badge.svg
[jemalloc-ctl-crate-badge-l]:           https://img.shields.io/crates/l/jemalloc-ctl
[jemalloc-ctl-crate-badge-d]:           https://img.shields.io/crates/d/jemalloc-ctl
[jemalloc-ctl-crate-badge-stars]:       https://img.shields.io/github/stars/gnzlbg/jemallocator?style=social
[jemalloc-ctl-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/gnzlbg/jemallocator?style=social
