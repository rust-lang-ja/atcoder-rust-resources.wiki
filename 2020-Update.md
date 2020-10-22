## AtCoder 2020年言語アップデート以降の環境

AtCoder の2020年言語アップデート以降で利用できるようになる Rust のバージョンとクレートの一覧です。

### Rust

- [version](https://github.com/rust-lang/rust/blob/master/RELEASES.md)は1.42.0
- [edition](https://doc.rust-lang.org/edition-guide/editions/index.html)は`2018`
- [target](https://doc.rust-lang.org/stable/rustc/platform-support.html)は`x86_64-unknown-linux-gnu`
- 直のrustcではなくCargoによるビルド
    - コマンドは`cargo build --release --offline --quiet` ([Language Test 202001](https://atcoder.jp/contests/language-test-202001))
    - ワークスペースは`/imojudge/rust`
    - `Cargo.toml`には[`profile`](https://doc.rust-lang.org/cargo/reference/profiles.html)の設定はされていない
    - `Cargo.toml`の[`dependencies`](https://doc.rust-lang.org/cargo/guide/dependencies.html): [1](https://github.com/rust-lang-ja/atcoder-rust-base/blob/c61d275ff82a40951e64c771d1680da515b9f421/Cargo.toml#L15-L114) [2](https://github.com/qryxip/cargo-compete/blob/e49d29fcd243bfb34e51469a68abf82868cefb5f/resources/atcoder-deps.toml)
    - [`Cargo.lock`](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html): [1](https://github.com/rust-lang-ja/atcoder-rust-base/blob/c61d275ff82a40951e64c771d1680da515b9f421/Cargo.lock) [2](https://github.com/qryxip/cargo-compete/blob/e49d29fcd243bfb34e51469a68abf82868cefb5f/resources/atcoder-cargo-lock.toml)

情報を割り出すのには各コンテストの「コードテスト」("Custom Test")を使うといいです。

ただ2KiB (一時期は1KiBだった)の出力の制限があります。
[atcoder-rust-base](https://github.com/rust-lang-ja/atcoder-rust-base/tree/ja-all-enabled)を用意するにあたってはこのようなツールを作ってファイルを`cat`しました。

[bash-on-atcoder](https://crates.io/crates/bash-on-atcoder) (Crates.ioには最近上げた)

See also:

<https://github.com/rust-lang-ja/atcoder-rust-resources/wiki/Since-1.15.1#以上の情報を割り出す方法>

### クレート

最終的には次のクレートが導入される予定です。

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
- [indexmap](#indexmap)
- [regex](#regex)
- [lazy\_static](#lazy_static)
- [ordered-float](#ordered-float)
- [ascii](#ascii)
- [permutohedron](#permutohedron)
- [superslice](#superslice)
- [itertools](#itertools)
- [itertools-num](#itertools-num)
- [maplit](#maplit)
- [either](#either)
- [im-rc](#im-rc)
- [fixedbitset](#fixedbitset)
- [bitset-fixed](#bitset-fixed)
- [proconio](#proconio)
- [text\_io](#text_io)
- [whiteread](#whiteread)
- [rustc-hash](#rustc-hash)
- [smallvec](#smallvec)

#### num

[![badge][num-crate-badge-v]][num-crate-latest]
[![badge][num-crate-badge-docs]][num-crate-docs]
[![badge][num-crate-badge-l]][num-crate-latest]
[![badge][num-crate-badge-d]][num-crate-latest]
[![badge][num-crate-badge-stars]][num-crate-stars]
[![badge][num-crate-badge-open-issues]][num-crate-open-issues]

数値型に対するサポートを充実させるクレートです。

##### Version

v0.2.1

##### Sub-crates

- num-bigint v0.2.6   [![badge][num-crate-num-bigint-crate-badge-v]][num-crate-num-bigint-crate-latest]      [![badge][num-crate-num-bigint-crate-badge-d]][num-crate-num-bigint-crate-latest]
- num-complex v0.2.4  [![badge][num-crate-num-complex-crate-badge-v]][num-crate-num-complex-crate-latest]    [![badge][num-crate-num-complex-crate-badge-d]][num-crate-num-complex-crate-latest]
- num-integer v0.1.42 [![badge][num-crate-num-integer-crate-badge-v]][num-crate-num-integer-crate-latest]    [![badge][num-crate-num-integer-crate-badge-d]][num-crate-num-integer-crate-latest]
- num-iter v0.1.40    [![badge][num-crate-num-iter-crate-badge-v]][num-crate-num-iter-crate-latest]          [![badge][num-crate-num-iter-crate-badge-d]][num-crate-num-iter-crate-latest]
- num-rational v0.2.4 [![badge][num-crate-num-rational-crate-badge-v]][num-crate-num-rational-crate-latest]  [![badge][num-crate-num-rational-crate-badge-d]][num-crate-num-rational-crate-latest]
- num-traits v0.2.11  [![badge][num-crate-num-traits-crate-badge-v]][num-crate-num-traits-crate-latest]      [![badge][num-crate-num-traits-crate-badge-d]][num-crate-num-traits-crate-latest]

##### Details

`num` それ自体は上にあげた6つのサブクレートをまとめて再公開しているクレートです。今現在 `num` 上で実装されている関数や構造体はありません。 例えば多倍長整数は実際には  `num_bigint` クレート内で実装されていますが、直接このクレートを依存関係に追加しなくても `num::bigint` としてアクセスすることができるようになっています。さらによく使われる一部のアイテム、例えば `num_bigint::BigInt` などは `num` 直下でも再公開されており、 `num::BigInt` として使うことができます。

各サブクレートを簡単に紹介します。

- `num-traits`

    組み込み数値型を統一的に扱えるトレイトを提供します。

    順番（アルファベット順）を前後してこちらから紹介します。
    Rustの整数型や浮動小数点数型には多くの同名のメソッド（例えば `{min, max}_value`, `{leading, trailing}_zeros`, `pow` など）が用意されていますが、それらをトレイトにまとめる抽象化はなされていません。
    また、数値型の間をキャストするのに使う演算子 [`as`][num-crate-num-traits-crate-as] をオーバーライドすることもできません。
    これらの抽象化を提供することで、多くの数値型に対してジェネリックに使える関数などを定義しやすくするのが `num-traits` です。

    `num-traits`は[`PrimInt`][num-crate-num-traits-crate-prim-int], [`Float`][num-crate-num-traits-crate-float]をはじめとした多数のトレイトを提供します。
    また、個別に指定すると面倒になりがちな複数のトレイトをまとめたトレイト（例えば`+-*/%`をすべて実装していることを表す[`NumOps`][num-crate-num-traits-crate-num-ops] など）を提供します。

    また数値型の抽象化の他にも`One`と`Mul`でべき乗を計算する[`pow`][num-crate-num-traits-crate-num-pow]や[`Float::integer_decode`][num-crate-num-traits-crate-num-float]といった関数が新たに定義, 実装されています。
    これらも地味ながら有用です。

    `num-traits`による抽象化は良くできていて、競技プログラミングのライブラリ整備においても有用です。
    現状AtCoderの他においては使えませんが、**必要なものに絞れば**各トレイトの模倣は簡単です。
    例えば上記の`NumOps`の定義は[これ][num-crate-num-traits-crate-num-ops-src]なのでこれを真似れば`T: Add<Output = T> + Sub<Output = T> + Mul<Output = T> + ..`とする必要はなくなります。
    ボイラープレートが嵩むなら、Rustのプログラミング全般に言えますが`macro_rules!`が有用です。
    AtCoder以外のコンテストに参加する方もライブラリを整備するときに参考にしてみてはいかかでしょうか。

    あるいはまずはお試しで`num-traits`を活用してライブラリを組むという手もあります。
    クレート依存を絶ちたくなった場合、例として`PrimInt`はこのようにすれば簡易的なものが手に入ります。

    ```rust
    use std::ops::{Add, Div, Mul, Rem, Sub};

    // 必要な分だけ
    pub trait PrimInt:
        Copy
        + Ord
        + Add<Output = Self>
        + Sub<Output = Self>
        + Mul<Output = Self>
        + Div<Output = Self>
        + Rem<Output = Self>
    {
        fn zero(self) -> Self;
        fn one(self) -> Self;
        fn trailing_zeros(self) -> u32;
        fn pow(self, exp: u32) -> Self;
    }

    macro_rules! impl_prim_int(($($ty:ty),*) => {
        $(
            impl PrimInt for $ty {
                fn zero(self) -> Self {
                    0
                }

                fn one(self) -> Self {
                    1
                }

                fn trailing_zeros(self) -> u32 {
                    self.trailing_zeros()
                }

                fn pow(self, exp: u32) -> Self {
                    self.pow(exp)
                }
            }
        )*
    });

    impl_prim_int!(u8, u16, u32, u64, u128, usize, i8, i16, i32, i64, i128, isize);
    ```

- `num-iter`

    ジェネリックな整数型やカスタム整数型へのイテレータのサポートを追加します。

    プリミティブの整数型には[`std::iter::Step`][num-crate-num-iter-crate-std-iter-step]が実装されています。
    これはインクリメント等の操作を定義したトレイトです。
    これにより整数型の範囲（`a..b`や`a..=b`）はイテレータになり、for文で回せるようになります。
    しかしリンク先を見ていただけるとわかりますが`std::iter::Step`はまだunstableです。
    つまりカスタム整数型やジェネリック整数型に対して`a..b`等をイテレータにすることはできません。

    このクレートは代替として`std::cmp::PartialOrd` (大小比較)と`std::ops::Add` (加法)と `num_traits::One` (乗法単位元 = `1`)を使って範囲を示すイテレータを生成する関数を提供します。

    また、[`range_step`][num-crate-num-iter-crate-std-iter-step], [`range_step_inclusive`][num-crate-num-iter-crate-num-iter-step-inclusive]という`1`以外のステップを設定できるものもあります。
    ただRust 1.28で[`Iterator::step_by`][num-crate-num-iter-crate-std-iter-iterator-step-by]が安定化されたので具体的な整数型に対して使うことは無いでしょう。

    TODO: パフォーマンスは?

- `num-bigint`

    多倍長整数、すなわち巨大な整数のサポートです。

    通常のRustで利用できる型のうち最大の整数を扱える型は`u128`ですが、場合によってはそれよりも大きな数を扱いたいことがあります。
    そういったニーズに答える [`BigInt`][num-crate-num-bigint-crate-big-int], [`BigUint`][num-crate-num-bigint-crate-big-uint] と、それらの型の乱数を生成するのに利用する [`RandomBits`][num-crate-num-bigint-crate-random-bits] を提供しています。

- `num-complex`

    複素数型のサポートです。

    [`Complex<_>`][num-crate-num-complex-crate-complex], [`ComplexDistribution<_, _>`][num-crate-num-complex-crate-complex-distribution] を提供します。

- `num-integer`

    整数関連のサポートを強化します。

    `u16`, `i32`などの組み込み整数型と`BigInt`などのカスタム整数型を拡張する[`Integer`][num-crate-num-integer-crate-integer], [`Roots`][num-crate-num-integer-crate-roots]と、これらを使った関数 (`gcd`, `sqrt`, [`binomial`][num-crate-num-integer-crate-binomial] など) を提供します。

- `num-rational`

    有理数型、すなわち分数のサポートです。

    有理数を扱うときには通常浮動小数点数が用いられますが、大抵の場合誤差と戦う必要が出てます。

    このクレートは[`Ratio<_>`][num-crate-num-rational-crate-ratio]を提供します。
    これは以下の場合に有用です。

    1. 64-bit/64-bit、または128-bit/128-bitの分数で表現できる（一応`BigInt`や`BigUint`も使えますが..）
    2. 浮動小数点数だと苦しい（苦しくないのなら`f64`を使うべきです）
    3. 大小比較が必要（等値比較のみで良いのならいくつかのpに対してℤ/pℤ上で計算すれば良いです）

    See also: [誤差と戦う小手先のテク - みさわめも](https://misawa.github.io/others/avoid_errors/techniques_to_avoid_errors.html)

##### Examples

- [`examples/abc073-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc073-d.rs) (`num_traits::One`)
- [`examples/abc129-f.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc129-f.rs) (`num_traits::{PrimInt, Unsigned}`)
- [`examples/abc150-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc150-d.rs) (`num_integer::lcm`)
- [`examples/abc154-e.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc154-e.rs) (`num_integer::binomial`)
- [`examples/abc162-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc162-c.rs) (`num_integer::gcd`)
- [`examples/abc168-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc168-c.rs) (`num_complex::Complex`)
- [`examples/abc168-e.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc168-e.rs) (`num_rational::Ratio`, `num_traits::pow`)
- [`examples/agc026-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc026-c.rs) (`num_traits::pow`)
- [`examples/atc002-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/atc002-b.rs) (`num_bigint::BigUint::modpow`)
- [`examples/judge-update-202004-a.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-a.rs) (`num_traits::clamp`)
- [`examples/judge-update-202004-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-d.rs) (`num_integer::gcd`)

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

[num-crate-rust-issue]:                               https://github.com/rust-lang/rust/issues/17580
[num-crate-slack-comment]:                            https://rust-jp.slack.com/archives/CQ7TLGCGN/p1573002139007600
[num-crate-lib-rs]:                                   https://docs.rs/num/0.2/src/num/lib.rs.html
[num-crate-num-traits-crate-num]:                     https://docs.rs/num-traits/0.2/num_traits/trait.Num.html
[num-crate-num-traits-crate-float]:                   https://docs.rs/num-traits/0.2/num_traits/trait.Num.html
[num-crate-num-traits-crate-prim-int]:                https://docs.rs/num-traits/0.2/num_traits/int/trait.PrimInt.html
[num-crate-num-traits-crate-as]:                      https://doc.rust-lang.org/stable/std/keyword.as.html
[num-crate-num-traits-crate-num-ops]:                 https://docs.rs/num-traits/0.2/num_traits/trait.NumOps.html
[num-crate-num-traits-crate-num-ops-src]:             https://docs.rs/num-traits/0.2.11/src/num_traits/lib.rs.html#87-103
[num-crate-num-traits-crate-num-pow]:                 https://docs.rs/num-traits/0.2/num_traits/pow/fn.pow.html
[num-crate-num-traits-crate-num-float]:               https://docs.rs/num-traits/0.2/num_traits/float/trait.Float.html#tymethod.integer_decode
[num-crate-num-iter-crate-num-iter-step]:             https://docs.rs/num-iter/0.1/num_iter/struct.RangeStep.html
[num-crate-num-iter-crate-num-iter-step-inclusive]:   https://docs.rs/num-iter/0.1/num_iter/struct.RangeStepInclusive.html
[num-crate-num-iter-crate-std-iter-step]:             https://doc.rust-lang.org/stable/std/iter/trait.Step.html
[num-crate-num-iter-crate-std-iter-iterator]:         https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html
[num-crate-num-iter-crate-std-iter-iterator-step-by]: https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html#method.step_by
[num-crate-num-bigint-crate-big-int]:                 https://docs.rs/num-bigint/0.2/num_bigint/struct.BigInt.html
[num-crate-num-bigint-crate-big-uint]:                https://docs.rs/num-bigint/0.2/num_bigint/struct.BigUint.html
[num-crate-num-bigint-crate-random-bits]:             https://docs.rs/num-bigint/0.2/num_bigint/struct.RandomBits.html
[num-crate-num-complex-crate-complex]:                https://docs.rs/num-complex/0.2/num_complex/struct.Complex.html
[num-crate-num-complex-crate-complex-distribution]:   https://docs.rs/num-complex/0.2/num_complex/struct.ComplexDistribution.html
[num-crate-num-integer-crate-integer]:                https://docs.rs/num-integer/0.1/num_integer/trait.Integer.html
[num-crate-num-integer-crate-roots]:                  https://docs.rs/num-integer/0.1/num_integer/trait.Roots.html
[num-crate-num-integer-crate-binomial]:               https://docs.rs/num-integer/0.1/num_integer/fn.binomial.html
[num-crate-num-rational-crate-ratio]:                 https://docs.rs/num-rational/0.2/num_rational/struct.Ratio.html

#### num-derive

[![badge][num-derive-crate-badge-v]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-docs]][num-derive-crate-docs]
[![badge][num-derive-crate-badge-l]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-d]][num-derive-crate-latest]
[![badge][num-derive-crate-badge-stars]][num-derive-crate-stars]
[![badge][num-derive-crate-badge-open-issues]][num-derive-crate-open-issues]

自分で新しく作った newtype に、 `num` で定義されるトレイトを自動実装する機能を追加するクレートです。

##### Version

v0.3.0

##### Details

先に挙げられた `Float` や `Num` といったトレイトを、新しく定義した newtype に `#[derive(Num)]` などを利用して自動実装できるようになります。

Rust では、実質的に同じ型の値を持つ型であっても型システム上で区別するために新しい構造体を作る、いわゆる newtype パターンが広く利用されています。例えば、グラフ構造の頂点番号と重みに専用の `Index` 型や `Weight` 型を用意するなどが考えられます。こうすることで、たとえどちらも実質的には `i32` であったとしても、頂点番号と重みを間違えるとコンパイルエラーとなるようにでき、バグを埋め込む確率を下げることができます。しかし、区別する弊害として `Weight` 型同士の四則演算を個別に実装する必要が生まれます。この型への四則演算の実装をただひたすら中身の整数同士の演算として定義するのは面倒な作業なのですが、このクレートを使うと次のように自動実装させることができます。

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

すべての四則演算を定義するのは都合が悪い場合でも、例えば `Zero` だけ実装したり `FromPrimitive` だけ実装したりということも可能です。

また、値を取らない普通の enum に対して [`FromPrimitive`][num-derive-crate-from-primitive]と[`ToPrimitive`][num-derive-crate-to-primitive] を実装することもできます。数値を enum に変換することは Rust では少し難しいのですが、 `FromPrimitive` を実装すれば簡単になります。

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

##### Examples

- [`examples/abc129-f.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc129-f.rs) (`One`, `Zero`)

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

#### ndarray

[![badge][ndarray-crate-badge-v]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-docs]][ndarray-crate-docs]
[![badge][ndarray-crate-badge-l]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-d]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-stars]][ndarray-crate-stars]
[![badge][ndarray-crate-badge-open-issues]][ndarray-crate-open-issues]

多次元配列のサポートです。

##### Version

v0.13.0

##### Details

Python の `numpy.ndarray` のような多次元配列を提供します。

通常 Rust で二次元以上の配列を扱うときは `Vec<Vec<...>>` の形で扱いますが、これはその型の通り `Vec<...>` の `Vec` でしかないので、全要素に対する変更などのユーティリティは用意されていません。

`ndarray` では NumPy のものと同じように形状変更やスライス、多次元配列同士の演算などの様々な機能を提供します。また行列の演算にも用いることができます。

使い方について、 NumPy ユーザー向けのドキュメントが [`ndarray::doc::ndarray_for_numpy_users`](https://docs.rs/ndarray/0.13/ndarray/doc/ndarray_for_numpy_users/index.html) に用意されています。ここでは `ndarray` の使い方が NumPy で同等のことをするコードと対比する形で解説されています。

##### Examples

- [`examples/abc129-f.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc129-f.rs) (行列の積)
- [`examples/abc151-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc151-d.rs) (迷路を`Array2<bool>`で表現)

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

#### nalgebra

[![badge][nalgebra-crate-badge-v]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-docs]][nalgebra-crate-docs]
[![badge][nalgebra-crate-badge-l]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-d]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-stars]][nalgebra-crate-stars]
[![badge][nalgebra-crate-badge-open-issues]][nalgebra-crate-open-issues]

線形代数に特化したクレートです。

##### Version

v0.20.0

##### Sub-crates

- alga v0.9.3 [![badge][nalgebra-crate-alga-crate-badge-v]][nalgebra-crate-alga-crate-latest] [![badge][nalgebra-crate-alga-crate-badge-d]][nalgebra-crate-alga-crate-latest]

##### Details

線形代数、特に行列に対する演算 (例えば、通常の和・積、アフィン変換、あるいはLU分解など) を扱うクレートです。一部では `ndarray` と似た部分もありますが、より行列に特化しています。また、少し使い勝手の異なる部分もあります。(例えば `*` と `dot()` が行なう演算が `ndarray`（や NumPy）とは逆になっています。)

[`ndarray`](#ndarray) ほどの手軽さはないかもしれませんが、 NumPy が提供しているもので `ndarray` には無いような関数もいくつかあります。

`alga`は抽象化のためのトレイトを提供します。
代数構造を扱う[`alga::general`][nalgebra-crate-general]と線形代数を扱う[`alga::linear`][nalgebra-crate-linear]からなります。

See also: [データ構造と代数構造 - koba-e964の日記](https://koba-e964.hatenablog.com/entry/2016/12/14/214132)

##### Examples

- [`examples/abc145-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc145-c.rs) (`Point2`, `distance`)
- [`examples/abc157-e-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-naive.rs) (`alga::general`)
- [`examples/abc157-e-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-proconio.rs) (`alga::general`)
- [`examples/abc157-e-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-text-io.rs) (`alga::general`)
- [`examples/abc157-e-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-whiteread.rs) (`alga::general`)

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
[nalgebra-crate-general]:            https://docs.rs/alga/0.9/alga/general/index.html
[nalgebra-crate-linear]:             https://docs.rs/alga/0.9/alga/linear/index.html

#### libm

[![badge][libm-crate-badge-v]][libm-crate-latest]
[![badge][libm-crate-badge-docs]][libm-crate-docs]
[![badge][libm-crate-badge-l]][libm-crate-latest]
[![badge][libm-crate-badge-d]][libm-crate-latest]
[![badge][libm-crate-badge-stars]][libm-crate-stars]
[![badge][libm-crate-badge-open-issues]][libm-crate-open-issues]

C言語で馴染み深い数学ライブラリ、 libm の pure Rust による実装です。

##### Version

v0.2.1

##### Details

`core` (⊂ `std`)の浮動小数点数の関数は[LLVMの実装によるものが多い][libm-crate-rust-issue-60468]ですが、このクレートは基本的にplatform independentな結果を返すので[特に浮動小数点数を扱うライブラリによく使われています][libm-crate-rev-deps]。

しかしAtCoderにおいては他に気にするべき点が無数にありますし、実装の違いはさほど重要ではないので`std`の関数をそのまま使うのが良いでしょう。

ただ`std`でカバーされていない関数もいくつか存在します。
また関数名や呼び出し方が `math.h` (⊊ `cmath`) とほぼ一致するので、特に Rust に慣れていないだけの経験者には使いやすいかもしれません。

##### Examples

```diff
-let val = 10f64.powf(-9.0); // 実はプラットフォーム毎に微妙に挙動が違う
+let val = libm::pow(10.0, -9.0);
 assert_eq!(error.to_string(), "0.000000001");
```

- [`examples/abc144-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc144-d.rs) (`atan2`)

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

#### rand

[![badge][rand-crate-badge-v]][rand-crate-latest]
[![badge][rand-crate-badge-docs]][rand-crate-docs]
[![badge][rand-crate-badge-l]][rand-crate-latest]
[![badge][rand-crate-badge-d]][rand-crate-latest]
[![badge][rand-crate-badge-stars]][rand-crate-stars]
[![badge][rand-crate-badge-open-issues]][rand-crate-open-issues]

擬似乱数ライブラリです。

##### Version

v0.7.3

##### Sub-crates

- getrandom v0.1.14  [![badge][rand-crate-getrandom-crate-badge-v]][rand-crate-getrandom-crate-latest]     [![badge][rand-crate-getrandom-crate-badge-d]][rand-crate-getrandom-crate-latest]
- rand_chacha v0.2.2 [![badge][rand-crate-rand-chacha-crate-badge-v]][rand-crate-rand-chacha-crate-latest] [![badge][rand-crate-rand-chacha-crate-badge-d]][rand-crate-rand-chacha-crate-latest]
- rand_core v0.5.1   [![badge][rand-crate-rand-core-crate-badge-v]][rand-crate-rand-core-crate-latest]     [![badge][rand-crate-rand-core-crate-badge-d]][rand-crate-rand-core-crate-latest]
- rand_hc v0.2.0     [![badge][rand-crate-rand-hc-crate-badge-v]][rand-crate-rand-hc-crate-latest]         [![badge][rand-crate-rand-hc-crate-badge-d]][rand-crate-rand-hc-crate-latest]
- rand_pcg v0.2.1    [![badge][rand-crate-rand-pcg-crate-badge-v]][rand-crate-rand-pcg-crate-latest]       [![badge][rand-crate-rand-pcg-crate-badge-d]][rand-crate-rand-pcg-crate-latest]

##### Details

Rust には標準で疑似乱数を生成する機能がないため、乱数を利用するにはこのクレートを使う必要があります。このクレートは、例えば次のような擬似乱数生成器を提供します。

- [`OsRng`][rand-crate-os-rng] : プラットフォームごとに提供される方法で乱数を得る生成器。
- [`SmallRng`][rand-crate-small-rng] : より高速性を重視した乱数生成器。
- [`StdRng`][rand-crate-std-rng] : より安全性を重視した乱数生成器。
- [`ThreadRng`][rand-crate-thread-rng]

それぞれに特徴がありますが、暗号理論的に安全である必要はなくより高速なほうが望ましい競技プログラミングには `SmallRng` が向いています。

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

#### rand\_distr

[![badge][rand-distr-crate-badge-v]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-docs]][rand-distr-crate-docs]
[![badge][rand-distr-crate-badge-l]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-d]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-stars]][rand-distr-crate-stars]
[![badge][rand-distr-crate-badge-open-issues]][rand-distr-crate-open-issues]

より多くの種類の乱数の分布を提供します。

##### Version

v0.2.2

##### Details

[`rand::distribution`][rand-distr-crate-rand-distributions]を拡張するものです。さらにいくつかの分布が追加されます。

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

#### petgraph

[![badge][petgraph-crate-badge-v]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-docs]][petgraph-crate-docs]
[![badge][petgraph-crate-badge-l]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-d]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-stars]][petgraph-crate-stars]
[![badge][petgraph-crate-badge-open-issues]][petgraph-crate-open-issues]

グラフアルゴリズムを提供します。

##### Version

v0.5.0

##### Details

- [`Graph`][petgraph-crate-graph] : 隣接リスト形式のグラフです。
- [`StableGraph`][petgraph-crate-stable-graph] : `Graph` と同様ですが、頂点削除時の挙動が異なります。
- [`GraphMap`][petgraph-crate-graph-map] : `HashMap` を使った隣接リスト形式のグラフです。
- [`MatrixGraph`][petgraph-crate-matrix-graph] : 隣接行列形式のグラフです。
- [`Csr`][petgraph-crate-csr] : 隣接行列が疎行列であるようなグラフです。
- [`UnionFind`][petgraph-crate-union-find] : 素集合データ構造です。集合の「グループ分け」が効率的にできます。

また[グラフをgraphviz形式で表示する][petgraph-crate-dot]機能もあり、グラフの形を図示することも簡単にできます。日頃の勉強やデバッグ時に役立つかもしれません。

TODO: Boost や NetworkX との比較

##### Examples

- [`examples/abc054-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc054-c.rs) (`Graph::node_indices`)
- [`examples/abc073-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc073-d.rs) (`dijkstra`)
- [`examples/abc157-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-d.rs) (`GraphMap`, `UnionFind`)
- [`examples/atc001-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/atc001-b.rs) (`UnionFind`)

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

#### indexmap

[![badge][indexmap-crate-badge-v]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-docs]][indexmap-crate-docs]
[![badge][indexmap-crate-badge-l]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-d]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-stars]][indexmap-crate-stars]
[![badge][indexmap-crate-badge-open-issues]][indexmap-crate-open-issues]

挿入順を保つ `HashMap` を提供します。

##### Version

v1.3.2

##### Details

[`IndexMap`][indexmap-crate-index-map], [`IndexSet`][indexmap-crate-index-set] と、それらの [maplit](#maplit) 風のコンストラクタ用マクロ [`indexmap!`][indexmap-crate-indexmap], [`indexset!`][indexmap-crate-indexset] を提供します。基本的には機能・インターフェース共に `HashMap`, `HashSet` と同様ですが、 `iter()` や `keys()` などで得られるイテレータが要素を挿入した順に返すことを保証しています。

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

#### regex

[![badge][regex-crate-badge-v]][regex-crate-latest]
[![badge][regex-crate-badge-docs]][regex-crate-docs]
[![badge][regex-crate-badge-l]][regex-crate-latest]
[![badge][regex-crate-badge-d]][regex-crate-latest]
[![badge][regex-crate-badge-stars]][regex-crate-stars]
[![badge][regex-crate-badge-open-issues]][regex-crate-open-issues]

正規表現を提供します。

##### Version

v1.3.6

##### Details

Rust には標準で正規表現を扱う機能がないため、このクレートを利用する必要があります。 `str` 用の [`regex::Regex`][regex-crate-regex-regex] と `[u8]` 用の [`regex::bytes::Regex`][regex-crate-regex-regex-bytes-regex] が提供されます。

正規表現を使う前にはコンパイル処理が行われるため、繰り返し同じ正規表現を利用する場合は初回に一度だけコンパイルしたものを使い回すほうが高速です。したがって、正規表現を繰り返し呼ばれる関数で使ったり複数の関数で使い回したりするときは、コンパイル済みの正規表現をグローバル変数においておくほうが効率的です。これは遅延初期化グローバル変数を定義する `lazy_static` と組み合わせることで実現できます。

```rust
lazy_static! {
    static ref REGEX: Regex = Regex::new(r#"[Rr]egex"#).unwrap();
}
```

なお、正規表現にはバックスラッシュ (`\`) など通常の文字列では特別な意味を持つ文字が出現する機会も多いので、こういった場合は生文字列リテラルと言われる `r#"..."#` を使うことも手です。 `r#"` と `"#` で囲まれた部分は、ダブルクオート (`"`) やバックスラッシュ (`\`) であっても通常の文字とみなされます。

##### Examples

- [`examples/arc065-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/arc065-c.rs) (`regex::bytes::Regex`)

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

#### lazy\_static

[![badge][lazy-static-crate-badge-v]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-docs]][lazy-static-crate-docs]
[![badge][lazy-static-crate-badge-l]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-d]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-stars]][lazy-static-crate-stars]
[![badge][lazy-static-crate-badge-open-issues]][lazy-static-crate-open-issues]

遅延初期化されるグローバル変数を提供します。

##### Version

v1.4.0

##### Details

グローバル変数が存在するとスレッド安全性と可変参照の排他性を保つことが非常に困難となるため、 Rust ではグローバル変数、特にミュータブルなものはできるだけ使わせないよう設計されています。 ([言語からの削除すら検討されています。][lazy-static-crate-rust-issue-53639]) 例えば、ミュータブルなグローバル変数へのすべてのアクセスは unsafe です。また、必ずコンパイル時に値が定まるものしか置くことができません。Rust のグローバル変数 (static 変数) については [Rustのstaticいろいろ - 簡潔なQ][lazy-static-crate-hatenablog-static-items] といったページも参考になります。

なお、競技プログラミングでミュータブルなグローバル変数を利用することについては、 [競技プログラミングにてミュータブルなグローバル変数を使ってみたら書くスピードが上がりそう - Qiita](https://qiita.com/Cassin01/items/a2b67e200e87b61f41fa) という話題もありました。これについては [static mutの危険性 - Qiita](https://qiita.com/qnighy/items/46dbf8d2aff7c2531f4e) が参考になります。是非ではなく、簡単に速く書けるメリットもあり、そのトレードオフもあるというご紹介です。

一方、こうした制約はあまりにも不便でもあります。特に必ずコンパイル時に値が定まっていなければいけないため、要素をもつ `Vec` や `HashMap` 、あるいはコンパイル済み正規表現を持たせることもできません。そこで、最初のアクセスまで値の初期化を遅延するグローバル変数が考えられました。 `lazy_static` は、それを簡単に定義するためのマクロ [`lazy_static!`][lazy-static-crate-lazy-static] を提供しています。また、ミュータブルなグローバル変数が必要な場合も、これと `Mutex` などの適切なロックを組み合わせることで安全に定義することができます。

##### Examples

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

- [`examples/arc065-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/arc065-c.rs) ([regex](#regex)用に)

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

#### ordered-float

[![badge][ordered-float-crate-badge-v]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-docs]][ordered-float-crate-docs]
[![badge][ordered-float-crate-badge-l]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-d]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-stars]][ordered-float-crate-stars]
[![badge][ordered-float-crate-badge-open-issues]][ordered-float-crate-open-issues]

浮動小数点数に `Ord`/`Eq` を実装するためのラッパー [`NotNan<f64>`][ordered-float-not-nan], [`OrderedFloat<f64>`][ordered-float-ordered-float] を提供します。

##### Version

v1.0.2

##### Details

Rust では、等値比較のために [`Eq`][ordered-float-crate-eq] と [`PartialEq`][ordered-float-crate-partial-eq] が、順序比較のために [`Ord`][ordered-float-crate-ord] と [`PartialOrd`][ordered-float-crate-partial-ord] が用意されています。それぞれ2つずつあるのは前者と後者で満たすべき制約が異なるからです。詳しくはリンク先を参照していただけれると分かりますが、 `Eq` のほうが `PartialEq` よりも制約が強く、 `Ord` のほうが `PartialOrd` よりも制約が強くなっています。比較演算子は `PartialEq` と `PartialOrd` が実装されている型で利用できます。

`Eq` と `PartialEq` の区別がある理由は、 `a == a` (反射律と呼ばれます) が常には成り立たない型があるからです。例えば浮動小数点数においては `NaN != NaN` となります。しかし、それをもって浮動小数点数には `==` や `!=` 演算子を定義できないとするのはいささか極端です。したがって、比較演算子は反射律を要求しない `PartialEq` を利用します。

`Ord` と `PartialOrd` の区別がある理由も同様です。 `a < b`, `a == b`, `a > b` のいずれも成り立たないような `a`, `b` が存在する型があるからです。例えば浮動小数点数においては `NaN < NaN`, `NaN == NaN`, `NaN > NaN` はいずれも `false` となります。しかし、それをもって浮動小数点数には `<` や `>` 演算子を定義できないとするのはいささか極端です。したがって、比較演算子は反射律を要求しない `PartialOrd` を利用します。

一方で、厳密に順序が定まってほしい状況もあります。例えば**ジェネリックな**ソート関数において`NaN`のような値が混じっていると非常に困ります。他の言語だと対象の型には全順序であることを期待し、そうではない場合結果は保証されません。[C++に至っては鼻から悪魔が出てきます][ordered-float-crate-qnighys-blog]。 Rustでは対象が全順序でないと困る関数やデータ構造で`Eq`や`Ord`を要求することで意図しない変な結果になるのを防止しています。(ただしその実装で嘘をつくと当然変な結果になります)

非常に Rust らしく厳格な仕組みですが、実際に`Eq`または`Ord`が要求される場所では浮動小数点数をそのままで利用することができないという問題があります。

このうち関数については`.foo()`に対して大抵`.foo_by(impl FnMut(..) -> std::cmp::Ordering)`のようなものが共に用意されているのでこれを使えばどうにかすることができます。例えばソートについては以下のように雑にできます。この場合`NaN`が混じっていると`.unwrap()`の部分でpanicします。

```rust
let mut xs = vec![2.0, 1.0, 0.0];
xs.sort_unstable_by(|a, b| a.partial_cmp(b).unwrap());
```

`max`や`min`も同様に[`Iterator::max_by`][ordered-float-iterator-max-by]を使うかあるいは`f64::max`で[`fold`][ordered-float-iterator-fold]すれば良いです。

```rust
use std::f64;

static XS: &[f64] = &[0.0, 1.0, 2.0];

let max = XS.iter().copied().fold(f64::NEG_INFINITY, f64::max);
```

しかし`BTreeMap<_>` (B木のマップ)や`BinaryHeap<_>` (優先度付きキュー)等のデータ構造になるとこうはいきません。
`Ord`を実装する`f64`/`f32`のラッパーが必要になります。

```rust
use std::collections::BinaryHeap;

let mut queue = BinaryHeap::<f64>::new();

// error[E0599]: no function or associated item named `new` found for type `std::collections::BinaryHeap<f64>` in the current scope
//  --> src/lib.rs:6:36
//   |
// 5 | let mut queue = BinaryHeap::<f64>::new();
//   |                                    ^^^ function or associated item not found in `std::collections::BinaryHeap<f64>`
//   |
//   = note: the method `new` exists but the following trait bounds were not satisfied:
//           `f64 : std::cmp::Ord`
```

`ordered-float`はそのようなラッパーを2種類提供します。

- [`NotNan<_>`][ordered-float-not-nan]

    中身として `NaN` が含まれないことを保証します。 `NotNan::new`の返り値は`Result`で`NaN`を渡すと`Err`になります。 また計算過程で `NaN` となってしまった場合も整数型のように panic します。 ただしこちらはrelease build時でもチェックされます。 浮動小数点数は `NaN` を除けば `Ord` と `Eq` の要件を満たすため、 `NotNan` は `Ord` と `Eq` を実装することができます。

    実際に使う際ですが、`f64`から`NotNan<f64>`に変換するには`NotNan::new(x).unwrap()`とする必要があります。
    これは少々冗長です。
    ただ`NotNan<f64>`は`FromStr`を実装しているので標準入力からそのまま得ることができ、また四則演算の右辺には中身の型が許されているので`1.0`等のリテラルをどうするかについても困ることはそう無いはずです。

    ```rust
    use ordered_float::NotNan;

    let x = "42.0".parse::<NotNan<_>>().unwrap(); // `proconio`等で読む。
    let half: NotNan<_> = x / 2.0;
    let plus_one: NotNan<_> = x + 1.0;
    ```

    それでも`NotNan`のリテラルが必要になる場合にはマクロを一行用意すると良いでしょう。

    ```rust
    macro_rules! notnan(($lit:literal) => (NotNan::new($lit).unwrap()));

    let y = if p(x) { x } else { notnan!(1.0) };
    ```

- [`OrderedFloat<_>`][ordered-float-ordered-float]

    `NaN` を「その浮動小数点数型の中で最大の値で `NaN == NaN` となる値」と定義する方法です。

    こちらは`f64`からの変換は容易ですが`NotNan`と違い四則演算自体ができません。[`std::cmp::Reverse`][ordered-float-crate-std-cmp-reverse]のようなものだと思いましょう。

    ```rust
    use ordered_float::OrderedFloat;

    let x = "42.0".parse::<OrderedFloat<f64>>().unwrap();

    // Error
    //let half: OrderedFloat<f64> = x / 2.0;
    //let half: OrderedFloat<f64> = x / OrderedFloat(2.0);
    let half: f64 = *x / 2.0;
    let half: OrderedFloat<f64> = OrderedFloat(half);

    // Error
    //let plus_one: OrderedFloat<f64> = x + 1.0;
    //let plus_one: OrderedFloat<f64> = x + OrderedFloat(1.0);
    let plus_one: f64 = *x + 1.0;
    let plus_one: OrderedFloat<f64> = OrderedFloat(plus_one);
    ```

##### Examples

```diff
 use itertools::Itertools as _;
+use ordered_float::OrderedFloat;

-use std::cmp;
 use std::collections::BTreeSet;

-#[derive(PartialEq, PartialOrd, Debug)]
-struct DirtyOrd(f64);
-
-// The inner value cannot be `NaN`... probably!
-impl Eq for DirtyOrd {}
-
-impl Ord for DirtyOrd {
-    fn cmp(&self, rhs: &Self) -> cmp::Ordering {
-        self.partial_cmp(rhs).unwrap()
-    }
-}
-
 let mut input = "10.0 30.0 20.0".split_whitespace();
 macro_rules! read(($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap()));

 let mut set = BTreeSet::new();
-set.insert(DirtyOrd(read!(f64) + 1.1));
-set.insert(DirtyOrd(read!(f64) + 3.3));
-set.insert(DirtyOrd(read!(f64) + 2.2));
+set.insert(OrderedFloat(read!(f64) + 1.1));
+set.insert(OrderedFloat(read!(f64) + 3.3));
+set.insert(OrderedFloat(read!(f64) + 2.2));

-assert_eq!(set.iter().map(|DirtyOrd(x)| x).join(" "), "11.1 22.2 33.3");
+assert_eq!(set.iter().join(" "), "11.1 22.2 33.3");
```

```diff
 use itertools::Itertools as _;
+use ordered_float::NotNan;

-use std::cmp;
 use std::collections::BTreeSet;

-#[derive(PartialEq, PartialOrd, Debug)]
-struct DirtyOrd(f64);
-
-// The inner value cannot be `NaN`... probably!
-impl Eq for DirtyOrd {}
-
-impl Ord for DirtyOrd {
-    fn cmp(&self, rhs: &Self) -> cmp::Ordering {
-        self.partial_cmp(rhs).unwrap()
-    }
-}
-
 let mut input = "10.0 30.0 20.0".split_whitespace();
 macro_rules! read(($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap()));

 let mut set = BTreeSet::new();
-set.insert(DirtyOrd(read!(f64) + 1.1));
-set.insert(DirtyOrd(read!(f64) + 3.3));
-set.insert(DirtyOrd(read!(f64) + 2.2));
+set.insert(read!(NotNan<_>) + 1.1);
+set.insert(read!(NotNan<_>) + 3.3);
+set.insert(read!(NotNan<_>) + 2.2);

-assert_eq!(set.iter().map(|DirtyOrd(x)| x).join(" "), "11.1 22.2 33.3");
+assert_eq!(set.iter().join(" "), "11.1 22.2 33.3");
```

- [`examples/abc154-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc154-d.rs)

TODO: 浮動小数点数をpriority queueとかに突っ込まなければならない問題がAtCoder上にないか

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

[ordered-float-not-nan]:               https://docs.rs/ordered-float/1/ordered_float/struct.NotNan.html
[ordered-float-ordered-float]:         https://docs.rs/ordered-float/1/ordered_float/struct.OrderedFloat.html
[ordered-float-crate-partial-eq]:      https://doc.rust-lang.org/stable/std/cmp/trait.PartialEq.html
[ordered-float-crate-partial-ord]:     https://doc.rust-lang.org/stable/std/cmp/trait.PartialOrd.html
[ordered-float-crate-eq]:              https://doc.rust-lang.org/stable/std/cmp/trait.Eq.html
[ordered-float-crate-ord]:             https://doc.rust-lang.org/stable/std/cmp/trait.Ord.html
[ordered-float-iterator-max-by]:       https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html#method.max_by
[ordered-float-iterator-fold]:         https://doc.rust-lang.org/stable/std/iter/trait.Iterator.html#method.fold
[ordered-float-crate-qnighys-blog]:    https://qnighy.hatenablog.com/entry/20100715/1279160054
[ordered-float-b-tree-map]:            https://doc.rust-lang.org/stable/std/collections/struct.BTreeMap.html
[ordered-float-binary-heap]:           https://doc.rust-lang.org/stable/std/collections/struct.BinaryHeap.html
[ordered-float-crate-std-cmp-reverse]: https://doc.rust-lang.org/stable/std/cmp/struct.Reverse.html

#### ascii

[![badge][ascii-crate-badge-v]][ascii-crate-latest]
[![badge][ascii-crate-badge-docs]][ascii-crate-docs]
[![badge][ascii-crate-badge-l]][ascii-crate-latest]
[![badge][ascii-crate-badge-d]][ascii-crate-latest]
[![badge][ascii-crate-badge-stars]][ascii-crate-stars]
[![badge][ascii-crate-badge-open-issues]][ascii-crate-open-issues]

ASCII 文字列をより扱いやすくするクレートです。

##### Version

v1.0.0

##### Details

Rust の組み込みの文字列型 `&str` は UTF-8 文字列であり、1 文字が 1 バイトで表されるとは限らないため、文字列に対するインデックスアクセスができないようになっています。したがって、文字単位のランダムアクセスをするためには毎回 `.as_bytes()[i]` とするか、一度 `Vec<u8>` や `Vec<char>` に変換してから扱うこととなります。ランダムアクセスをできるようにする代わりに `str` にある (`replace` などの) 便利なメソッド類を諦めることになります。

しかし、競技プログラミングの世界で扱う文字列は基本的にはアルファベットのみなのでインデックスアクセスに何の問題もありません。 `ascii` はこういった需要に答え、 ASCII 文字のみを含むような文字列をもう少し扱いやすくするクレートです。 [`AsciiChar`][ascii-crate-ascii-char], [`AsciiStr`][ascii-crate-ascii-str], [`AsciiString`][ascii-crate-ascii-string] を提供します。それぞれの内部表現は`u8`, `[u8]`, `Vec<u8>`であり、インデックスアクセスにオーバーヘッドは生じません。

##### Examples

```rust
use ascii::{AsciiChar, AsciiStr};

let mut s = AsciiStr::from_ascii("abcde\n").unwrap().to_owned();
s[2] = AsciiChar::C;
assert_eq!(s, "abCde\n");
assert_eq!(s.trim_end(), "abCde");
```

- [`examples/abc168-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc168-b.rs) (`AsciiString::truncate`)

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

#### permutohedron

[![badge][permutohedron-crate-badge-v]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-docs]][permutohedron-crate-docs]
[![badge][permutohedron-crate-badge-l]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-d]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-stars]][permutohedron-crate-stars]
[![badge][permutohedron-crate-badge-open-issues]][permutohedron-crate-open-issues]

順列を生成します。

##### Version

v0.2.4

##### Details

`Ord` を実装するような型 `T` のスライス `[T]` の拡張メソッドとして `prev_permutation`, `next_permutation` を提供します。また、順に順列を返していくイテレータ `Heap` や、少しだけ高速に順列を列挙できる関数 [`heap_recursive`][permutohedron-crate-heap-recursive] を提供します。

`heap_recursive` は Heap のアルゴリズムを使うもので、順に数列を生成していく場合は `next_permutation` を繰り返し利用するよりも少しだけパフォーマンスがよいようです。また、値の順序を要求しないため浮動小数点数でもそのまま使えます (順序について詳しくは [`ordered-float` の項](#ordered-float)も参照ください) 。

##### Examples

```rust
use permutohedron::LexicalPermutation as _;

let mut values = [1, 2, 3];
loop {
    eprintln!("{:?}", values);
    if !values.next_permutation() {
        break;
    }
}
```

なお、 Rust には do-while 文はありませんが、 block expression `{ ... }` を利用すれば次のように書くこともできてしまいます。ただし、誤解を招きやすい書き方になるため十分な注意が必要です。

```rust
use permutohedron::LexicalPermutation as _;

let mut values = [1, 2, 3];
while {
    eprintln!("{:?}", values);
    values.next_permutation()
} {}
```

`heap_recursive()` 関数を利用する場合は次のようになります。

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

#### superslice

[![badge][superslice-crate-badge-v]][superslice-crate-latest]
[![badge][superslice-crate-badge-docs]][superslice-crate-docs]
[![badge][superslice-crate-badge-l]][superslice-crate-latest]
[![badge][superslice-crate-badge-d]][superslice-crate-latest]
[![badge][superslice-crate-badge-stars]][superslice-crate-stars]
[![badge][superslice-crate-badge-open-issues]][superslice-crate-open-issues]

スライスの扱いを強化します。

##### Version

v1.0.0

##### Details

スライスに対して [`Ext`][superslice-crate-ext] トレイトと[`Ext2`][superslice-crate-ext2]トレイトにより以下の拡張メソッドを提供します。

- `lower_bound`/`upper_bound`  
    昇順にソートされた列に対し、指定された値以上の値になる (`lower_bound`) / 指定された値を超える (`upper_bound`) のような最初のインデックスを二分探索により求めます。 Rust 1.17 からは [`BTreeSet::range`][superslice-crate-b-tree-set-range] を使うこともできます。
- `lower_bound_by_key`/`upper_bound_by_key`  
    `lower_bound`/`upper_bound` と同様ですが、要素そのものではなくその各要素から定まる値を使います。
- `lower_bound_by`/`upper_bound_by`  
    `lower_bound`/`upper_bound` と同様ですが、比較関数を指定します。
- `equal_range`/`equal_range_by`/`equal_range_by_key`
    昇順にソートされた列に対し、値が指定された値と等しいようなインデックスの範囲を返します。
- `next_permutation`/`prev_permutation`  
    `permutohedron` と同様に、列を前後の順列に変更する関数です。
- `apply_permutation`  
    もともとの列を、指定された順列に従って並び替える関数です。つまり、元の列を `before` 、適用後の列を `after` 、指定された順列を `perm` とすれば、 `after[i] == before[perm[i]]` となります。数学で言えば置換に当たります。
- `apply_inverse_permutation`  
    `apply_permutation` と同様ですが、与えられた配列による置換の逆を適用します。つまり、元の列を `before` 、適用後の列を `after` 、指定された順列を `perm` とすれば、 `after[perm[i]] == before[i]` となります。

##### Examples

- [`examples/arc084-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/arc084-c.rs) (`{lower, upper}_bound`)
- [`examples/abc142-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc142-c.rs) (`invert_permutation`)
- [`examples/abc143-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc143-d.rs) (`upper_bound`)
- [`examples/judge-update-202004-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-d.rs) (`lower_bound_by`)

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

#### itertools

[![badge][itertools-crate-badge-v]][itertools-crate-latest]
[![badge][itertools-crate-badge-docs]][itertools-crate-docs]
[![badge][itertools-crate-badge-l]][itertools-crate-latest]
[![badge][itertools-crate-badge-d]][itertools-crate-latest]
[![badge][itertools-crate-badge-stars]][itertools-crate-stars]
[![badge][itertools-crate-badge-open-issues]][itertools-crate-open-issues]

イテレータをさらに強力にするクレートです。

##### Version

v0.9.0

##### Details

[`Iterator`][itertools-crate-iterator] を拡張する [`Itertools`][itertools-crate-itertools] とその他の便利な関数やマクロを提供します。 Python の [more-itertools][itertools-crate-python-more-itertools] のような位置付けですが、単純に対応するものではなく、互いに存在しないものや対応していても名前が違う場合があります。

提供するものの例を挙げると、

- [`all_equal`][itertools-crate-itertools-all-equal]

```diff
-if xs.iter().all(|x| x % 2 == 0) || xs.iter().all(|x| x % 2 == 1) {
+if xs.iter().map(|x| x % 2).all_equal() {
     todo!();
 }
```

- [`tuple_combinations`][itertools-crate-itertools-tuple-combinations]

```diff
-for i in 0..xs.len() {
-    for j in 1 + 1..xs.len() {
-        todo!();
-    }
+for (i, j) in (0..xs.len()).tuple_combinations() {
+    todo!();
 }
```

```diff
 let ans = (0..xs.len())
-    .flat_map(|i| (i + 1..xs.len()).map(move |j| (i, j)))
+    .tuple_combinations()
     .map(|(i, j)| f(&xs[i..=j]))
     .sum::<i32>();
```

- [`iproduct!`][itertools-crate-itertools-iproduct]

```diff
-for i in 0..xs.len() {
-    for j in 0..ys.len() {
-        todo!();
-    }
+for (i, j) in iproduct!(0..xs.len(), 0..ys.len()) {
+    todo!();
 }
```

```diff
-let ans = (0..xs.len())
-    .flat_map(|i| (0..ys.len()).map(move |j| (i, j)))
+let ans = iproduct!(0..xs.len(), 0..ys.len())
     .map(|(i, j)| f(i, j))
     .sum::<i32>();
```

- [`chunks`][itertools-crate-itertools-chunks], [`join`][itertools-crate-itertools-join], [`tuple_windows`][itertools-crate-itertools-tuple-windows], ..

```diff
 let ans = xs
     .into_iter()
     .map(f)
-    .collect::<Vec<_>>()
-    .windows(2)
-    .map(|w| g(w[0], w[1]))
+    .tuple_windows()
+    .map(|(a, b)| g(a, b))
     .max()
     .unwrap();
```

```diff
 let ans = [1u32, 2, 3, 4, 5]
     .iter()
     .filter(|&x| x % 2 == 0)
-    .map(|x| (10 * x).to_string())
-    .collect::<Vec<_>>()
+    .map(|x| 10 * x)
     .join(" "); // `<[_]>::join` → `Itertools::join`
```

その他イテレータをソート済みにする[`sorted`][itertools-crate-itertools-sorted], 2つのイテレータをマージする [`merge`][itertools-crate-itertools-merge], イテレータの要素から `k` 個取り出す順列をすべて生成する [`permutations`][itertools-crate-itertools-permutations] の他、 [`combinations`][itertools-crate-itertools-combinations],  [`zip_longest`][itertools-crate-itertools-zip-longest], [`intersperse`][itertools-crate-itertools-intersperse], [`pad_using`][itertools-crate-itertools-pad-using], [`interleave`][itertools-crate-itertools-interleave],
[`coalesce`][itertools-crate-itertools-coalesce], [`set_from`][itertools-crate-itertools-set-from]など、挙げればキリがないような様々なメソッドが使えるようになります。

かなり多種多彩で便利なので、一度ドキュメントを読んでどのようなメソッドがあるのかを知っておくと役立つこともあると思います。
メソッドチェーン一本で解決できる問題が増えます。

See also:

- [itertoolsの紹介 - κeenのHappy Hacκing Blog](https://keens.github.io/blog/2019/12/06/itertoolsnoshoukai/)
- [Pythonで競プロをやる時にそこそこ使う書き方（itertools編） - Qiita](https://qiita.com/uni745e/items/9823ce5cd9c279a12d8a)

##### Examples

- [`examples/abc054-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc054-c.rs) (`Itertools::permutations`)
- [`examples/abc073-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc073-d.rs) (`Itertools::permutations`)
- [`examples/abc142-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc142-c.rs) (`Itertools::format`)
- [`examples/abc143-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc143-d.rs) (`Itertools::tuple_combinations`)
- [`examples/abc145-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc145-c.rs) (`Itertools::tuple_combinations`)
- [`examples/abc150-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc150-d.rs) (`Itertools::all_equal`)
- [`examples/abc151-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc151-d.rs) (`Itertools::concat`)
- [`examples/abc157-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-d.rs) (`Itertools::format`)
- [`examples/abc160-e.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc160-e.rs) (`Itertools::kmerge_by`)
- [`examples/abc162-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc162-c.rs) (`iproduct!`)
- [`examples/abc165-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc165-b.rs) (`iterate`)
- [`examples/abc165-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc165-c.rs) (`Itertools::combinations_with_replacement`)
- [`examples/abc166-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc166-b.rs) (`Itertools::unique`)
- [`examples/agc026-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc026-c.rs) (`Itertools::{collect_vec, partition_map}`)
- [`examples/apg4b-ex25.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apg4b-ex25.rs) (`Itertools::format`)
- [`examples/judge-update-202004-b.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-b.rs) (`Itertools::sorted_by_key`)
- [`examples/judge-update-202004-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-c.rs) (`iproduct!`, `Itertools::permutations`)
- [`examples/practice-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-naive.rs) (`Itertools::{concat, permutations}`)
- [`examples/practice-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-proconio.rs) (`Itertools::{concat, permutations}`)
- [`examples/practice-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-text-io.rs) (`Itertools::{concat, permutations}`)
- [`examples/practice-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-whiteread.rs) (`Itertools::{concat, permutations}`)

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
[itertools-crate-itertools-sorted]:                  https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.sorted
[itertools-crate-itertools-merge]:                   https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.merge
[itertools-crate-itertools-permutations]:            https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.permutations
[itertools-crate-itertools-combinations]:            https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.combinations
[itertools-crate-itertools-zip-longest]:             https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.zip_longest
[itertools-crate-more-itertools-ichunked]:           https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.ichunked
[itertools-crate-itertools-chunks]:                  https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.chunks
[itertools-crate-more-itertools-intersperse]:        https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.intersperse
[itertools-crate-itertools-intersperse]:             https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.intersperse
[itertools-crate-more-itertools-padded]:             https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.padded
[itertools-crate-itertools-pad-using]:               https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.pad_using
[itertools-crate-more-itertools-interleave]:         https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.interleave
[itertools-crate-more-itertools-interleave-longest]: https://more-itertools.readthedocs.io/en/stable/api.html#more_itertools.interleave_longest

[itertools-crate-itertools-join]:                    https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.join
[itertools-crate-itertools-format]:                  https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.format
[itertools-crate-itertools-all-equal]:               https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.all_equal
[itertools-crate-itertools-tuple-combinations]:      https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.tuple_combinations
[itertools-crate-itertools-iproduct]:                https://docs.rs/itertools/0.9/itertools/macro.iproduct.html
[itertools-crate-itertools-tuple-windows]:           https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.tuple_windows
[itertools-crate-itertools-interleave-shortest]:     https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.interleave_shortest
[itertools-crate-itertools-interleave]:              https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.interleave
[itertools-crate-itertools-set-from]:                https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.set_from
[itertools-crate-itertools-coalesce]:                https://docs.rs/itertools/0.9/itertools/trait.Itertools.html#method.coalesce

#### itertools-num

[![badge][itertools-num-crate-badge-v]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-docs]][itertools-num-crate-docs]
[![badge][itertools-num-crate-badge-l]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-d]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-stars]][itertools-num-crate-stars]
[![badge][itertools-num-crate-badge-open-issues]][itertools-num-crate-open-issues]

cumsumとlinspace

##### Version

v0.1.3

##### Details

一次元累積和のイテレータを生成する[`ItertoolsNum::cumsum`][itertools-num-crate-itertools-num-cumsum]と等間隔な浮動小数点数のイテレータを生成する [`linspace`][itertools-num-crate-linspace]の2つを提供します。
提供するのはこの2つのみです。
そして累積和やlinspaceは用意に手で書くことができます。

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

ただし`cumsum`の使い道は結構多いです。
オーソドックスに先頭に`0`を入れた上で`Vec`にして部分和を取るのに使っても良し、

```rust
use itertools_num::ItertoolsNum as _;

use std::iter;

static XS: &[u64] = &[0, 0, 1, 1, 2, 2, 2, 2, 4, 4, 5, 5, 6, 7, 8, 9];

let cumsum = iter::once(&0).chain(XS).cumsum().collect::<Vec<u64>>();
assert_eq!((5..=10).map(|i| XS[i]).sum::<u64>(), cumsum[11] - cumsum[5]);
```

そのままfor文に突っ込んでも良し、

```diff
-let mut sum = 0;
-for x in &xs {
-    sum += x;
+for sum in xs.iter().cumsum() {
     todo!();
 }
```

2次元累積和の構築や2次元いもす法の展開で使っても良しです。

```rust
// TODO: 何かの問題で使って`examples`に入れる

use itertools::Itertools as _;
use itertools_num::ItertoolsNum as _;

// https://imoz.jp/algorithms/imos_method.html

let mut imos = [[0; 7]; 7];

for &(i1, j1, i2, j2) in &[(0, 0, 3, 3), (2, 2, 5, 5), (3, 1, 4, 2)] {
    imos[i1][j1] += 1;
    imos[i1][j2 + 1] -= 1;
    imos[i2 + 1][j1] -= 1;
    imos[i2 + 1][j2 + 1] += 1;
}

let cumsum = imos
    .iter()
    .scan(vec![0; imos[0].len()], |prev, cur| {
        // ここで使う
        for (prev, sum) in prev.iter_mut().zip_eq(cur.iter().cumsum::<i32>()) {
            *prev += sum;
        }
        Some(prev.clone())
    })
    .collect::<Vec<_>>();

assert_eq!(
    cumsum,
    [
        [1, 1, 1, 1, 0, 0, 0],
        [1, 1, 1, 1, 0, 0, 0],
        [1, 1, 2, 2, 1, 1, 0],
        [1, 2, 3, 2, 1, 1, 0],
        [0, 1, 2, 1, 1, 1, 0],
        [0, 0, 1, 1, 1, 1, 0],
        [0, 0, 0, 0, 0, 0, 0],
    ],
);
```

##### Examples

- [`examples/abc122-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc122-c.rs)
- [`examples/abc154-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc154-d.rs)
- [`examples/agc023-a.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc023-a.rs)
- [`examples/judge-update-202004-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/judge-update-202004-c.rs)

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

#### maplit

[![badge][maplit-crate-badge-v]][maplit-crate-latest]
[![badge][maplit-crate-badge-docs]][maplit-crate-docs]
[![badge][maplit-crate-badge-l]][maplit-crate-latest]
[![badge][maplit-crate-badge-d]][maplit-crate-latest]
[![badge][maplit-crate-badge-stars]][maplit-crate-stars]
[![badge][maplit-crate-badge-open-issues]][maplit-crate-open-issues]

`BTreeMap`, `BTreeSet`, `HashMap`, `HashSet` を生成するためのマクロを提供します。

##### Version

v1.0.2

##### Details

`Vec` には `vec![a, b, c]` のようなマクロが提供されていますが、標準ライブラリでは `Vec` 以外のコレクションに対してそのようなマクロを提供していません。このクレートは `vec!` と同様に、各コレクションを簡単に生成するマクロとして `btreemap!`, `btreeset!`, `hashmap!`, `hashset!` を提供します。また、マクロに渡したキーや値を追加する前に指定の関数に通すようにするマクロ [`convert_args!`][maplit-crate-convert-args] も提供されます。このマクロを使うと、例えば `String` を要素にもつコレクションを生成するときに `&str` で初期値を与えるといったことができます。

```rust
// キーの部分で一々 `"a".to_string()` などとするのは面倒だが、
// 次のようにして一括で `String::from` を適用するようにできる。
let map2 = convert_args!(keys=String::from, hashmap!(
    "a" => 1,
    "c" => 2,
));
```

##### Examples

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

- [`examples/abc168-e.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc168-e.rs) (`hashmap!`)
- [`examples/agc023-a.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc023-a.rs) (`hashmap!`)
- [`examples/practice-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-naive.rs) (`hashset!`)
- [`examples/practice-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-proconio.rs) (`hashset!`)
- [`examples/practice-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-text-io.rs) (`hashset!`)
- [`examples/practice-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-whiteread.rs) (`hashset!`)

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

#### either

[![badge][either-crate-badge-v]][either-crate-latest]
[![badge][either-crate-badge-docs]][either-crate-docs]
[![badge][either-crate-badge-l]][either-crate-latest]
[![badge][either-crate-badge-d]][either-crate-latest]
[![badge][either-crate-badge-stars]][either-crate-stars]
[![badge][either-crate-badge-open-issues]][either-crate-open-issues]

汎用的に使える2バリアントの enum を提供します。

##### Version

v1.5.3

##### Details

Rust でさっと使える2バリアントの enum としては `Result<T, E>` がありますが、これはもともとエラー処理のための型なので、バリアントに `Ok` と `Err` という強い意味を持つ名前がつけられています。もちろん汎用的な enum として使えないことはありませんが、取りうる値に特に成功/失敗の関係がない場合、ミスリーディングにもなりえます。そういった事情もあり、特に意味のないバリアントとして `Left`, `Right` を持つような [`Either<L, R>`][either-crate-either] を提供します。

##### Examples

```diff
-enum Either<L, R> {
-    Left(L),
-    Right(R),
-}
+use either::Either;
```

- [`examples/agc026-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc026-c.rs)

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

[either-crate-either]:           https://docs.rs/either/1.5.3/either/enum.Either.html


[either-crate-rfc]: https://github.com/rust-lang/rfcs/issues/2414

#### im-rc

[![badge][im-rc-crate-badge-v]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-docs]][im-rc-crate-docs]
[![badge][im-rc-crate-badge-l]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-d]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-stars]][im-rc-crate-stars]
[![badge][im-rc-crate-badge-open-issues]][im-rc-crate-open-issues]

永続データ構造を提供します。

##### Version

v14.3.0

##### Details

永続データ構造とは、端的に言えば更新したときに更新前の状態を保存するデータ構造のことです。

標準ライブラリの[`HashMap`][im-rc-crate-std-collections-hash-map], [`HashSet`][im-rc-crate-std-collections-hash-set], [`BTreeMap`][im-rc-crate-std-collections-b-tree-map], [`BTreeSet`][im-rc-crate-std-collections-b-tree-set], [`Vec`][im-rc-crate-std-vec-vec] に対応する永続データ構造として、それぞれ [`HashMap`][im-rc-crate-im-rc-hash-map], [`HashSet`][im-rc-crate-im-rc-hash-set], [`OrdMap`][im-rc-crate-im-rc-ord-map], [`OrdSet`][im-rc-crate-im-rc-ord-set], [`Vector`][im-rc-crate-im-rc-vector]を提供します。

ただし`(&self, ..) -> Self`のシグネチャを持つメソッドは多くありません。
`mut`で宣言して`(&mut self, ..) -> _`の形で操作することになります。
これはREADMEにあるように(TODO)という方針だからです。

##### Examples

```diff
-let mut map = maplit::hashmap!();
-map.insert("foo", 42);
+let map = im::hashmap!();
+let map = map.update("foo", 42);
```

(TODO: `Vector`、すごい遅い気がする..)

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

#### fixedbitset

[![badge][fixedbitset-crate-badge-v]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-docs]][fixedbitset-crate-docs]
[![badge][fixedbitset-crate-badge-l]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-d]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-stars]][fixedbitset-crate-stars]
[![badge][fixedbitset-crate-badge-open-issues]][fixedbitset-crate-open-issues]

可変長の bitset を提供します。 (その1)

##### Version

v0.2.0

##### Details

[`FixedBitSet`][fixedbitset-crate-fixed-bit-set] を提供します。基本的な使い方などは `HashSet<usize>` と同様ですが、要素があるかないかをビットで管理する点が異なります。より省スペースで、高速な集合の演算が可能です。

TODO: `bit-vec`, `bitvec`との違い

##### Examples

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

- [`examples/apg4b-ex25.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apg4b-ex25.rs) (`FixedBitSet::{ones, set}`, `<FixedBitSet as FromIterator>` `&`, `|`, `^`)
- [`examples/sumitrust2019-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/sumitrust2019-c.rs) (`FixedBitSet::insert_range`)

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

#### bitset-fixed

[![badge][bitset-fixed-crate-badge-v]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-docs]][bitset-fixed-crate-docs]
[![badge][bitset-fixed-crate-badge-l]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-d]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-stars]][bitset-fixed-crate-stars]
[![badge][bitset-fixed-crate-badge-open-issues]][bitset-fixed-crate-open-issues]

可変長の bitset を提供します。 (その2)

##### Version

v0.1.0

##### Details

[`BitSet`][bitset-fixed-crate-bit-set]を提供します。

機能は`fixedbitset`のものと比べて控え目ですがこちらはビットシフトが可能です。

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

[bitset-fixed-crate-bit-set]:           https://docs.rs/bitset-fixed/0.1/bitset_fixed/struct.BitSet.html

##### Examples

```rust
use bitset_fixed::BitSet;

fn main() {
    let mut bitset = BitSet::new(64);

    bitset.set(0, true);
    bitset.set(1, true);
    bitset.set(2, true);
    assert_eq!(bitset.buffer(), &[0b111]);

    bitset <<= 1;
    assert_eq!(bitset.buffer(), &[0b1110]);

    bitset >>= 2;
    assert_eq!(bitset.buffer(), &[0b11]);

    bitset <<= 64;
    assert_eq!(bitset.buffer(), &[0b0]);
}
```

- [`examples/agc020-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc020-c.rs) (ビットシフト)

#### proconio

[![badge][proconio-crate-badge-v]][proconio-crate-latest]
[![badge][proconio-crate-badge-docs]][proconio-crate-docs]
[![badge][proconio-crate-badge-l]][proconio-crate-latest]
[![badge][proconio-crate-badge-d]][proconio-crate-latest]
[![badge][proconio-crate-badge-stars]][proconio-crate-stars]
[![badge][proconio-crate-badge-open-issues]][proconio-crate-open-issues]

標準入力ヘルパーその1です。また高速な標準出力を提供します。

##### Version

v0.3.6

##### Details

[practice contestのA問題](https://atcoder.jp/contests/practice/tasks/practice_1) ([ログイン不要版](https://atcoder.jp/contests/language-test-202001/tasks/practice_1))を解きたいとしましょう。
この問題においては`(a, b, c, s): (u32, u32, u32, String)`さえ得られれば`println!("{} {}", a + b + c, s);`として正答できます。

さて、Rustの標準入力についてGoogle検索等で適当に調べると

- `Stdin::read_line`で一行読むことができる。
- `str`は`str::split`, `str::split_whitespace`, `str::split_ascii_whtiespace`を使うことでスペースで分割できる。

ということがわかると思います。
これらを使って書いてみましょう。

```rust
use std::io;

fn main() {
    let line = getline();
    let mut split = line.split_ascii_whitespace();
    let a = split.next().unwrap().parse::<u32>().unwrap();

    let line = getline();
    let mut split = line.split_ascii_whitespace();
    let b = split.next().unwrap().parse::<u32>().unwrap();
    let c = split.next().unwrap().parse::<u32>().unwrap();

    let line = getline();
    let mut split = line.split_ascii_whitespace();
    let s = split.next().unwrap().parse::<String>().unwrap();

    println!("{} {}", a + b + c, s);
}

fn getline() -> String {
    let mut buf = "".to_owned();
    io::stdin().read_line(&mut buf).unwrap();
    buf
}
```

何だか冗長ですね。

ところでインタラクティブ問題でもない限り、一行一行ではなく一度に全体を読み込んでしまってもよいはずです。
`Read::read_to_string`で書き直してみましょう。

```rust
use std::io::{self, Read as _};

fn main() {
    let mut input = "".to_owned();
    io::stdin().read_to_string(&mut input).unwrap();
    let mut input = input.split_ascii_whitespace();

    let a = input.next().unwrap().parse::<u32>().unwrap();
    let b = input.next().unwrap().parse::<u32>().unwrap();
    let c = input.next().unwrap().parse::<u32>().unwrap();
    let s = input.next().unwrap().parse::<String>().unwrap();

    println!("{} {}", a + b + c, s);
}
```

まだ`_.next().unwrap().parse::<_>().unwrap()`という表現が何度も出て来てます。
これを切り出してみましょう。
`input`をキャプチャした[クロージャ](https://doc.rust-lang.org/book/ch13-01-closures.html#capturing-the-environment-with-closures)を使ってみます。

```rust
// error[E0282]: type annotations needed for the closure `fn() -> _`
let mut read = || input.next().unwrap().parse().unwrap();
```

はい。残念ながら現在のRustでも多相なクロージャは書けません。

しかしRustには[マクロ](https://doc.rust-lang.org/stable/reference/macros.html)があります。
マクロでは定義する場所から見える場合のみ外部のローカル変数を使うことができます。

```rust
macro_rules! read(($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap()));
```

この`read!`を使うとこのように最初のコードよりもずっとシンプルになりました。

```rust
use std::io::{self, Read as _};

fn main() {
    let mut input = "".to_owned();
    io::stdin().read_to_string(&mut input).unwrap();
    let mut input = input.split_ascii_whitespace();
    macro_rules! read(($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap()));

    let a = read!(u32);
    let b = read!(u32);
    let c = read!(u32);
    let s = read!(String);

    println!("{} {}", a + b + c, s);
}
```

なお、インタラクティブ問題で一行ずつ読まなければならない場合でもRust 1.42ならこのようにすれば良いです。

```rust
use std::io;

fn main() {
    let mut input = "".split_ascii_whitespace();
    let mut read = || loop {
        if let Some(word) = input.next() {
            break word;
        }
        input = {
            let mut input = "".to_owned();
            io::stdin().read_line(&mut input).unwrap();
            if input.is_empty() {
                panic!("reached EOF");
            }
            Box::leak(input.into_boxed_str()).split_ascii_whitespace()
        };
    };
    macro_rules! read(($ty:ty) => (read().parse::<$ty>().unwrap()));

    let a = read!(u32);
    let b = read!(u32);
    let c = read!(u32);
    let s = read!(String);

    println!("{} {}", a + b + c, s);
}
```

しかしシンプルになったと言ってもC++やJava, Pythonと比べればどうでしょうか?
C++には`std::cin`、Javaには`java.util.Scanner`、Pythonには`__builtin__.input`があります。
もっとコード量を減らしたくはならないでしょうか?

そこでrust-lang-jaとしては今回のアップデートにおいて`proconio`, `text_io`, `whiteread`の3つのクレートを提案しました。

これらを使った例を載せておきます。 (`-naive` は比較の為のクレートを使わない例です)

- [ABC057: B - Checkpoints](https://atcoder.jp/contests/abc057/tasks/abc057_b)
    - [`examples/abc057-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-naive.rs)
    - [`examples/abc057-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-proconio.rs)
    - [`examples/abc057-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-text-io.rs)
    - [`examples/abc057-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-whiteread.rs)
- [ABC118: B - Foods Loved by Everyone](https://atcoder.jp/contests/abc118/tasks/abc118_b)
    - [`examples/abc118-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-naive.rs)
    - [`examples/abc118-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-proconio.rs)
    - [`examples/abc118-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-text-io.rs)
    - [`examples/abc118-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-whiteread.rs)
- [ABC121: B - Can you solve this?](https://atcoder.jp/contests/abc121/tasks/abc121_b)
    - [`examples/abc121-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-naive.rs)
    - [`examples/abc121-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-proconio.rs)
    - [`examples/abc121-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-text-io.rs)
    - [`examples/abc121-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-whiteread.rs)
- [ABC157: E - Simple String Queries](https://atcoder.jp/contests/abc157/tasks/abc157_e)
    - [`examples/abc157-e-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-naive.rs)
    - [`examples/abc157-e-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-proconio.rs)
    - [`examples/abc157-e-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-text-io.rs)
    - [`examples/abc157-e-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc157-e-whiteread.rs)
- [APC001: C - Vacant Seat](https://atcoder.jp/contests/apc001/tasks/apc001_c)
    - [`examples/apc001-c-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apc001-c-naive.rs)
    - [`examples/apc001-c-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apc001-c-proconio.rs)
    - [`examples/apc001-c-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apc001-c-text-io.rs)
    - [`examples/apc001-c-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/apc001-c-whiteread.rs)
- [practice contest: A - Welcome to AtCoder](https://atcoder.jp/contests/practice/tasks/practice_1) （[ログイン不要版](https://atcoder.jp/contests/language-test-202001/tasks/practice_1)）
    - [`examples/practice-a-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-naive.rs)
    - [`examples/practice-a-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-proconio.rs)
    - [`examples/practice-a-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-text-io.rs)
    - [`examples/practice-a-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-whiteread.rs)
- [practice contest: B - Interactive Sorting](https://atcoder.jp/contests/practice/tasks/practice_2) （[ログイン不要版](https://atcoder.jp/contests/language-test-202001/tasks/practice_2)）
    - [`examples/practice-b-naive.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-naive.rs)
    - [`examples/practice-b-proconio.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-proconio.rs)
    - [`examples/practice-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-text-io.rs)
    - [`examples/practice-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-whiteread.rs)

前置きが長くなりましたが`proconio`の解説に入ります。

`proconio` は[tanakh さんのマクロ][proconio-crate-qiita-tanakh-read-macros]を参考にして改良されたマクロ [`input!`][proconio-crate-input] と、 `println!` を自動的に高速化するマクロ [`#[fastout]`][proconio-crate-fastout] を提供します。

~~なお、元となった tanakh さんのマクロは[現在Mit Licenseで公開されています][proconio-crate-tanakh-competitive-rs]。~~
[AtCoderバイナリ提出専用になったようで`input!`が消え、`pub use proconio::input`になってました](https://github.com/tanakh/competitive-rs/commit/380433a072ef007268750dcf3be4ec8f8813ea19#diff-a7dd294c4d03f040db2403cd577865d7)...
[消える直前のライブラリ版](https://github.com/tanakh/competitive-rs/blob/d5f51f01a6f85ddbebec4cfcb601746bee727181/src/lib.rs#L1-L92)はマーカーとして`bytes`が追加されているだけなので以下Qiita版の方を「オリジナル」と呼びます。

`proconio::input!` はオリジナルの `input!` に以下の機能を追加したものです。

- 入力を[行ごとに読む][proconio-crate-line-source]のか [EOF まで一度に読む][proconio-crate-once-source]のかを選べます。

    [デフォルトでは、デバッグビルド時はデバッグに便利な行ごとのモード、リリースビルド時にはより高速な一気読みのモードを利用します][proconio-crate-auto]。
    また行ごとのモードでも記事にあるような重大なオーバーヘッドはありません。

- 同じプログラムで2回以上使えます。

    `proconio::input!`のデフォルトの[source](https://docs.rs/proconio/0.3.6/proconio/source/index.html)は`lazy_static`で宣言されていて、読み込んだ標準入力の内容をしっかりと保存しています。

    一回の`input!`で読むことが難しい入力にも対処できます。

    ```rust
    use proconio::input;

    input!(q: usize);
    for _ in 0..q {
        input!(kind: u32);
        match kind {
            1 => {
                input!(xs: [i64]);
                todo!();
            }
            2 => {
                input!(i: usize);
                todo!();
            }
            _ => unreachable!(),
        }
    }
    ```

- 読む入力を `str` や `File` に替えることができます。

    テストを言語に組み込みの `#[test]` を使って行う場合、標準入力ではなくファイルや文字列リテラルから読み込みたい場合があるかもしれません。そのような場合に備え、読み込み元を変更することができます。

    ```rust
    use proconio::{input, source::once::OnceSource};

    input! {
        from OnceSource::from("42"),
        k: u32,
    }
    assert_eq!(k, 42);
    ```

- 変数に `mut` を付けられます。また使わない値を`_`でスキップできます。

    `$(mut)? $tt`に該当するパターンで変数を取れます。

    ```rust
    use proconio::{input, source::once::OnceSource};

    input! {
        from OnceSource::from("57 42"),
        _: u32,
        mut k: u32,
    }
    assert_eq!(k, 42);
    k -= 1;
    assert_eq!(k, 41);
    ```

- `n: usize, xs: [T; n]`を`xs: [T]`と書けます。

    入れ子にしたときに役立ちます。
    例えば[ABC166-B](https://atcoder.jp/contests/abc166/tasks/abc166_b)の入力はこのように取れます。

    ```rust
    use proconio::{input, marker::Usize1};

    input! {
        n: usize,
        ass: [[Usize1]],
    }
    ```

- [`Readable`][proconio-crate-readable] というトレイトで読み込み方をカスタマイズできます。

    `proconio` では値の読み方を `Readable` というトレイトを通して制御します。これを用いると読み方を特別に定義するマーカーを作ることができます。たとえば文字列を `Vec<u8>` として受けとる `Bytes`, `Vec<char>` として受けとる `Chars`, 整数値を `-1` して読み込む `Usize1`, `Isize1` が用意されています。

    ```rust
    use proconio::{input, marker::Usize1, source::once::OnceSource};

    input! {
        from OnceSource::from("3\n2 1 2"),
        g: [Usize1],
    }
    assert_eq!(g, &[1, 0, 1]);
    ```

また `#[fastout]` は、標準出力を [Rustで高速な標準出力 - κeenのHappy Hacκing Blog][proconio-crate-rustdekousokunahyoujunshutsuryoku] で紹介されている方法で自動的に高速化します。

Rustでは`std::println!`で10^5個程度の要素を出力しようとすると150 msくらいかかることがあります。
これは致命的ではないものの気分が良いものではないのでこのようなときは`println!`を使わず、`BufWriter`と`writeln!`を使ってまとめて書き込むということがなされます。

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
        macro_rules! println(($($tt:tt)*) => (writeln!(stdout, $($tt)*).unwrap()));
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

このような変更を自動的に行うのが `#[fastout]` です。
関数内の`print!`と`println!`を発見して置き換えます。

```rust
#[proconio::fastout]
fn main() {
    let ans: Vec<i64> = unimplemented!();

    for ans in ans {
        println!("{}", ans);
    }
}
```

##### Known issues

[statiolake/proconio-rs#8](https://github.com/statiolake/proconio-rs/issues/8)

現行のAtCoderでの`#[proconio::fastout]`はmatch armの`println!`を置き換えません。
**これを踏んだ場合、標準出力の順番が変わります。**

[気づいたあとすぐに修正した](https://github.com/statiolake/proconio-rs/pull/9)のですが、アップデートにギリギリ間に合いませんでした。(2020-04-01)

最新の`proconio`では、新たに`print!`と`println!`をシャドーイングする形で定義して元のブロックをそのまま包み込みます。(`fastout`実装当時のstableのRustでは不可能でした)

##### Examples

- [`examples`](https://github.com/rust-lang-ja/atcoder-rust-base/tree/ja-all-enabled/examples)の大半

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

#### text\_io

[![badge][text-io-crate-badge-v]][text-io-crate-latest]
[![badge][text-io-crate-badge-docs]][text-io-crate-docs]
[![badge][text-io-crate-badge-l]][text-io-crate-latest]
[![badge][text-io-crate-badge-d]][text-io-crate-latest]
[![badge][text-io-crate-badge-stars]][text-io-crate-stars]
[![badge][text-io-crate-badge-open-issues]][text-io-crate-open-issues]

標準入力ヘルパーその2です。

##### Version

v0.1.8

##### Details

[`read!`][text-io-crate-read]マクロを提供します。

`read!()` とするだけで空白区切りの値を1つずつ読むことができます。 [`FromStr`][text-io-crate-from-str] を実装している型を読むことができます。競技プログラミングではあまり使う機会はないかもしれませんが、C言語の `scanf` のように、もう少し柔軟に使うこともできます。

1つずつしか読めないので[`proconio`](#proconio)や[`whiteread`](#whiteread)のように複数の値を`Vec<_>`で取るといったことは苦手です。

また、`read!()` (引数無し)は`read!("{}")`のエイリアスであり特殊化は行なわれておらずその仕組み上あまり高速ではありません。
[Rustの競プロ向け入力関数やマクロを高速化できるかやってみた][text-io-crate-tatsuya6502s-qiita-article]という記事と同様の方法で性能評価すると以下のようになります。

| プログラム        | 内容                                                      | 所要時間(秒) |
|-------------------|-----------------------------------------------------------|-------------:|
| main1a            | (記事本編) `read()` 関数                                  |        7.751 |
| main1b            | (記事本編) 改良版 `reads()`, `readl()` メソッド           |        2.308 |
| main1b 改         | (記事本編) `main1b` で `str::from_utf8_unchecked()`を使用 |        1.953 |
| main2a            | (記事本編) `get!()` マクロ                                |        2.550 |
| main2b            | (記事本編) 改良版 `get!()` マクロ                         |        2.127 |
| main3a            | (コメント欄) `InputScanner<R: BufRead>`                   |        1.895 |
| main3b            | (コメント欄) `InputScanOnce`                              |        1.658 |
| tanakh-input-once | @tanakh氏のオリジナルの `input!` (EOFまで一度に)          |        2.021 |
| tanakh-input-line | @tanakh氏のオリジナルの `input!` (行ごと)                 |        5.996 |
| proconio          | `proconio` クレート                                       |        2.039 |
| text-io           | `text_io` クレート                                        |       14.544 |
| whiteread         | `whiteread` クレート                                      |        2.523 |
| iostream          | C++ (g++ 9.2.0 with `-std=c++17 -O2`) の `iostream`       |        3.791 |
| cstdio            | C++ (g++ 9.2.0 with `-std=c++17 -O2`) の `cstdio`         |        3.223 |

##### Examples

- [`examples/abc057-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-text-io.rs)
- [`examples/abc118-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-text-io.rs)
- [`examples/abc121-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-text-io.rs)
- [`examples/practice-a-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-text-io.rs)
- [`examples/practice-b-text-io.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-text-io.rs)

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

#### whiteread

[![badge][whiteread-crate-badge-v]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-docs]][whiteread-crate-docs]
[![badge][whiteread-crate-badge-l]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-d]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-stars]][whiteread-crate-stars]
[![badge][whiteread-crate-badge-open-issues]][whiteread-crate-open-issues]

標準入力ヘルパーその3です。

##### Version

v0.5.0

##### Details

`std::cin` の使い勝手を再現したようです。

3つの標準入力ヘルパーのうち唯一`' '`と`'\n'`を区別することができます。

##### Examples

- [`examples/abc057-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc057-b-whiteread.rs)
- [`examples/abc118-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc118-b-whiteread.rs)
- [`examples/abc121-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc121-b-whiteread.rs)
- [`examples/practice-a-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-a-whiteread.rs)
- [`examples/practice-b-whiteread.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/practice-b-whiteread.rs)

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

#### rustc-hash

[![badge][rustc-hash-crate-badge-v]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-docs]][rustc-hash-crate-docs]
[![badge][rustc-hash-crate-badge-l]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-d]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-stars]][rustc-hash-crate-stars]
[![badge][rustc-hash-crate-badge-open-issues]][rustc-hash-crate-open-issues]

高速なハッシュ関数を提供します。

##### Version

v1.1.0

##### Details

Rust コンパイラの `rustc` や Firefox でも使われているハッシュ関数です。かなり高速なようです。（[hatooさんのツイート][rustc-hash-crate-twitter-rustc-hash-perf]）

`nightly-2020-02-17` でのベンチマーク結果は以下のようになりました。

```console
$ cargo +nightly bench 2>/dev/null

running 12 tests
test bench_default_hasher         ... bench:   1,208,041 ns/iter (+/- 47,247)
test bench_default_hasher_80bytes ... bench:   5,107,028 ns/iter (+/- 68,891)
test bench_default_hasher_hashset ... bench:   5,037,694 ns/iter (+/- 62,134)
test bench_fnv                    ... bench:     916,753 ns/iter (+/- 2,426)
test bench_fnv_80bytes            ... bench:   9,170,034 ns/iter (+/- 37,260)
test bench_fnv_hashset            ... bench:   3,954,849 ns/iter (+/- 103,217)
test bench_metrohash              ... bench:     785,097 ns/iter (+/- 79,548)
test bench_metrohash_80bytes      ... bench:   4,094,272 ns/iter (+/- 84,689)
test bench_metrohash_hashset      ... bench:   3,898,019 ns/iter (+/- 141,702)
test bench_rustc_hash             ... bench:       8,556 ns/iter (+/- 35)
test bench_rustc_hash_80bytes     ... bench:   1,375,398 ns/iter (+/- 10,474)
test bench_rustc_hash_hashset     ... bench:   2,558,677 ns/iter (+/- 56,769)

test result: ok. 0 passed; 0 failed; 0 ignored; 12 measured; 0 filtered out

```

##### Examples

```diff
-use std::collections::HashMap;
+use rustc_hash::FxHashMap;

-let mut map = HashMap::new();
+let mut map = FxHashMap::default();
```

- [`examples/agc026-c.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/agc026-c.rs)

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

#### smallvec

[![badge][smallvec-crate-badge-v]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-docs]][smallvec-crate-docs]
[![badge][smallvec-crate-badge-l]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-d]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-stars]][smallvec-crate-stars]
[![badge][smallvec-crate-badge-open-issues]][smallvec-crate-open-issues]

ある長さになるまで要素を「<ruby>直に<rt>inline</rt></ruby>」持ち、超えた場合ヒープアロケーションに切り替える可変長配列です。

##### Version

v1.2.0

##### Details

一般にヒープアロケーションは低速なので、可変長が必要でも大半は要素数 1 か 2 、という場合に `Vec` を使うよりも高速になることが期待できます。C++ の [`boost::container::small_vector`][smallvec-crate-boost-small-vector] に相当します。

##### Examples

```diff
+use smallvec::SmallVec;
+
 use std::iter;

 let probably_single_values = (0..100)
     .map(|i| generate_values(i).collect())
-    .collect::<Vec<Vec<_>>>();
+    .collect::<Vec<SmallVec<[_; 1]>>>();
```

- [`examples/abc151-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/abc151-d.rs) (迷路の各マスの遷移先は高々4つ)
- [`examples/panasonic2020-d.rs`](https://github.com/rust-lang-ja/atcoder-rust-base/blob/ja-all-enabled/examples/panasonic2020-d.rs) (大きさが高々10のASCII文字列)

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
