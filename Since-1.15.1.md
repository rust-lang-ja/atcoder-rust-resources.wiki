# Rust 1.15.1 → Rust 1.42.0で追加された機能

## はじめに

### リンク集

Rustについて何かを調べたいときはまずはこちらから:

- [Rust Documentation](https://doc.rust-lang.org/stable/)
    - [The Rust Programming Language](https://doc.rust-lang.org/book/)
    - [The Standard Library](https://doc.rust-lang.org/stable/std/) (<https://std.rs>または<https://std.rs/検索したいアイテム>で飛べます)
    - [The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/)
    - [The Rustc Book](https://doc.rust-lang.org/stable/rustc/)
    - [The Cargo Book](https://doc.rust-lang.org/stable/cargo/)
    - [The Reference](https://doc.rust-lang.org/stable/reference/)
    - [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [`RELEASES.md` - @rust-lang/rust](https://github.com/rust-lang/rust/blob/master/RELEASES.md)

### 現在の各プラットフォームで使えるRust

`fn main() { let dyn = 42; }`や`fn main() { let _ = matches!(1, 1); }`等のコードを提出することでversionとeditionを割り出しています。

| プラットフォーム                   | バイナリ提出                                                   | `version`    | `edition`  | `opt-level` | `target_arch` | 外部クレート | これら(←)の情報が載っているページ                                                                                          | 調べた日   |
| :--------------------------------- | :------------------------------------------------------------- | :----------- | :--------- | :---------- | :------------ | :------------| :------------------------------------------------------------------------------------------------------------------------- | :--------- |
| AIZU ONLINE JUDGE                  | ?                                                              | **`1.17.0`** | **`2015`** | ?           | `x86_64`      | 0個          | [あり](http://judge.u-aizu.ac.jp/onlinejudge/status_note.jsp?tab=2)                                                        | 2020-06-27 |
| AtCoder                            | [容認?](https://twitter.com/tanakh/status/1218970721411461121) | `1.42.0`     | `2018`     | `3`         | `x86_64`      | 39個         | [あり](https://atcoder.jp/contests/language-test-202001)                                                                   | 2020-06-03 |
| Codeforces                         | 不可                                                           | `1.42.0`     | `2018`     | ?           | **`x86`**     | 0個          | なし                                                                                                                       | 2020-06-03 |
| CodinGame                          | ?                                                              | `1.38.0`     | `2018`     | ?           | `x86_64`      | 6個          | [あり](https://www.codingame.com/faq)                                                                                      | 2020-06-03 |
| Library-Checker                    | ?                                                              | `1.41.0`     | **`2015`** | `2`         | `x86_64`      | 0個          | [あり](https://github.com/yosupo06/library-checker-judge/blob/b1ba4f8eadcb727902280bd5b16018fc5eac91a8/api/langs.toml#L24) | 2020-06-03 |
| yukicoder                          | 無理 ([64KiB制限](https://yukicoder.me/help))                  | `1.44.1`     | **`2015`** | `2`         | `x86_64`      | 0個          | [あり](https://yukicoder.me/help/environments)                                                                             | 2020-07-01 |
| TODO: HackerRank, CS Academyその他 |                                                                |              |            |             |               |              |                                                                                                                            |            |

#### 2015 editionであることによる不利益

TODO

- 1.36以降なら2015でもNLLが使える
- モジュールシステムの違いで2018を前提にしたライブラリが持ち込めない可能性がある
    - 少なくとも`uniform_path`は使えない

#### 以上の情報を割り出す方法

- `version`

    このページにある機能を使ってみる。

    ```rust
    fn main() {
        matches!((), ()); // 1.42で追加
    }
    ```

- `edition`

    2018 editionのみ強キーワードである単語がいくつかあるので、それを使う。

    ```rust
    fn main() {
        // 2018 editionでは`dyn`は強キーワードであるため、コンパイルエラー
        let dyn = 42;
    }
    ```

- `opt-level`

    コードの実行だけで割り出すのは多分辛い。
    コンパイルオプションがそのまま公開されているならそれを読む。

    少なくとも`2`はあると思われる。

- `target_arch`

    [`cfg` attribute](https://doc.rust-lang.org/reference/conditional-compilation.html)を使う。

    ```rust
    // 違う場合は`main`が消滅し、コンパイルエラー
    #[cfg(target_arch = "期待するtarget_arch")]
    fn main() {}
    ```

    単に`usize`のサイズを調べる場合は

    ```rust
    use std::mem;

    fn main() {
        // `size_of::<usize>()`が8より大きくても小さくてもコンパイルエラー
        const _: () = [()][mem::size_of::<usize>() - 8];

        // バージョンが古い場合:
        //if mem::size_of::<usize>() != 8 {
        //    panic!();
        //}
    }
    ```

### この記事で紹介しない機能

TODO

- `unsafe`なもの (`unchecked_`系とか`Pin`とか)
- `std::sync`
- `Result`絡み
- 非ASCII文字列の取り扱いに関わるもの
- 実装の置き換えによるパフォーマンス向上(キリが無いので)。ただし遅くて有名だった`Hash{Set, Map}`とかには触れる
- `std`のみを使っていれば関係の無い機能
- 1.15.1より後に安定化されたアイテムに追加された機能、または1.15.1より後に安定化された機能自体の更新(可能な限りまとめる)

## 言語仕様

### `struct`の初期化とパターンマッチで`Self`が使えるようになった (`more_struct_aliases`, `self_struct_ctor`)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)
![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

- [Stabilize Self and associated types in struct expressions and patterns #39282](https://github.com/rust-lang/rust/pull/39282)
- [Stabilize self\_struct\_ctor feature. #56365](https://github.com/rust-lang/rust/pull/56365/)

`enum`についても[下記](#enumのバリアントをtype-aliasで参照できるようになった-type_alias_enum_variants)で紹介する`type_alias_enum_variants`で可能になります。

```diff
 struct Foo {
     param: i32,
 }

 impl Foo {
     fn new(param: i32) -> Self {
-        Foo { param }
+        Self { param }
     }

     fn perform(self) {
         match self {
-            Foo { .. } => {}
+            Self { .. } => {}
         }
     }
 }
```

```diff
 pub struct Foo(i32);

 impl Foo {
     pub fn new(val: i32) -> Self {
-        Foo(val)
+        Self(val)
     }

     pub fn perform(self) {
         match self {
-            Foo(_) => {}
+            Self(_) => {}
         }
     }
 }
```

### [`struct`の初期化の際、`param: param`を`param`と書けるようになった](https://github.com/rust-lang/rfcs/pull/1682)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

```diff
 let param = 42;
-let _ = Struct { param: param };
+let _ = Struct { param };

 struct Struct {
     param: i32,
 }
```

- [3.8.1. Field init shorthand - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/data-types/field-init-shorthand.html)
- [`clippy::redundant_field_names`](https://rust-lang.github.io/rust-clippy/rust-1.42.0/index.html#redundant_field_names)

### 型の定義や`impl`内で`Self`が使えるようになった (`allow_self_in_where_clauses`, `self_in_typedefs`)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)
![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)
![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

```rust
struct Foo;

impl AsRef<Self> for Foo {
    fn as_ref(&self) -> &Foo {
        self
    }
}
```

```rust
use std::any::Any;

enum Cell<T>
where
    Self: Any,
{
    Nil,
    Cons(T, Box<Self>),
}
```

### [`static`と`const`内の`&'static T`を`&T`と省略できるようになった (`static_in_const`)](https://github.com/rust-lang/rust/pull/39265)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

```diff
-static S: &'static str = "foo";
+static S: &str = "foo";
```
- [3.7.6. Simpler lifetimes in static and const - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/simpler-lifetimes-in-static-and-const.html)
- [`clippy::redundant_static_lifetimes`](https://rust-lang.github.io/rust-clippy/rust-1.42.0/index.html#redundant_static_lifetimes)

### [indexing expressionの`[]`に渡した値が通常の関数のように自動で型強制されるようになった](https://github.com/rust-lang/rust/pull/40166)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

型境界に[`Borrow`](https://doc.rust-lang.org/1.42.0/std/borrow/trait.Borrow.html)が使われている`HashMap`や`BTreeMap`等にはあまり影響がありませんが、自分で実装した型に`impl Index<&'_ str> for ..`のように書いた場合に自動的に`&String`も受け取れるようになります。

```diff
 use std::collections::HashMap;
 use std::ops::Index;

 let counter: ByteStringCounter = unimplemented!();
 let s: Vec<u8> = unimplemented!();

-let _: usize = counter[&s[..]];
+let _: usize = counter[&s];

 struct ByteStringCounter(HashMap<Vec<u8>, usize>);

 impl Index<&'_ [u8]> for ByteStringCounter {
     type Output = usize;

     fn index(&self, index: &'_ [u8]) -> &usize {
         self.0.get(index).unwrap_or(&0)
     }
 }
```

[10.7. Type coercions - The Rust Reference](https://doc.rust-lang.org/stable/reference/type-coercions.html)

### [`static`変数が他の変数の参照を持てるようになった (`static_recursion`)](https://github.com/rust-lang/rust/pull/40027)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

```rust
static FOO: Foo<'_> = Foo { text: TEXT };
static TEXT: &str = "text";

struct Foo<'a> {
    text: &'a str,
}
```

### [pub(restricted) (`pub_restricted`)](https://github.com/rust-lang/rust/pull/40556)

![Minimum Rust Version: 1.18](https://img.shields.io/badge/Minimum%20Rust%20Version-1.18-brightgreen)

`pub`のかわりに`pub(crate)`や`pub(super)`、`pub(in a::b::c)`と書けるようになります。

ただしcrate rootから到達できる`pub`なアイテムは[`dead-code`](https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#dead-code)のwarningが発生しないという利点があるので、この機能の出番はあまり無いかもしれません。

```rust
pub(crate) fn hello() {
    println!("Hello!");
}
```

- [3.2.3. More visibility modifiers - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/module-system/more-visibility-modifiers.html)
- [6.16. Visibility and Privacy - The Rust Reference](https://doc.rust-lang.org/stable/reference/visibility-and-privacy.html)

### [[breaking-change] `ty`が`A + B`のような型を受け付けるようになった](https://github.com/rust-lang/rust/pull/40043)

![Minimum Rust Version: 1.18](https://img.shields.io/badge/Minimum%20Rust%20Version-1.18-brightgreen)

TODO: どうbreakingか

```rust
macro_rules! foo {
    ($ty:ty) => {};
}

foo!(A + B + ?Sized);
```

### [tuple structの初期化として`S(a, b, ..)`のかわりに`S { 0: a, 1: b, .. }`が使えるようになった (`clarified_adt_kinds`)](https://github.com/rust-lang/rust/pull/41145)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

マクロで使えるかもしれません。

```rust
let point = Point2(1.0, 2.0);
let point = Point2 { 0: 1.0, 1: 2.0 };

struct Point2(f64, f64);
```

### [`loop`で値付き`break`が可能になった (`loop_break_value`)](https://github.com/rust-lang/rust/pull/42016)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

こうしていたのが、

```rust
let outcome;
loop {
    do_something();
    if p() {
        outcome = 42;
        break;
    }
}
```

こうできるようになります。

```rust
let outcome = loop {
    do_something();
    if p() {
        break 42;
    }
};
```

ラベル付きでも可能です。

```rust
#[allow(clippy::never_loop)]
let _ = 'label: loop {
    loop {
        break 'label 42;
    }
};
```

- [3.4.1. `loop`s can break with a value - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/control-flow/loops-can-break-with-a-value.html)
- [`break` and loop values - 8.2.14. Loop expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions/loop-expr.html#break-and-loop-values)

### [キャプチャを行なわないクロージャを、`fn`に型強制できるようになった(`closure_to_fn_coercion`)](https://github.com/rust-lang/rust/pull/42162)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

`impl FnMut(..) -> _`等ではなく`fn`を扱いたい場合(キャプチャを行なわずかつ実行時に実装が選ばれる等)、それらを名前を付けずに簡潔に書くことができます。

```rust
let p: bool = unimplemented!();

let _: fn(_) -> _ = if p {
    |x: u32| -> _ { x + 1 }
} else {
    |x: u32| -> _ { 2 * x }
};
```

ただ自動で`fn`になるという訳ではないので、明示的に型強制する必要があります。

[10.7. Type coercions - The Rust Reference](https://doc.rust-lang.org/stable/reference/type-coercions.html)

### [Associated constants](https://github.com/rust-lang/rust/pull/42809)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

[Associated Item](https://doc.rust-lang.org/stable/reference/items/associated-items.html)として`const`が追加できるようになりました。

```diff
 trait ConstValue {
     type Value: Copy;
-    fn value() -> Self::Value;
+    const VALUE: Self::Value;
 }
```

- [3.5.4. Associated constants - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/trait-system/associated-constants.html)
- [Associated Constants - 6.15. Associated Items - The Rust Reference](https://doc.rust-lang.org/stable/reference/items/associated-items.html#associated-constants)

### [一部のrvalueのstatic参照を取れるようになった (`rvalue_static_promotion`)](https://github.com/rust-lang/rust/pull/43838)

![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)

TODO: ちゃんと解説

```rust
let _: &'static i32 = &0;
```

```rust
let _: &'static Foo = &Foo;

struct Foo;

// `Drop`を実装すると駄目
//impl Drop for Foo {
//    fn drop(&mut self) {}
//}
```

```diff
 use std::{borrow::Borrow, collections::HashMap, hash::Hash, ops::Index};

 struct Counter<T>(HashMap<T, usize>);

 impl<T, Q> Index<&'_ Q> for Counter<T>
 where
     T: Eq + Hash + Borrow<Q>,
     Q: Eq + Hash,
 {
     type Output = usize;

     fn index(&self, key: &Q) -> &usize {
-        static ZERO: usize = 0;
-        self.0.get(key).unwrap_or(&ZERO)
+        self.0.get(key).unwrap_or(&0)
     }
 }
```

- [Announcing Rust 1.21 - Rust Blog](https://blog.rust-lang.org/2017/10/12/Rust-1.21.html)
- [Temporary lifetimes - 8.2. Expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions.html#temporary-lifetimes)

### [マクロの`path`が受理する範囲が広くなった](https://github.com/rust-lang/rust/pull/43540)

![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)

turbofish付きのpathを受理するようになりました。

```rust
macro_rules! pass_path {
    ($_path:path) => {};
}

pass_path!(Vec::<i32>::new);
```

[2.7. Paths - The Rust Reference](https://doc.rust-lang.org/stable/reference/paths.html#paths-in-types)

### [組み込み数値型で`T op= &T`ができるようになった](https://github.com/rust-lang/rust/pull/44287)

![Minimum Rust Version: 1.22](https://img.shields.io/badge/Minimum%20Rust%20Version-1.22-brightgreen)

例えば`i32`は`Add<&'_ i32>`を実装していて、`1 + &1`のような書き方ができます。
イテレータのメソッドチェーンから`&{integer}`が出て来ることはよくありますが、`*`でdereferenceしなくても参照のまま四則演算の演算子を適用することができます。

```rust
let _: i32 = 1 + &1; // `<i32 as Add<&'_ i32>>::add`
let _: i32 = &1 + 1; // `<&'_ i32 as Add<i32>>::add`
```

しかし1.21まで整数型は`AddAssign<&'_ Self>`等を実装していませんでした。
1.22からは[`std::num::Wrapping`](https://doc.rust-lang.org/1.42.0/std/num/struct.Wrapping.html)を含めて`&'_ Self`に対しても複合代入演算子が適用できるようになります。

```diff
 for x in &xs {
-    acc += *x;
+    acc += x;
 }
```

### [`Drop`を実装した型を`const`や`static`で持てるようになった (`drop_types_in_const`)](https://github.com/rust-lang/rust/pull/44456)

![Minimum Rust Version: 1.22](https://img.shields.io/badge/Minimum%20Rust%20Version-1.22-brightgreen)

```rust
const FOO: Foo = Foo;

struct Foo;

impl Drop for Foo {
    fn drop(&mut self) {}
}
```

### [二項演算子の左辺がサブタイプされるようになった](https://github.com/rust-lang/rust/issues/45425)

![Minimum Rust Version: 1.23](https://img.shields.io/badge/Minimum%20Rust%20Version-1.23-brightgreen)

以下の問題が修正されました。

[Binary operator LHS type is fixed instead of being subtyped #45425](https://github.com/rust-lang/rust/issues/45425)

### [`use`で`{}`をネストできるようになった (`use_nested_groups`)](https://github.com/rust-lang/rust/pull/47948)

![Minimum Rust Version: 1.25](https://img.shields.io/badge/Minimum%20Rust%20Version-1.25-brightgreen)

このように`use`文を書けるようになります。

```rust
// rustfmtはこの量でも縦に引き伸ばす
use std::{
    collections::BinaryHeap,
    io::{self, Read as _},
};
```

ただ見た目はスッキリしますが書きやすいという訳ではないので、ライブラリをゆっくり書くときにこの書き方をすると良いでしょう。

[3.2.4. Nested imports with `use` - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/module-system/nested-imports-with-use.html)

### [`match`アームの最初に`|`を置けるようになった (`match_beginning_vert`)](https://github.com/rust-lang/rust/pull/47947)

![Minimum Rust Version: 1.25](https://img.shields.io/badge/Minimum%20Rust%20Version-1.25-brightgreen)

普通に書いた場合Rustfmtにより即座に消されますが、マクロで`match`アームを生成する場合役に立つかもしれません。

```rust
let dir: Direction = unimplemented!();

#[rustfmt::skip]
match dir {
    | Direction::Left
    | Direction::Right => println!("horizontal"),
    | Direction::Down
    | Direction::Up => println!("vertical"),
};

enum Direction {
    Left,
    Right,
    Down,
    Up,
}
```

### [`..=` (`inclusive_range`, `inclusive_range_syntax`, `dotdoteq_in_patterns`)](https://github.com/rust-lang/rust/pull/47813)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

<code>std::ops::\{[RangeInclusive](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeInclusive.html), [RangeToInclusive](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeToInclusive.html)\}</code>とそれらのコンストラクタ`..=`が追加されました。

この2つは右側がinclusiveな`Range`, `RangeTo`です。
これで`l..r + 1`とする必要はなくなります。

```diff
-for i in l..r + 1 {
+for i in l..=r {
```

```diff
-perform(&xs[..n + 1]);
+perform(&xs[..=n]);
```

またパターンマッチの`...`は非推奨になり、`..=`を使うようになりました。

```diff
 match x {
-    1...10 => f(x),
+    1..=10 => f(x),
     _ => {}
 }
```

- [3.8.2. `..=` for inclusive ranges - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/data-types/inclusive-ranges.html)
- [8.2.15. Range expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions/range-expr.html)
- [Range patterns - 9. Patterns - The Rust Reference](https://doc.rust-lang.org/stable/reference/patterns.html#range-patterns)

### [`impl Trait`](https://github.com/rust-lang/rust/pull/49255)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

TODO

1. 関数の引数のimpl trait
2. 関数の返り値のimpl trait

1.は関数の型引数指定のシンタックスシュガーです。

この`impl Trait`は匿名の型引数になります。

```diff
-fn foo<P: FnMut(i64) -> bool>(mut p: P) {
+fn foo(mut p: impl FnMut(i64) -> bool) {
     todo!();
 }
```

ただし`<>`内の方に書いたものを含め、turbofishによる型の指定ができなくなります。
特に明示的に書いた型引数が返り値に出現する場合等は避けたほうが良いでしょう。

2.はTODO

```rust
use std::{
    iter::{self, FromIterator},
    ops::{Index, IndexMut},
};

/// Counts ASCII characters.
///
/// # Examples
///
/// ```rust
/// use my_competitive_library::counter::AsciiCounter;
///
/// let counter = AsciiCounter::from_bytes("aaabbbccc");
///
/// assert_eq!(counter.elements().collect::<Vec<_>>(), b"aaabbbccc");
/// ```
pub struct AsciiCounter(Box<[usize; 256]>);

impl AsciiCounter {
    pub fn new() -> Self {
        Self(Box::new([0; 256]))
    }

    pub fn from_bytes(bytes: impl AsRef<[u8]>) -> Self {
        bytes.as_ref().iter().copied().collect()
    }

    pub fn elements<'a>(&'a self) -> impl Iterator<Item = u8> + 'a {
        (0u8..=127).flat_map(move |c| iter::repeat(c).take(self[c]))
    }
}

#[rustfmt::skip] impl Default for AsciiCounter { fn default() -> Self { Self::new() } }

#[rustfmt::skip] impl FromIterator<u8> for AsciiCounter { fn from_iter<I: IntoIterator<Item = u8>>(iter: I) -> Self { let mut this = Self::new(); for ch in iter { this[ch] += 1; } this } }

#[rustfmt::skip] impl Index<u8> for AsciiCounter { type Output = usize; fn index(&self, ch: u8) -> &usize { &self.0[usize::from(ch)] } }

#[rustfmt::skip] impl IndexMut<u8> for AsciiCounter { fn index_mut(&mut self, ch: u8) -> &mut usize { &mut self.0[usize::from(ch)] } }
```

- [安定化間近！Rustのimpl Traitを今こそ理解する - 簡潔なQ](https://qnighy.hatenablog.com/entry/2018/01/28/220000)
- [3.5.1. `impl Trait` for returning complex types with ease - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/trait-system/impl-trait-for-returning-complex-types-with-ease.html)
- [10.1.16. Impl trait type - The Rust Reference](https://doc.rust-lang.org/stable/reference/types/impl-trait.html)

### [パターンマッチにおいて自動でdereferenceがかかるようになった (`match_default_bindings`)](https://github.com/rust-lang/rust/pull/49394)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

TODO

```rust
let x: &Option<i32> = unimplemented!();

if let Some(x) = x {
    let _: &i32 = x;
}
```

- [その式、値ですか？場所ですか？ - Speaker Deck](https://speakerdeck.com/qnighy/sofalseshi-zhi-desuka-chang-suo-desuka)
- [3.7.2. Default match bindings - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/default-match-bindings.html)
- [Place Expressions and Value Expressions - 8.2. Expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions.html#place-expressions-and-value-expressions)
- [8.2.17. `match` expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions/match-expr.html)

### [128-bit整数型](https://github.com/rust-lang/rust/pull/49101)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

[`i128`](https://doc.rust-lang.org/1.42.0/std/primitive.i128.html)と[`u128`](https://doc.rust-lang.org/1.42.0/std/primitive.u128.html)が使えるようになりました。

```rust
#![allow(clippy::unreadable_literal)]

let x = 0u128;
let y = 0i128;

assert_eq!(u128::max_value(), 0xffffffffffffffffffffffffffffffff);
assert_eq!(i128::max_value(), 0x7fffffffffffffffffffffffffffffff);
```

- [3.8.3. 128 bit integers - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/data-types/128-bit-integers.html)
- [Integer types - 10.1.2. Numeric types - The Rust Reference](https://doc.rust-lang.org/stable/reference/types/numeric.html#integer-types)

### `main`と`#[test]`の型を`()`に加え`Resutl<(), impl Debug>`にできるようになった (`termination_trait`, `termination_trait_test`)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)
![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)

- [Stabilize termination\_trait, split out termination\_trait\_test - Pull Request #49162 - rust-lang/rust](https://github.com/rust-lang/rust/pull/49162)
- [Stabilize unit tests with non-`()` return type - Pull Request #51298 - rust-lang/rust](https://github.com/rust-lang/rust/pull/51298/)

`main`とテスト関数の戻り値に`()`以下の型が使えるようになります。

- [`!`](https://doc.rust-lang.org/1.42.0/std/primitive.never.html)
- [`ExitCode`](https://doc.rust-lang.org/1.42.0/std/process/struct.ExitCode.html) (unstable)
- `Result<(), E>` (`E: Debug`)
- `Result<!, E>` (`E: Debug`) (unstable)

使い道があるとしたら、標準入出力用のユーティリティに対するテスト関数の戻り値を`io::Result<()>`にすることくらいでしょうか。

- [3.3.2. `?` in `main` and tests - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/error-handling-and-panics/question-mark-in-main-and-tests.html)
- [`std::process::Termination`](https://doc.rust-lang.org/1.42.0/std/process/trait.Termination.html)

### Slice patterns (`slice_patterns`)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)
![Minimum Rust Version: 1.42](https://img.shields.io/badge/Minimum%20Rust%20Version-1.42-brightgreen)

- [Stabilize slice patterns without `..` #48516](https://github.com/rust-lang/rust/pull/48516)
- [Stabilize `#![feature(slice_patterns)]` in 1.42.0 #67712](https://github.com/rust-lang/rust/pull/67712/)

`[T]`と`[T; N]`の要素に対してパターンマッチができるようになりました。

ただし非`Copy`な要素をmove outすることはできないので注意しましょう。
また`Vec<T>`は`String` → `&str`と同様に、明示的に`&[T]`にdereferenceする必要があります。

```rust
let xs: Vec<i32> = unimplemented!();

match *xs {
    [] => todo!(),
    [x] => todo!(),
    [x, y] => todo!(),
    _ => todo!(),
}
```

1.42では"subslice pattern"が使えるようになりました。
OCamlやHaskell、Scala等の`x :: xs -> ...`のような書き方ができるようになります。

```rust
fn merge<T: Copy + PartialOrd>(mut left: &[T], mut right: &[T]) -> Vec<T> {
    let mut acc = vec![];
    loop {
        match (left, right) {
            ([..], []) | ([], [..]) => {
                acc.extend(left.iter().chain(right).copied());
                break acc;
            }
            ([x, xs @ ..], [y, ..]) if x <= y => {
                acc.push(*x);
                left = xs;
            }
            ([_, ..], [y, ys @ ..]) => {
                acc.push(*y);
                right = ys;
            }
        }
    }
}
```

- [その式、値ですか？場所ですか？ - Speaker Deck](https://speakerdeck.com/qnighy/sofalseshi-zhi-desuka-chang-suo-desuka)
- [3.6. Slice patterns - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/slice-patterns.html)
- [Place Expressions and Value Expressions - 8.2. Expressions - The Rust Reference](https://doc.rust-lang.org/stable/reference/expressions.html#place-expressions-and-value-expressions)
- [Slice patterns - 9. Patterns - The Rust Reference](https://doc.rust-lang.org/stable/reference/patterns.html#slice-patterns)

### いくつかの単語がキーワードではなくなった

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen)
![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)

- [Removed 'proc' from the reserved keywords list #49699 - rust-lang/rust](https://github.com/rust-lang/rust/pull/49699/)
- [Implement RFC 2421, 'Keyword unreservations (pure, sizeof, alignof, offsetof) - Pull Request #51196 - rust-lang/rust](https://github.com/rust-lang/rust/pull/51196/)

1.0以前に使われていて、今は使われていない単語が解放されました。

[2.2. Keywords - The Rust Reference](https://doc.rust-lang.org/stable/reference/keywords.html)

### [`dyn` syntax](https://github.com/rust-lang/rust/pull/49968/)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen)

`trait Trait`について`&Trait`, `Box<Trait>`等と書いていたのを`&dyn Trait`, `Box<dyn Trait>`と書けるようになり、また以前の書き方は非推奨になりました。

```diff
-let _: &Trait = unimplemented!();
+let _: &dyn Trait = unimplemented!();

-let _: Box<Trait> = unimplemented!();
+let _: Box<dyn Trait> = unimplemented!();

 trait Trait {}
```

- [`bare-trait-object`](https://doc.rust-lang.org/rustc/lints/listing/allowed-by-default.html#bare-trait-object)
- [3.5.2. `dyn Trait` for trait objects - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/trait-system/dyn-trait-for-trait-objects.html)
- [10.1.15. Trait object types - The Edition Guide](https://doc.rust-lang.org/stable/reference/types/trait-object.html)

### attributeが適応できる場所が増えた (`generic_param_attrs`, `param_attrs`)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen)
![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen)
![Minimum Rust Version: 1.39](https://img.shields.io/badge/Minimum%20Rust%20Version-1.39-brightgreen)

- [Stabilize attributes on generic parameters - Pull Request #48851 - rust-lang/rust](https://github.com/rust-lang/rust/pull/48851/)
- [Support `cfg` and `cfg_attr` on generic parameters - Pull Request #61547 - rust-lang/rust](https://github.com/rust-lang/rust/pull/61547/)
- [Stabilize `param_attrs` in Rust 1.39.0 - Pull Request #64010 - rust-lang/rust](https://github.com/rust-lang/rust/pull/64010/)

TODO

### `macro_rules!`にメタ変数のタイプとして`lifetime`, `vis`, `literal`が追加された (`macro_lifetime_matcher`, `macro_vis_matcher`, `macro_literal_matcher`)

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)
![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)
![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

- [stabilize macro\_lifetime_matcher - Pull Request #50385 - rust-lang/rust](https://github.com/rust-lang/rust/pull/50385/)
- [Stabilize macro\_vis\_matcher - Pull Request #53370 - rust-lang/rust](https://github.com/rust-lang/rust/pull/53370/)
- [stabilize macro\_literal\_matcher - Pull Request #56072 - rust-lang/rust](https://github.com/rust-lang/rust/pull/56072/)

TODO: ↓より良い例

```diff
 pub struct NotNanF64(f64);

 impl NotNanF64 {
     /// Constructs a new `NotNanF64`.
     ///
     /// # Panics
     ///
     /// Panics if `val` is NaN.
     pub fn checked(val: f64) -> Self {
         if val.is_nan() {
             panic!("NaN");
         }
         Self(val)
     }

     pub fn unchecked(val: f64) -> Self {
         Self(val)
     }
 }

 #[macro_export]
-macro_rules! notnanf64(($val:expr $(,)?) => ($crate::path::to::here::NotNanF64::checked($expr)));
+macro_rules! notnanf64(($val:literal $(,)?) => ($crate::path::to::here::NotNanF64::unchecked($val))); # NaNに対するリテラルは無い
```

[Metavariables - 3.1. Macros By Example - The Edition Guide](https://doc.rust-lang.org/stable/reference/macros-by-example.html#metavariables)

### [`r#` (`raw_identifiers`)](https://github.com/rust-lang/rust/pull/53236/)

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

先頭に`r#`を付けることでキーワードを識別子に使うことができるようになります。

```rust
// このような入力を想定
//
// N
// A_1 A_2 ... A_N
// B_1 B_2 ... B_N
// C_1 C_2 ... C_N

static INPUT: &str = r#"5
1 2 3 4 5
6 7 8 9 10
11 12 13 14 15
"#;

let mut input = INPUT.split_ascii_whitespace();
macro_rules! read(
    ([$ty:tt; $len:expr]) => ((0..$len).map(|_| read!($ty)).collect::<Vec<_>>());
    ($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap());
);

let n = read!(usize);
let r#as = read!([u32; n]); // `as`はキーワード
let bs = read!([u32; n]);
let cs = read!([u32; n]);

assert_eq!(n, 5);
assert_eq!(r#as, &[1, 2, 3, 4, 5]);
assert_eq!(bs, &[6, 7, 8, 9, 10]);
assert_eq!(cs, &[11, 12, 13, 14, 15]);
```

[2.3. Identifiers - The Rust Reference](https://doc.rust-lang.org/stable/reference/identifiers.html)

### 絶対パスを`crate::foo::bar`の形式で書くようになった

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

- [\[beta\] Stabilize crate\_in\_paths, extern\_absolute\_paths and extern\_prelude on all editions. by eddyb · Pull Request #54404 · rust-lang/rust](https://github.com/rust-lang/rust/pull/54404/)
- [resolve: Scale back hard-coded extern prelude additions on 2015 edition by petrochenkov · Pull Request #54671 · rust-lang/rust](https://github.com/rust-lang/rust/pull/54671)

ローカルのアイテムを絶対パスで書くときに`crate::foo::bar`のように書けるようになります。

> ```rust
> mod foo {
>     pub fn bar() {
>         // ...
>     }
> }
>
> // old
> use ::foo::bar;
> // or
> use foo::bar;
>
> // new
> use crate::foo::bar;
> ```

[Announcing Rust 1.30 - Rust Blog](https://blog.rust-lang.org/2018/10/25/Rust-1.30.0.html)

**Rust 2018では絶対パスに`crate::`が必須になります。**

### `use std;`が不要になった

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

TODO

### [`#[macro_export]`付きのマクロを「前方参照」(TODO: ?)することが可能になった (`use_extern_macros`)](https://github.com/rust-lang/rust/pull/50911/)

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

外部クレートのマクロを`use`できるようになったついでに、クレート内でのマクロの前方参照ができるようになりました。
このようにマクロをソースコードの下側で宣言できるようになります。

```rust
fn main() {
    foo!();
}

mod _macros {
    #[macro_export]
    macro_rules! foo(() => (println!("foo")));
}
```

[3.10.2. Macro changes - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/macros/macro-changes.html)

### [Non-macro attributes now allow all forms of literals, not just strings (`attr_literals`)](https://github.com/rust-lang/rust/pull/53044/)

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

TODO

### \[breaking-change\] Rust 2018

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

TODO

TODO: `cargo fix --edition`

- \[breaking-change\] キーワードの追加

    `dyn`がweak keywordからstrong keywordになり、`async`, `await`, `try`が追加されました。

    各競技プログラミングプラットフォームが2018 editionかの判定に使うことができます。
    具体的には次のコードを提出すれば判定できます。

    ```rust
    fn main() {
        let dyn = 42;
    }
    ```

- \[breaking-change\] トレイトのassociated functionで`fn f(i32)`のような書き方ができなくなった

    Rust 2015ではトレイトのassociated functionに限りこのような書き方ができましたが、Rust 2018では字句解析の時点で失敗するようになります。

    ```rust
    trait Foo {
        fn method(&str) {}
    }
    ```

- \[breaking-change\] `tyvar_behind_raw_pointer`がデフォルトで`deny`になった

    TODO

- \[breaking-change\] ローカルのアイテムを絶対パスで`use`するときに`crate::`が必須になった

    ローカルのアイテムの絶対パスを書くのに[上記](#絶対パスをcratefoobarの形式で書くようになった)で説明した`crate::`が必須になります。

- 外部クレートを使うのに`extern crate`が不要になった

    - [\[beta\] Stabilize crate\_in\_paths, extern\_absolute\_paths and extern\_prelude on all editions. by eddyb · Pull Request #54404 · rust-lang/rust](https://github.com/rust-lang/rust/pull/54404/)
    - [resolve: Scale back hard-coded extern prelude additions on 2015 edition by petrochenkov · Pull Request #54671 · rust-lang/rust](https://github.com/rust-lang/rust/pull/54671)

    AtCoderの2020年環境やCodinGameで利用可能なクレートを使うにあたって、`extern crate`は不要です。

    ```diff
    -extern crate itertools;
    -extern crate rand;
    -extern crate regex;
    ```

- No more `mod.rs`

    TODO

- [3.1. 2018-Specific Changes - The Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2018/edition-changes.html)
- [3.2.2. Path clarity - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/module-system/path-clarity.html)
- [Rustのモジュールを詳細に理解する(1) モジュール入門 (この回は簡単です！) - 簡潔なQ](https://qnighy.hatenablog.com/entry/2019/05/06/190000)


### \[breaking-change\] NLL (Non-lexical lifetimes)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen) for 2018 edition

![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen) for 2015 edition

TODO

Rustは1.31.0をもって、borrow checkerが大幅に進化しました。
このおかげで以前よりもはるかに自由にコードが書けるようになりました。
この記事で紹介する範囲の中では最も大きな進歩と言えるでしょう。

どう嬉しいかを説明していきます。
このようなコードを見たことはないでしょうか?

TODO: `<[_]>::split_at_mut` → `<[_]>::swap_with_value`の例がちょうど良いのでは

```rust
let mut store = Store::new();

{
    let item = store.item_mut();
    if p(item) {
        modify(item);
    }
}

store.close();
```

このコードは、今のRustならこの`{}`を取り払ってもコンパイルエラーは生じません。

```rust
let mut store = Store::new();

let item = store.item_mut();
if p(item) {
    modify(item);
}

store.close();
```

しかし古いRustでは取り払うとエラーになります。

```console
error[E0505]: cannot move out of `store` because it is borrowed
 --> ./src/bin/hage.rs:9:5
  |
4 |     let item = store.item_mut();
  |                ----- borrow of `store` occurs here
...
9 |     store.close();
  |     ^^^^^ move out of `store` occurs here

error: aborting due to previous error
```

<!--
```rust
fn main() {
    let mut store = Store::new();

    {
        let item = store.item_mut();
        if p(item) {
            modify(item);
        }
    }

    store.close();
}

fn p<T>(_: &T) -> bool {
    true
}

fn modify<T>(_: &mut T) {}

struct Store(Item);

impl Store {
    fn new() -> Store {
        Store(Item)
    }

    fn item_mut(&mut self) -> &mut Item {
        &mut self.0
    }

    fn close(self) {}
}

struct Item;
```
-->

TODO

TODO: [Rust の借用検査は組込の複合代入演算子に対して特殊な動作を行う - 何とは言わない天然水飲みたさ](https://blog.cardina1.red/2019/07/29/borrowck-and-builtin-compound-assign/)

- [NLL のおかげで Rust で平衡二分木を実装できた - @nojima's blog](https://nojima.hatenablog.com/entry/2018/11/20/080000)
- [3.7.1. Non-lexical lifetimes - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/non-lexical-lifetimes.html)
- [Non-lexical lifetimes - Announcing Rust 1.31 and Rust 2018 - Rust Blog](https://blog.rust-lang.org/2018/12/06/Rust-1.31-and-rust-2018.html#non-lexical-lifetimes)

### 型の宣言内での`&'a T`というパラメータの存在から`T: 'a`が推論されるようになった

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)

[Tracking issue for RFC 2093: Infer `T: 'x` outlives requirements on structs · Issue #44493 · rust-lang/rust](https://github.com/rust-lang/rust/issues/44493)

```rust
struct Foo<'a, T> {
    reference: &'a T,
}
```

ここから`T: 'a`が推論されるようになります。 以前は明示的に指定する必要がありました。

```console
$ rustc +1.30.1 --crate-type lib ./src/lib.rs
error[E0309]: the parameter type `T` may not live long enough
 --> ./src/lib.rs:2:5
  |
1 | struct Foo<'a, T> {
  |                - help: consider adding an explicit lifetime bound `T: 'a`...
2 |     reference: &'a T,
  |     ^^^^^^^^^^^^^^^^
  |
note: ...so that the reference type `&'a T` does not outlive the data it points at
 --> ./src/lib.rs:2:5
  |
2 |     reference: &'a T,
  |     ^^^^^^^^^^^^^^^^

error: aborting due to previous error

For more information about this error, try `rustc --explain E0309`.
```

- [3.7.5. `T: 'a` inference in structs - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/inference-in-structs.html)

### `$crate::`

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)

TODO

```rust
pub mod modint {
    ///! ```
    ///! # use my_competitive_library::decl_modint;
    ///! decl_modint!(Zp, 1_000_000_007);
    ///! ```

    use std::marker::PhantomData;

    #[macro_export]
    macro_rules! decl_modint {
        ($name:ident, $modulus:literal) => {
            #[derive(Clone, Copy, PartialEq, Eq, Debug)]
            enum __Modulus {}

            impl $crate::modint::Modulus for __Modulus {
                const VALUE: u64 = $modulus;
            }

            type $name = $crate::modint::ModInt<__Modulus>;
        };
    }

    pub trait Modulus {
        const VALUE: u64;
    }

    #[derive(Clone, Copy, PartialEq, Eq, Debug)]
    pub struct ModInt<M: Modulus> {
        repr: u64,
        phantom: PhantomData<fn() -> M>,
    }
}
```

[Macros with `$crate::` prefix - 3.10.2. Macro changes - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/macros/macro-changes.html#macros-with-crate-prefix)

### [`'_` (`impl_header_lifetime_elision`)](https://github.com/rust-lang/rust/pull/54778/)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)

TODO

```rust
#![deny(rust_2018_idioms)] // `elided-lifetimes-in-paths`を含む

use std::io::{self, BufWriter, StdoutLock, Write as _};

fn buf_print<F: FnOnce(&mut BufWriter<StdoutLock<'_>>)>(f: F) {
    let stdout = io::stdout();
    let mut stdout = BufWriter::new(stdout.lock());
    f(&mut stdout);
    stdout.flush().unwrap();
}
```

- [3.7.3. `'_`, the anonymouse lifetime - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/the-anonymous-lifetime.html)
- [3.7.4. Lifetime elision in impl - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/ownership-and-lifetimes/lifetime-elision-in-impl.html)
- [`elided-lifetime-in-path`](https://doc.rust-lang.org/1.42.0/rustc/lints/listing/allowed-by-default.html#elided-lifetime-in-path)

### [制約付きで`const fn`が定義できるようになった (`min_const_fn`)](https://github.com/rust-lang/rust/pull/54835/)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)
![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

- [Stabilize `min_const_fn` - Pull Request #54835 - rust-lang/rust](https://github.com/rust-lang/rust/pull/54835/)
- [Stabilize `let` bindings and destructuring in constants and const fn - Pull Request #57175 - rust-lang/rust](https://github.com/rust-lang/rust/pull/57175/)
- [Stabilize min\_const\_unsafe\_fn in 1.33 - Pull Request #57067 - rust-lang/rust](https://github.com/rust-lang/rust/pull/57067/)

TODO: `const fn`化した`std`の関数

### [`#[allow(clippy::lint)]` (`tool_lints`)](https://github.com/rust-lang/rust/pull/54870/)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)

TODO

- `clippy`が`rustc`にとって既知のツールになった

[`renamed-and-removed-lints`](https://doc.rust-lang.org/1.42.0/rustc/lints/listing/warn-by-default.html#renamed-and-removed-lints)

### [パターンマッチでパターンを`()`で囲えるようになった (`pattern_parentheses`)](https://github.com/rust-lang/rust/pull/54497/)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)

```rust
match $expr {
    $pattern => {}
}
```

を

```rust
match $expr {
    ($pattern) => {}
}
```

と書けるようになりました。(`unused_parens`とかには引っ掛ります)

### [マクロで`*`と`+`に加え、`?`が使えるようになった](https://github.com/rust-lang/rust/pull/56245/)

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen) for 2018 edition

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen) for 2015 edition

`*`が0以上、`+`が1以上の繰り返しを指定するのに対し、`?`は「0回か1回」を指定します。

```rust
echo!(42);
echo!(42,); // trailing comma

#[macro_export]
macro_rules! echo {
    ($expr:expr $(,)?) => {
        ::std::println!("{}", $expr)
    };
}
```

### [\[2018 edition only\] `uniform_paths`](https://github.com/rust-lang/rust/pull/56759/)

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

TODO

```rust
use Foo::A;

const FOO: Foo = A;

enum Foo {
    A,
    B,
}
```

### [`PhantomData`が`#[structual_match]`になった](https://github.com/rust-lang/rust/pull/55837/)

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

```rust
use std::marker::PhantomData;

const PHANTOM: PhantomData<()> = PhantomData;

match PhantomData {
    PHANTOM => {}
}
```

### [整数型がパターンマッチでexhausitveになった (`exhaustive_integer_patterns`)](https://github.com/rust-lang/rust/pull/56362)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

```diff
 let x: u8 = unimplemented!();

 match x {
     0..=255 => unimplemented!(),
-    _ => unreachable!("should be exhaustive"),
 }
```

### [`if let`と`while let`のパターンで`|`が使えるようになった (`if_while_or_pattern`)](https://github.com/rust-lang/rust/pull/57532/)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

```rust
if let Foo::A(_) | Foo::B(_) = unimplemented!() {
    todo!();
}

enum Foo {
    A(i32),
    B(i32),
    C(i32),
}
```

### [`if let`と`while let`でirrefutable patternがコンパイルエラーからwarning(`irrefutable_let_patterns`)になった (`irrefutable_let_patterns`)](https://github.com/rust-lang/rust/pull/57535/)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

`let .. = ..;`に置き換えられる`if let`と`loop { let .. = ..; .. }`に置き換えられる`while let`は、1.32.0以前まではhard errorになっていましたが1.33.0以降warningに格下げされました。

マクロを書くときにirrefutableかどうかを気にせずに済むようになります。

```rust
#![allow(irrefutable_let_patterns)]

if let () = () {
    todo!();
} else {
    unreachable!();
}
```

```rust
#![allow(irrefutable_let_patterns)]

let mut state: State = unimplemented!();

while let State { count } = &mut state {
    if *count == 0 {
        break;
    }
    *count -= 1;
}

struct State {
    count: usize,
}
```

### [一つの`cfg_attr`で複数のアトリビュートを有効化できるようになった (`cfg_attr_multi`)](https://github.com/rust-lang/rust/pull/57332/)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

### [`use`で`as _`としてアイテムをインポートできるようになった (`underscore_import`)](https://github.com/rust-lang/rust/pull/56303/)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)

トレイトのメソッドだけ使いたいときに、`as _`としてインポートできます。

```diff
-use std::io::{self, Read};
+use std::io::{self, Read as _};

 let mut input = "".to_owned();
 io::stdin().read_to_string(&mut input).unwrap();
```

同名のトレイトのメソッドを使いたいときに変な名前を付けるといったハックが不要になります。

```diff
-use std::{fmt::Write as _FmtWrite, io::Write as _IoWrite};
+use std::{fmt::Write as _, io::Write as _};
```

### メソッドのレシーバーに使える型が増えた

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen)
![Minimum Rust Version: 1.41](https://img.shields.io/badge/Minimum%20Rust%20Version-1.41-brightgreen)

`Rc`, `Arc`, `Pin`がレシーバーとして使えるようになったほか、`Box<Box<Self>>`のようにネストできるようになりました。

- [Stabilize `Rc`, `Arc` and `Pin` as method receivers #56805](https://github.com/rust-lang/rust/pull/56805)
- [Stabilize nested self receivers in 1.41.0 #64325](https://github.com/rust-lang/rust/pull/64325/)

```rust
use std::rc::Rc;
use std::sync::Arc;

struct Foo;

impl Foo {
    fn method(self: &mut Rc<Arc<Box<&Self>>>) {
        todo!();
    }
}
```

### [`extern crate self as $name` (`extern_crate_self`)](https://github.com/rust-lang/rust/pull/57407/)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen)

TODO: ライブラリを書くときに使える..?

### [`Fn`, `FnMut`, `FnOnce`が`Box<dyn _>`に実装された(`boxed_closure_impls`)](https://github.com/rust-lang/rust/pull/59500/)

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen)

参照で呼び出せる`Fn`, `FnMut`とは違い、`Box<dyn FnOnce(..) -> _>`は作っても呼びだせませんでしたが直接`FnOnce`が実装されることでちゃんと使えるようになりました。

```rust
let p = || -> bool { unimplemented!() };

let f: Box<dyn FnOnce(_) -> _> = if p() {
    Box::new(|x| x + 1)
} else {
    Box::new(|x| 2 * x)
};
let _: i32 = f(42);
```

[RustでCPS変換が簡単になったよという話 - κeenのHappy Hacκing Blog](https://keens.github.io/blog/2019/12/07/rustdecpshenkangakantanninattayotoiuhanashi/)

### [`enum`のバリアントをtype aliasで参照できるようになった (`type_alias_enum_variants`)](https://github.com/rust-lang/rust/pull/61682/)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen)

これにより、`enum`の値を書くのに型名の部分を`Self`と書けるようになりました。

```diff
 enum Language {
     En,
     Ja,
 }

 impl Language {
     fn hello(self) {
         match self {
-            Language::En => println!("Hello"),
-            Language::Ja => println!("こんにちは"),
+            Self::En => println!("Hello"),
+            Self::Ja => println!("こんにちは"),
         }
     }
 }
```

### [`const`の名前に`_`が使えるようになった (`underscore_const_names`)](https://github.com/rust-lang/rust/pull/61347/)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen)

[`static_assert_size!`等のマクロが書きやすくなります](https://blog.rust-lang.org/2019/08/15/Rust-1.37.0.html#using-unnamed-const-items-for-macros)。

```rust
const _: () = {
    let _: fn(usize, usize) -> usize = usize::saturating_sub;
};
```

### [`recursion_limit`のデフォルトが`64`から`128`になった](https://github.com/rust-lang/rust/pull/62450)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen)

[`recursion_limit`](https://doc.rust-lang.org/reference/attributes/limits.html#the-recursion_limit-attribute)のデフォルト値は1.42.0時点で`128`になっています。

リリースノートやRust Blogには記されていませんが、`128`になったのは1.37.0の時点のようです。

```rust
macro_rules! rec {
    () => {};
    (_ $($rest:tt)*) => {
        rec!($($rest)*);
    }
}

rec!(
    // 127個
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
    _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
);
```

### [`match`のbind-by-move patternで`if`ガードが使えるようになった (`bind_by_move_pattern_guards`)](https://github.com/rust-lang/rust/pull/63118/)

![Minimum Rust Version: 1.39](https://img.shields.io/badge/Minimum%20Rust%20Version-1.39-brightgreen)

1.38以前ではby move patternでは`if`ガードを使えませんでした。

```rust
todo!("なんか良い例");
```

### [tuple structとenumのtuple variantのコンストラクタが`const fn`扱いになった](https://github.com/rust-lang/rust/pull/65188/)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

1.39以前ではコンストラクタ自体は`const`内で使えましたが、値として扱うと`const fn`ではなくなっていました。

```rust
const _: () = {
    struct Foo(i32);

    let _ = { Foo }(42);
};
```

### [The meta pattern matcher in `macro_rules!` now correctly matches the modern attribute syntax](https://github.com/rust-lang/rust/pull/63674/)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

### [トレイトを実装するときのorphan ruleが緩和された(`re_rebalance_coherence`)](https://github.com/rust-lang/rust/pull/65879/)

![Minimum Rust Version: 1.41](https://img.shields.io/badge/Minimum%20Rust%20Version-1.41-brightgreen)

```rust
impl<A, B, C> ForeignTrait<LocalType> for ForeignType<A, B, C> {
    // ...
}
```

の形式での`impl`が可能になります。 型引数無しなら以前から可能でした。

例にあるような`From`や`AsRef`のほか、`[T]`や`Vec<T>`に`Index<MyInt>`を実装させるといったことができます。

- [Rustの競技プログラミング用万能int型 - Qiita](https://qiita.com/qryxip/items/91355125e6bf2897bfeb)
- [RFC 2451](https://rust-lang.github.io/rfcs/2451-re-rebalancing-coherence.html)
- [Stabilize the `re_rebalance_coherence` feature #65879](https://github.com/rust-lang/rust/pull/65879/)
- [Relaxed restrictions when implementing traits -  Announcing Rust 1.41.0 - Rust Blog](https://blog.rust-lang.org/2020/01/30/Rust-1.41.0.html#relaxed-restrictions-when-implementing-traits)

## 標準ライブラリ

### [可能な限りすべての型が`Debug`を実装するようになった](https://github.com/rust-lang/rust/pull/38006)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

TODO: 1.44の今はどうなんだろう?

### [フォーマット文字列抜きの`writeln!($dst)`が`println!`と同様に許されるようになった](https://github.com/rust-lang/rust/pull/38469)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

```diff
 use std::io::{BufWriter, StdoutLock, Write as _};

 let mut stdout: BufWriter<StdoutLock<'_>> = unimplemented!();

-writeln!(stdout, "").unwrap();
+writeln!(stdout).unwrap();
```

```diff
 use std::io::{BufWriter, StdoutLock, Write as _};

 let mut stdout: BufWriter<StdoutLock<'_>> = unimplemented!();

-macro_rules! println {
-    () => {
-        writeln!(stdout, "\n").unwrap()
-    };
-    ($($tt:tt)*) => {
-        writeln!(stdout, $($tt)*).unwrap()
-    };
-}
+macro_rules! println(($($tt:tt)*) => (writeln!(stdout, $($tt)*).unwrap()));
```

### [`std::collections::VecDeque::truncate`](https://doc.rust-lang.org/stable/std/collections/struct.VecDeque.html#method.truncate)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

[`Vec::truncate`](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#method.truncate)のようなことができます。

```rust
queue.truncate(1);
```

### [`std::collections::VecDeque::resize`](https://doc.rust-lang.org/stable/std/collections/struct.VecDeque.html#method.resize)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

[`Vec::resize`](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#method.resize)のようなことができます。

```rust
queue.resize(n, (0, 0));
```

### [`std::string::String::insert_str`](https://doc.rust-lang.org/stable/std/string/struct.String.html#method.insert_str)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

ある位置に`&str`を挿入できます。

```rust
acc.insert_str(i, s);
```

### [`str::replacen`](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.replacen)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

回数制限のある[`replace`](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.replace)です。

```rust
assert_eq!(
    "aaa aaa aaa aaa".replacen("aaa", "bbb", 2),
    "bbb bbb aaa aaa",
);
```

### [`str::repeat`](https://doc.rust-lang.org/stable/std/primitive.str.html#method.repeat), [`<[_]>::repeat`](https://doc.rust-lang.org/stable/std/primitive.slice.html#method.repeat)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)
![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

Pythonの`list.__mul__`のようなことができます。

```rust
assert_eq!("abc".repeat(2), "abcabc");
```

```rust
assert_eq!([1, 2].repeat(3), vec![1, 2, 1, 2, 1, 2]);
assert_eq!(b"abc".repeat(2), b"abcabc");
```

### <code>std::vec::Vec::\{[dedup\_by](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.dedup_by), [dedup\_by\_key](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.dedup_by_key)\}</code>

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

[`dedup`](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.dedup)の`_by`, `_by_key`版です。

```rust
let mut xs = vec![3, 2, 4, 0, 5];
xs.dedup_by_key(|&mut x| x % 2);
assert_eq!(xs, &[3, 2, 5]);
```

### [`std::string::String::split_off`](https://doc.rust-lang.org/stable/std/string/struct.String.html#method.split_off)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

[`Vec::split_off`](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.split_off)の`String`版です。

```rust
let mut left = "abcdef".to_owned();
let right = left.split_off(left.len() / 2);

assert_eq!(left, "abc");
assert_eq!(right, "def");
```

### [`VecDeque<T>`を`&[T]`や`Vec<T>`と`==`で等値比較できるように](https://github.com/rust-lang/rust/pull/38661)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

「最後にキューがある状態かどうかが答え」という場合に使えるかもしれません。

```rust
use std::collections::VecDeque;

let queue: VecDeque<i32> = unimplemented!();
let x: i32 = unimplemented!();
let y: i32 = unimplemented!();
let z: i32 = unimplemented!();

let ans = queue == &[x, y, z];
println!("{}", if ans { "Yes" } else { "No" });
```

```rust
dbg!(queue == &[x, y, z]);
```

### <code>std::cmp::Ordering::\{[then](https://doc.rust-lang.org/1.42.0/std/cmp/enum.Ordering.html#method.then), [then\_with](https://doc.rust-lang.org/1.42.0/std/cmp/enum.Ordering.html#method.then_with)\}</code>

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

左側が`Less`, `Greater`のときその左側を、`Equal`のときに右側を返す関数です。

```diff
 let heavy_calc = |_: i32| -> i64 { unimplemented!() };
 let x: i32 = unimplemented!();
 let y: i32 = unimplemented!();

-(x, heavy_calc(x)).cmp(&(y, heavy_calc(y)))
+x.cmp(&y).then_with(|| heavy_calc(x).cmp(&heavy_calc(y))) // `x != y`なら`heavy_calc`は呼ばれない
```

### <code>std::ops::\{[Bound](https://doc.rust-lang.org/1.42.0/std/ops/enum.Bound.html), [RangeBounds](https://doc.rust-lang.org/1.42.0/std/ops/trait.RangeBounds.html)\}</code>

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)
![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)

`RangeBounds`は`a..b`や`a..`, `..b`等に対するトレイトで、`Bound`はその左右の境界を表わす列挙型です。

「整数の範囲」を扱うライブラリを書くときに便利です。

```diff
-use std::ops::Range;
+use std::ops::{Bound, RangeBounds};

-fn perform(range: Range<usize>) {
-    let Range { start, end } = range;
+fn perform(range: impl RangeBounds<usize>) {
+    let start = match range.start_bound() {
+        Bound::Included(&start) => start,
+        Bound::Excluded(start) => start.saturating_sub(1),
+        Bound::Unbounded => 0,
+    };
+
+    let end = match range.end_bound() {
+        Bound::Included(end) => Some(end + 1),
+        Bound::Excluded(&end) => Some(end),
+        Bound::Unbounded => None,
+    };

     unimplemented!();
 }
```

### `range`, `range_mut`

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

- [`std::collections::BTreeMap::range`](https://doc.rust-lang.org/1.42.0/std/collections/struct.BTreeMap.html#method.range)
- [`std::collections::BTreeMap::range_mut`](https://doc.rust-lang.org/1.42.0/std/collections/struct.BTreeMap.html#method.range_mut)
- [`std::collections::BTreeSet::range`](https://doc.rust-lang.org/1.42.0/std/collections/struct.BTreeSet.html#method.range)
- [`std::collections::BTreeSet::range_mut`](https://doc.rust-lang.org/1.42.0/std/collections/struct.BTreeSet.html#method.range_mut)

指定した[`RangeBounds`](https://doc.rust-lang.org/1.42.0/std/ops/trait.RangeBounds.html)に収まる値のイテレータを返します。

C++の`std::lower_bound`や`std::upper_bound`(ただし欲しいのは値だけ)の代用としても使えます。

```rust
use std::collections::BTreeSet;

macro_rules! btreeset(($($val:expr),* $(,)?) => (vec![$($val),*].into_iter().collect::<BTreeSet<_>>()));

let set = btreeset!(10, 20, 30, 40, 50);

let range = set.range(25..).collect::<Vec<_>>();
assert_eq!(range, &[&30, &40, &50]);
```

TODO: これらのイテレータはサイズを保持していないっぽく、`<_ as Iterator>::count`も[`Iterator`のデフォルト実装](https://doc.rust-lang.org/1.42.0/src/core/iter/traits/iterator.rs.html#243-254)が使われるっぽいのでC++の`std::partition_map`のように使おうとすると多分大惨事になる

### [`std::cell::Cell::into_inner`](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.into_inner)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

ラッパー型に付き物の`into_inner`です。

```rust
use std::cell::Cell;

let x: i32 = unimplemented!();

let _: i32 = Cell::new(x).into_inner();
```

### <code>std::cell::\{Cell::\{[swap](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.swap), [replace](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.replace), [take](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.take)\}, RefCell::\{[swap](https://doc.rust-lang.org/1.42.0/std/cell/struct.RefCell.html#method.swap), [replace](https://doc.rust-lang.org/1.42.0/std/cell/struct.RefCell.html#method.replace)\}\}</code>

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)
![Minimum Rust Version: 1.24](https://img.shields.io/badge/Minimum%20Rust%20Version-1.24-brightgreen)

`Cell`と`RefCell`に対して`std::mem::{swap, replace, take}`のようなことができます。

ただし1.44の現在`RefCell::take`はまだありません。

```rust
use std::cell::Cell;

let x = Cell::new(1);
let y = Cell::new(2);

x.swap(&y);
assert_eq!(x.get(), 2);
assert_eq!(y.get(), 1);

let z = x.replace(3);
assert_eq!(x.get(), 3);
assert_eq!(y.get(), 1);
assert_eq!(z, 2);

let z = x.take();
assert_eq!(x.get(), 0);
assert_eq!(y.get(), 1);
assert_eq!(z, 3);
```

### `retain`

![Minimum Rust Version: 1.18](https://img.shields.io/badge/Minimum%20Rust%20Version-1.18-brightgreen)
![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

- [`std::collections::HashMap::retain`](https://doc.rust-lang.org/1.42.0/std/collections/struct.HashMap.html#method.retain)
- [`std::collections::HashSet::retain`](https://doc.rust-lang.org/1.42.0/std/collections/struct.HashSet.html#method.retain)
- [`std::string::String::retain`](https://doc.rust-lang.org/1.42.0/std/string/struct.String.html#method.retain)

[`Vec::retain`](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.retain)のようにある条件を満たさない値を消します。

```rust
use std::collections::HashSet;

macro_rules! hashset(($($val:expr),* $(,)?) => (vec![$($val),*].into_iter().collect::<HashSet<_>>()));

let mut set = hashset!(1, 2, 3, 4, 5);
set.retain(|x| x % 2 == 0);
assert_eq!(set, hashset!(2, 4));
```

### [`std::collections::binary_heap::PeekMut::pop`](https://doc.rust-lang.org/1.42.0/std/collections/binary_heap/struct.PeekMut.html#method.pop)

![Minimum Rust Version: 1.18](https://img.shields.io/badge/Minimum%20Rust%20Version-1.18-brightgreen)

[`BinaryHeap::peek_mut`](https://doc.rust-lang.org/1.42.0/std/collections/binary_heap/struct.BinaryHeap.html#method.peek_mut)でpeekした要素をそのままpopできます。

「先頭の要素がある条件を満たしたらpop、そうでなければその要素に変更を加えてpopはしない」ということをやりたい場合にスマートな書きかたができるのですが、borrow checkerが[前述](#breaking-change-nll-non-lexical-lifetimes)したNLLに切り替わった今だと微妙かもしれません。

```diff
-use std::collections::BinaryHeap;
+use std::collections::{binary_heap::PeekMut, BinaryHeap};

 let p = |_: i32| -> bool { unimplemented!() };
 let modify = |_: &mut i32| unimplemented!();
 let mut queue: BinaryHeap<i32> = unimplemented!();

 let mut x = queue.peek_mut().unwrap();
 if p(*x) {
-    drop(x); // NLLだとこれでOK
-    queue.pop();
+    PeekMut::pop(x);
 } else {
     modify(&mut x);
 }
```

### [`std::cmp::Reverse`](https://doc.rust-lang.org/1.42.0/std/cmp/struct.Reverse.html)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

`a <= b` <=> `Reverse(a) >= Reverse(b)`となるようなラッパー型です。

```rust
use std::cmp::Reverse;

let mut xs = vec![1, 2, 3, 4, 5];
xs.sort_unstable_by_key(|&x| Reverse(x));
assert_eq!(xs, &[5, 4, 3, 2, 1]);
```

```rust
use std::{cmp::Reverse, collections::BinaryHeap};

let mut max_queue = BinaryHeap::from(vec![1, 2]);
assert_eq!(max_queue.pop(), Some(2));
assert_eq!(max_queue.pop(), Some(1));
assert_eq!(max_queue.pop(), None);

let mut min_queue = BinaryHeap::from(vec![Reverse(1), Reverse(2)]);
assert_eq!(min_queue.pop(), Some(Reverse(1)));
assert_eq!(min_queue.pop(), Some(Reverse(2)));
assert_eq!(min_queue.pop(), None);
```

`BinaryHeap`のようなデータ構造は`(f(x), x)` (ただし`f`が単射または`x`が一意)のような要素にすることで自由にキーを設定できますが、`Reverse`のようなラッパーなら簡潔かつ効率的になります。

```diff
-use std::collections::BinaryHeap;
+use std::{cmp::Reverse, collections::BinaryHeap};

 let (x, y, z): (i32, i32, i32) = unimplemented!();

 let mut queue = BinaryHeap::new();
-queue.push((u64::max_value() - x, x));
-queue.push((u64::max_value() - y, y));
-queue.push((u64::max_value() - z, z));
+queue.push(Reverse(x));
+queue.push(Reverse(y));
+queue.push(Reverse(z));

-let (_, min) = queue.pop().unwrap();
+let Reverse(min) = queue.pop().unwrap();
 assert_eq!(min, *[x, y, z].iter().min().unwrap());
```

### <code>std::\{[eprint!](https://doc.rust-lang.org/stable/std/macro.eprint.html), [eprintln!](https://doc.rust-lang.org/stable/std/macro.eprintln.html)\}</code>

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

STDERRに吐く`print!`, `println!`です。

```diff
-use std::io::{self, Write as _};
-
-macro_rules! eprintln(($($tt:tt)*) => (writeln!(io::stderr(), $($tt)*).unwrap()));
```

### [`char`に`FromStr`を実装](https://github.com/rust-lang/rust/pull/42271)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

「アルファベット1文字」が標準入力から与えられる問題は少なくありません。そのような問題でもこれでちょっとだけシンプルになります。

```diff
 static INPUT: &str = "a\n";

 let mut input = INPUT.split_ascii_whitespace();
 macro_rules! read(($ty:ty) => (input.next().unwrap().parse::<$ty>().unwrap()));

-let c = read!(String).as_bytes()[0];
+let c = read!(char) as u8;
 assert_eq!(c, b'a');
```

### [`unimplemented!("message")が可能に`](https://github.com/rust-lang/rust/pull/42155)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

`unimplemented!("message")`や`unimplemented!("{}", x)`等を受け付けるようになります。

1.40で安定化された[`todo!`](https://doc.rust-lang.org/stable/std/macro.todo.html)も同様です。

```rust
if p1() {
    unimplemented!("あれをやる");
}
if p2() {
    todo!("これをやる");
}
```

### <code>std::option::Option::\{[get\_or\_insert](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.get_or_insert), [get\_or\_insert\_with](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.get_or_insert_with)\}</code>

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

ある`Option<T>`が`Some`ならその中身の`T`を、`None`なら代わりの`T`を詰めた上でその`T`自体を、`&mut T`として得ます。

感覚としては`std::collections::{btree_map, hash_map}::Entry::or_insert{, _with}`と同じです。

```rust
let do_something = || unimplemented!();

let mut count: Option<i32> = unimplemented!();

if count.is_none() {
    do_something();
}
*count.get_or_insert(0) += 1;
```

### [`std::compile_error!`](https://doc.rust-lang.org/1.42.0/std/macro.compile_error.html)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

書いた瞬間その部分がコンパイルエラーになります。

マクロのエラー表示に使います。

```diff
 #[macro_export]
 macro_rules! foo {
     ($($expr:expr),+ $(,)?) => {
        $(
            foo($expr);
        )*
     };
+    ($($_tt:tt)*) => {
+        compile_error!("`foo!` takes 1 or more expressions")
+    };
 }

 fn foo(_: i32) {
     unimplemented!();
 }
```

```diff
+(@(state = Foo)) => {
+    compile_error!("TODO: あとで埋める")
+};
```

### `{float}::{from_bits, to_bits, {from, to}_{be, le, ne}_bytes}`

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)
![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen**)
![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen**)

`f64`を`u64`や`[u8; 8]`(ビット列表現)と相互変換します。

### <code>\<\[\_\]\>::\{[sort\_unstable](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_unstable), [sort\_unstable\_by](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_unstable_by), [sort\_unstable\_by\_key](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_unstable_by_key)\}</code>

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

unstable sortを行ないます。

```diff
 let mut values: Vec<i64> = unimplemented!();

-values.sort();
+values.sort_unstalbe();
```

### `str::into_boxed_bytes`

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

`String`を`Box<str>`にできます。

後述の`Box::leak`を使うと`String`を`&'staitc str`にすることが可能です。

```rust
let input: String = "42\n".to_owned();
let input: Box<str> = input.into_boxed_str();
let input: &'static str = Box::leak(input);
```

### [`[T; N]` (`T: Clone`, `N > 32`)に組み込みで`Clone`を実装](https://github.com/rust-lang/rust/pull/43690)

![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)

`T: Copy`, `N > 32`のとき`Copy`ではあり、dereferenceもできるが`Clone`ではないという状態でしたが組み込みで`Clone`が実装されるようになりました。

### [`std::iter::Iterator::for_each`](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.for_each)

![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)

foreachします。

一応Rust 1.15.1では`.map(..).last()`で同様なことを行なえました。

```diff
-for x in XS
-    .iter()
+XS.iter()
     .filter(|&&x| p1(x))
     .map(|x| long_long_long_long_long_long_long_long_expr(x) + 1)
     .filter(|&x| p2(x))
-{
-    println!("{}", x);
-}
+    .for_each(|x| println!("{}", x));
```

### `std::mem::discriminant`

![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)

`enum T`のオブジェクトに対し、`T`のバリアントの種類について一意なオブジェクトを返します。

```diff
+use std::mem;
+
 enum Either<L, R> {
     Left(L),
     Right(R),
 }

 fn both_left<L, R>(a: Either<L, R>, b: Either<L, R>) -> bool {
-    matches!((a, b), (Either::Left(_), Either::Right(_)))
+    mem::discriminant(&a) == mem::discriminant(&b)
 }
```

### [`?`が`Option`に使えるようになった](https://github.com/rust-lang/rust/pull/42526)

![Minimum Rust Version: 1.22](https://img.shields.io/badge/Minimum%20Rust%20Version-1.22-brightgreen)

`if let Some(..) = .. { .. }`が何個もネストしているなら`?`に置き換えることでコードがシンプルになる場合があります。

```diff
 let f = || -> Option<i32> { unimplemented!() };
 let g = || -> Option<i32> { unimplemented!() };
 let h = || -> Option<i32> { unimplemented!() };
 let perform = |_: i32, _: i32, _: i32| unimplemented!();

-if let Some(x) = f() {
-    if let Some(y) = g() {
-        if let Some(z) = h() {
-            perform(x, y, z);
-        }
-    }
+if let Some((x, y, z)) = (|| {
+    let x = f()?;
+    let y = g()?;
+    let z = h()?;
+    Some((x, y, z))
+})() {
+    perform(x, y, z);
 }
```

- [The `?` operator for easier error handling - The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/rust-2018/error-handling-and-panics/the-question-mark-operator-for-easier-error-handling.html)
- [A Shortcut for Propagating Errors: the `?` Operator - Recoverable Errors with Result - The Rust Programming Language](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html?highlight=std::ops::Try#a-shortcut-for-propagating-errors-the--operator)

### [各マクロにtrailing commaが許されるように](https://github.com/rust-lang/rust/pull/48056)

![Minimum Rust Version: 1.23](https://img.shields.io/badge/Minimum%20Rust%20Version-1.23-brightgreen)
![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

```diff
 assert_eq!(
     long_long_long_long_long_long_expr(1),
-    long_long_long_long_long_long_expr(2)
+    long_long_long_long_long_long_expr(2),
 );
```

### `()`に`FromIterator<()>`, `Extend<()>`を実装

![Minimum Rust Version: 1.23](https://img.shields.io/badge/Minimum%20Rust%20Version-1.23-brightgreen)
![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)

ジェネリックなコレクション型を扱うときに<code>std::io::\{[Empty](https://doc.rust-lang.org/1.42.0/std/io/struct.Empty.html), [Sink](https://doc.rust-lang.org/1.42.0/std/io/struct.Sink.html)\}</code>のような感覚で使えるかもしれません。

```rust
use std::{
    iter::{self, FromIterator},
    marker::PhantomData,
};

let mut wrapper = CollectionWrapper::<(), ()>::new(iter::once(()));
wrapper.push(());

struct CollectionWrapper<T, C> {
    collection: C,
    phantom: PhantomData<fn() -> T>,
}

impl<T, C: FromIterator<T> + Extend<T>> CollectionWrapper<T, C> {
    fn new(iter: impl IntoIterator<Item = T>) -> Self {
        Self {
            collection: iter.into_iter().collect(),
            phantom: PhantomData,
        }
    }

    fn push(&mut self, item: T) {
        self.collection.extend(iter::once(item));
    }
}
```

### [`std::io::Cursor`](https://doc.rust-lang.org/1.42.0/std/io/struct.Cursor.html)にいくつかのトレイトを実装

- [`Cursor<&mut Vec<u8>>`に`Write`を実装](https://github.com/rust-lang/rust/pull/46830) ![Minimum Rust Version: 1.25](https://img.shields.io/badge/Minimum%20Rust%20Version-1.25-brightgreen)
- [`Cursor`に`Default`を実装](https://github.com/rust-lang/rust/pull/60234/) ![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen)
- [`Cursor`が`PartialEq`と`Eq`を継承](https://github.com/rust-lang/rust/pull/67233/) ![Minimum Rust Version: 1.42](https://img.shields.io/badge/Minimum%20Rust%20Version-1.42-brightgreen)

テスト関数をentry pointとしてデバッガでデバッグしたいとき等にこのような書き方をする場合があります。

```rust
use std::{
    io::{self, BufWriter, Read as _, Write},
    str::SplitAsciiWhitespace,
};

fn main() {
    let mut input = "".to_owned();
    io::stdin().read_to_string(&mut input).unwrap();

    let stdout = io::stdout();
    let mut stdout = BufWriter::new(stdout.lock());

    solve(input.split_ascii_whitespace(), &mut stdout);

    stdout.flush().unwrap();
}

fn solve(mut stdin: SplitAsciiWhitespace<'_>, mut stdout: impl Write) {
    macro_rules! read(($ty:ty) => (stdin.next().unwrap().parse::<$ty>().unwrap()));
    macro_rules! println(($($tt:tt)*) => (writeln!(stdout, $($tt)*).unwrap()));

    println!("Hello!");
}

#[cfg(test)]
mod tests {
    use std::{io::Cursor, str};

    #[test]
    fn test1() {
        test(INPUT, OUTPUT);

        static INPUT: &str = "";
        static OUTPUT: &str = "Hello!\n";
    }

    fn test(input: &str, output: &str) {
        let mut stdout = Cursor::new(vec![]);
        super::solve(input.split_ascii_whitespace(), &mut stdout);
        let stdout = str::from_utf8(stdout.get_ref()).unwrap();
        assert_eq!(stdout, output);
    }
}
```

このような用途で`Cursor`を使う場合に少し違った書き方ができるようになります。

### いくつかの型に対して`From`による変換が追加された

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)
![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)
![Minimum Rust Version: 1.21](https://img.shields.io/badge/Minimum%20Rust%20Version-1.21-brightgreen)
![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)
![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)
![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen)
![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen)

- [`for <T: Copy>`で`Box<[T]>`に`From<&'_ [T]>`を、`Box<str>`に`From<&'_ str>`を実装](https://github.com/rust-lang/rust/pull/39438)

    ```rust
    let _ = Box::<[u8]>::from(&b"foo"[..]);
    let _ = Box::<str>::from("foo");
    ```

- [`for <T>`で`Vec<T>`に`From<&mut T>`を実装](https://github.com/rust-lang/rust/pull/41530)

    ```rust
    let _ = Vec::from(&[42][..]); // `<Vec<i32> as From<&'_ [i32]>>::from`
    let _ = Vec::from(&mut [42][..]); // `<Vec<i32> as From<&'_ mut [i32]>>::from`
    ```
- [`Rc`と`Arc`が`From<&[T]> where T: Clone`, `From<str>`, `From<String>`, `From<Box<T>> where T: ?Sized`, `From<Vec<T>>`を実装](https://github.com/rust-lang/rust/pull/42565)

    ```rust
    use std::rc::Rc;

    let _ = Rc::<[i32]>::from(&[42][..]);
    let _ = Rc::<[i32]>::from(vec![42]);
    let _ = Rc::<str>::from("foo");
    let _ = Rc::<str>::from("foo".to_owned());
    let _ = Rc::<str>::from("foo".to_owned().into_boxed_str());
    ```

- [`usize`に`From<u16>`を、`isize`に`From<{u8, i16}>`を実装](https://github.com/rust-lang/rust/pull/49305)

    ```rust
    let _: usize = 0u16.into();

    let _: isize = 0u8.into();
    let _: isize = 0i16.into();
    ```

- [`{integer}`に`From<bool>`を実装](https://github.com/rust-lang/rust/pull/50554/)

    `if p { 1 } else { 0 }`を`i32::from(p)`と書けるようになります。
    逆はできません。(こちらは`x != 0`で良いですし)

    ```diff
    -f() + if p() { 1 } else { 0 }
    +f() + i64::from(p())
    ```

    ```diff
    -if p() {
    -    ans += 1;
    -}
    +ans += u32::from(p());
    ```

- [`Option::{as_ref, as_mut}`相当の変換を`From`で行なえるようになった](https://github.com/rust-lang/rust/pull/53218/)

    `Option<&'a T>`が`From<&'a Option<T>>`を、`Option<&'a mut T>`が`From<&'a mut Option<T>>`を実装するようになりました。

    ```rust
    let mut x: Option<i32> = unimplemented!();

    modify(&mut x);

    fn modify<'a>(x: impl Into<Option<&'a mut i32>>) {
        if let Some(x) = x.into() {
            *x += 1;
        }
    }
    ```

- `String`が`From<&String>`を実装

    ```diff
     let s = "hi".to_owned();
    -f(&*s);
    +f(&s);

     fn f(_: impl Into<String>) {
         todo!();
     }
    ```

### [`std::boxed::Box::leak`](https://doc.rust-lang.org/stable/std/boxed/struct.Box.html#method.leak)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

`Box<T>`のdropを放棄してリークし、`&'a T where T: 'a`にします。
つまり`T: 'static`のとき`&'static T`にできます。

[このような](https://qiita.com/tanakh/items/0ba42c7ca36cd29d0ac8)Rustの標準入力ヘルパーを書きたいとしましょう。
`str::split_(ascii_)whitespace`が使えそうですが、面倒なのが`Split(Ascii)Whitespace<'_>`の取り扱いです。
特にインタラクティブ問題の対応等でEOFまで待たずに行ごとに読みたいというときに困ります。
実際、パフォーマンスを損なわずに上手くやるには`unsafe`な手段を用いるか空白区切りの処理を自分で書くしかありませんでした。

`Box::leak`があれば`String`を`&'static str`にすることで、行ごとに読む標準入力スキャナも`unsafe`無しで簡潔に書けるようになります。

```rust
use std::{
    fmt::Debug,
    io::BufRead,
    str::{FromStr, SplitAsciiWhitespace},
};

pub struct LineScanner<R: BufRead> {
    rdr: R,
    words: SplitAsciiWhitespace<'static>,
}

impl<R: BufRead> LineScanner<R> {
    pub fn new(rdr: R) -> Self {
        Self {
            rdr,
            words: "".split_ascii_whitespace(),
        }
    }

    pub fn next_value<T: FromStr>(&mut self) -> T
    where
        T::Err: Debug,
    {
        loop {
            if let Some(word) = self.words.next() {
                break word.parse().unwrap();
            }
            let mut line = "".to_owned();
            self.rdr.read_line(&mut line).unwrap();
            if line.is_empty() {
                panic!("reached EOF");
            }
            self.words = Box::leak(line.into_boxed_str()).split_ascii_whitespace();
        }
    }
}
```

### [`std::option::Option::<&'_ mut _>::cloned`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.cloned)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

`Option<&T>`と同様に`Option<&mut T>`の中身を`clone`して`Option<T>`にします。

```rust
let mut xs = Some(vec![1, 2, 3]);
let xs: Option<&mut Vec<i32>> = xs.as_mut();
let _: Option<Vec<i32>> = xs.cloned();
```

### <code>std::collections::\{[btree\_map::Entry::and\_modify](https://doc.rust-lang.org/1.42.0/std/collections/btree_map/enum.Entry.html#method.and_modify), [hash\_map::Entry::and\_modify](https://doc.rust-lang.org/1.42.0/std/collections/hash_map/enum.Entry.html#method.and_modify)\}</code>

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

`Entry`が`Occupied`であるときに限り中身に変更を加え、`Vacant`のときは何もしないメソッドです。

```diff
 use std::{collections::HashMap, iter};

 let mut counter = iter::once((42, 1)).collect::<HashMap<_, _>>();
-if let Some(&v) = counter.get(&42) {
-    counter.insert(42, v + 1);
-}
+counter.entry(42).and_modify(|x| *x += 1);

 assert_eq!(counter[&42], 2);
```

### [`std::iter::FusedIterator`](https://doc.rust-lang.org/1.42.0/std/iter/trait.FusedIterator.html)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

「`.next()`で`None`が出たら打ち止め」であることを示す`Iterator`のサブセットです。

### <code>std::ops::\{[RangeInclusive](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeInclusive.html), [RangeToInclusive](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeToInclusive.html)\}</code>

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

[上記](#-inclusive_range-inclusive_range_syntax-dotdoteq_in_patterns)で紹介した`start..=end`と`..=end`に対応するinclusiveな範囲です。

### `rotate_left`, `rotate_right`

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)
![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen**)

- [`<[_]>::rotate_left`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rotate_left)
- [`<[_]>::rotate_right`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rotate_right)
- [`std::collections::VecDeque::rotate_left`](https://doc.rust-lang.org/1.42.0/std/collections/struct.VecDeque.html#method.rotate_left)
- [`std::collections::VecDeque::rotate_right`](https://doc.rust-lang.org/1.42.0/std/collections/struct.VecDeque.html#method.rotate_right)

左右にrotateします。

```rust
let mut xs = vec![1, 2, 3, 4, 5];
xs.rotate_left(1);
assert_eq!(xs, &[2, 3, 4, 5, 1]);
```

### <code>std::iter::DoubleEndedIterator::\{[rfind](https://doc.rust-lang.org/1.42.0/core/iter/trait.DoubleEndedIterator.html#method.rfind), [rfold](https://doc.rust-lang.org/1.42.0/core/iter/trait.DoubleEndedIterator.html#method.rfold), [try\_rfold](https://doc.rust-lang.org/1.42.0/core/iter/trait.DoubleEndedIterator.html#method.try_rfold), [nth\_back](https://doc.rust-lang.org/1.42.0/std/iter/trait.DoubleEndedIterator.html#method.nth_back)\}</code>

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)
![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

後ろから処理する<code>Iterator::\{[find](https://doc.rust-lang.org/1.42.0/core/iter/trait.Iterator.html#method.find), [fold](https://doc.rust-lang.org/1.42.0/core/iter/trait.Iterator.html#method.fold), [try\_fold](https://doc.rust-lang.org/1.42.0/core/iter/trait.Iterator.html#method.try_fold), [nth](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.nth)\}</code>です。

```rust
use std::ops::Add;

let a: i32 = unimplemented!();
let b: i32 = unimplemented!();
let c: i32 = unimplemented!();

let array = [a, b, c];

assert_eq!(array.iter().find(|&&x| x == c), Some(&2));
assert_eq!(array.iter().rfind(|&&x| x == c), Some(&2));

assert_eq!(array.iter().fold(0, Add::add), a + b + c);
assert_eq!(array.iter().rfold(0, Add::add), a + b + c);

assert_eq!(array.iter().nth(2), Some(&c));
assert_eq!(array.iter().nth_back(2), Some(&a));
```

### <code>std::collections::\{HashMap::\{[remove\_entry](https://doc.rust-lang.org/1.42.0/std/collections/struct.HashMap.html#method.remove_entry), [get\_key\_value](https://doc.rust-lang.org/1.42.0/std/collections/struct.HashMap.html#method.get_key_value)\}, [BTreeMap::get\_key\_value](https://doc.rust-lang.org/1.42.0/std/collections/struct.BTreeMap.html#method.get_key_value)\}</code>

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)
![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen**)

`Option<(&K, &V)>`や`Option<(K, V)>`が得られます。

`Vec`等の非`Copy`なキーを持っているときに役に立つかもしれません。

```rust
use std::collections::HashMap;

let mut map: HashMap<Vec<u8>, usize> = unimplemented!();

let _: Option<(&Vec<u8>, &usize)> = map.get_key_value(&b"foo"[..]);
let _: Option<(Vec<u8>, usize)> = map.remove_entry(&b"foo"[..]);
```

### [`std::option::Option::filter`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.filter)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)

中身がある条件を満たしていない`Some`を`None`にします。

```rust
use std::convert::Infallible;

assert_eq!(None::<Infallible>.filter(|_| false), None);
assert_eq!(None::<Infallible>.filter(|_| true), None);

assert_eq!(Some(2).filter(|n| n % 2 == 1), None);
assert_eq!(Some(3).filter(|n| n % 2 == 1), Some(3));
assert_eq!(Some(4).filter(|n| n % 2 == 1), None);
```

### `std::string::String::replace_range`

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)

`String`に対し、ある[範囲](https://doc.rust-lang.org/1.42.0/std/ops/trait.RangeBounds.html)を別の文字列で置き換えます。

```rust
let mut s = "aaaaa#bbbbb#ccccc".to_owned();

if let [i, j] = *(0..s.len())
    .filter(|&i| s.as_bytes()[i] == b'#')
    .collect::<Vec<_>>()
{
    s.replace_range(i..=j, "@");
}

assert_eq!(s, "aaaaa@ccccc");
```

### <code>\<\[\_\]\>::\{[rsplit](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rsplit), [rsplit\_mut](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rsplit_mut)\}</code>

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)

[`split`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.split), [`split_mut`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.split_mut)の逆順を得ます。

```rust
let s = b"foo|bar|baz"[..].to_owned();

assert_eq!(
    s.split(|&c| c == b'|').collect::<Vec<_>>(),
    &[b"foo", b"bar", b"baz"],
);

assert_eq!(
    s.rsplit(|&c| c == b'|').collect::<Vec<_>>(),
    &[b"baz", b"bar", b"foo"],
);
```

### [`<[_]>::swap_with_slice`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.swap_with_slice)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)

要素数が等しい2つのスライスの中身を入れかえます。

異なる場合、パニックします。

```rust
let mut xs = [1, 2, 3, 0, 0, 0];
let mut ys = [0, 0, 0, 4, 5, 6];

xs[..3].swap_with_slice(&mut ys[..3]);

assert_eq!(xs, [0, 0, 0, 0, 0, 0]);
assert_eq!(ys, [1, 2, 3, 4, 5, 6]);
```

```rust
let mut xs = vec![1, 2, 3, 10, 20, 30];

assert_eq!(xs.len() % 2, 0);

let mid = xs.len() / 2;
let (left, right) = xs.split_at_mut(mid);
left.swap_with_slice(right);

assert_eq!(xs, &[10, 20, 30, 1, 2, 3]);
```

### [`std::iter::Iterator::step_by`](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.step_by)

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

n個おきの要素を生み出すイテレータを生成します。

Pythonの`[start:end:step]`のようなことができます。

TODO

```rust
todo!("なんか良い例");
```

### <code>std::collections::\{[btree\_map::Entry::or\_default](https://doc.rust-lang.org/1.42.0/std/collections/btree_map/enum.Entry.html#method.or_default), [hash\_map::Entry::or\_default](https://doc.rust-lang.org/1.42.0/std/collections/hash_map/enum.Entry.html#method.or_default)\}</code>

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

`.or_insert_with(Default::defualt)`の短縮です。

```diff
 use std::collections::HashMap;

 let mut map: HashMap<i32, Vec<u8>> = unimplemented!();

-for ch in map.entry(42).or_insert_with(Vec::new) {
+for ch in map.entry(42).or_default() {
     modify(ch);
 }

 fn modify(_: &mut u8) {
     unimplemented!();
 }
```

### <code>std::fmt::\{[Formatter::align](https://doc.rust-lang.org/1.42.0/std/fmt/struct.Formatter.html#method.align), [Alignment](https://doc.rust-lang.org/1.42.0/std/fmt/enum.Alignment.html)\}</code>

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

`Debug`表記に凝りたければ...

### [`std::iter::repeat_with`](https://doc.rust-lang.org/1.42.0/std/iter/fn.repeat_with.html)

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

[`repeat`](https://doc.rust-lang.org/1.42.0/std/iter/fn.repeat.html)の`_with`版です。

```diff
+use std::iter;
+
 let gen_value = || -> i32 { unimplemented!() };
 let p = |_: i32| -> bool { unimplemented!() };

-let mut ans = vec![];
-loop {
-    let x = gen_value();
-    if p(x) {
-        ans.push(x);
-    } else {
-        break;
-    }
-}
-for ans in ans {
+for ans in iter::repeat_with(gen_value).take_while(|&x| p(x)) {
     println!("{}", ans);
 }
```

### `NonZero`-整数型

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)
![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

- [`std::num::NonZeroU8`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroU8.html)
- [`std::num::NonZeroU16`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroU16.html)
- [`std::num::NonZeroU32`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroU32.html)
- [`std::num::NonZeroU64`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroU64.html)
- [`std::num::NonZeroU128`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroU128.html)
- [`std::num::NonZeroUsize`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroUsize.html)
- [`std::num::NonZeroI8`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroI8.html)
- [`std::num::NonZeroI16`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroI16.html)
- [`std::num::NonZeroI32`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroI32.html)
- [`std::num::NonZeroI64`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroI64.html)
- [`std::num::NonZeroI128`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroI128.html)
- [`std::num::NonZeroIsize`](https://doc.rust-lang.org/1.42.0/std/num/struct.NonZeroIsize.html)

非`0`の整数型です。

`Option<_>`に対して最適化が行なわれます。

```diff
+use std::num::NonZeroUsize;
+
 let xs: &[i32] = unimplemented!();
-let size: usize = unimplemented!();
+let size: NonZeroUsize = unimplemented!();

-let outcome = if size > 0 {
-    *xs[..size].iter().max().expect("`size > 0`")
-} else {
-    unreachable!("多分0じゃないし大丈夫!");
-};
+let outcome = *xs[..size.get()]
+    .iter()
+    .max()
+    .expect("`size` is `NonZeroUsize`");
```

### [`std::slice::SliceIndex`](https://doc.rust-lang.org/1.42.0/std/slice/trait.SliceIndex.html)

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

`usize`や`Range<usize>`などスライスに対するindexを表わすトレイトです。

ただし1.44の現在でも各メソッドは安定化していないため、「構造体に含まれる`Vec`に直にアクセスし、その結果を返すメソッド」のような使い道しか無いと思われます。

### <code>std::slice::\{[from\_ref](https://doc.rust-lang.org/1.42.0/std/slice/fn.from_ref.html), [from\_mut](https://doc.rust-lang.org/1.42.0/std/slice/fn.from_mut.html)\}</code>

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen**)

単一の`&T`と`&mut T`から`&[T]`と`&mut [T]`を得ます。

それぞれ`unsafe { std::slice::from_raw_parts(x, 1) }`, `unsafe { std::slice::from_raw_parts_mut(x, 1) }`の短縮です。

```diff
+use std::slice;
+
 struct Struct {
-    value: [i32; 1],
+    value: i32,
 }

 impl Values for Struct {
     type Item = i32;

     fn values(&self) -> &[i32] {
-         &self.value
+         slice::from_ref(&self.value)
     }
 }

 trait Values {
     type Item;
     fn values(&self) -> &[Self::Item];
 }
```

### [`std::iter::Iterator::flatten`](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.flatten)

![Minimum Rust Version: 1.29](https://img.shields.io/badge/Minimum%20Rust%20Version-1.29-brightgreen**)

`.flat_map(|x| x)`の短縮です。

```diff
-    .flat_map(std::convert::identity)
+    .flatten()
```

### [`std::rc::Rc::downcast`](https://doc.rust-lang.org/1.42.0/std/rc/struct.Rc.html#method.downcast)

![Minimum Rust Version: 1.29](https://img.shields.io/badge/Minimum%20Rust%20Version-1.29-brightgreen**)

`Rc<dyn Trait>`をダウンキャストします。

### [`std::iter::Iterator::find_map`](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.find_map)

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen**)

`FnMut(_) -> Option<_>`を取り、最初の`Some`の要素を返します。

`.filter_map(f).next()`の短縮です。

```diff
-    .filter_map(f)
-    .next();
+    .find_map(f);
```

[`cilppy::unnecessary_filter_map`](https://rust-lang.github.io/rust-clippy/rust-1.42.0/index.html#unnecessary_filter_map)

### <code>str::\{[trim\_start](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.trim_start), [trim\_start\_matches](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.trim_start_matches), [trim\_end](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.trim_end), [trim\_end\_matches](https://doc.rust-lang.org/1.42.0/std/primitive.str.html#method.trim_end_matches)\}</code>

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen**)

それぞれ`str::{trim_left, trim_left_matches, trim_right, trim_right_matches}`のリネームです。

実装は同じですが古いものはdeprecatedになります。

### <code>\<\[\_\]\>::\{[chunks\_exact](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.chunks_exact), [chunks\_exact\_mut](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.chunks_exact_mut)\}</code>

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen**)

「最後の余り」を捨てる[`chunks`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.chunks), [`chunks_mut`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.chunks_mut)です。

```diff
-for chunk in xs[..xs.len() - xs.len() % 3].chunks(3) {
+for chunk in xs.chunks_exact(3) {
     f(chunk);
 }
```

### <code>\<\[\_\]\>::\{[rchunks](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rchunks), [rchunks\_mut](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rchunks_mut), [rchunks\_exact](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rchunks_exact), [rchunks\_exact\_mut](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.rchunks_exact_mut)\}</code>

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen**)

右側から取る`chunks_`です。

```diff
-for chunk in xs[xs.len() % 3..xs.len()].chunks(3).rev() {
+for chunk in xs.rchunks() {
     f(chunk);
 }
-f(&xs[..xs.len() % 3]);
```

### [`std::option::Option::replace`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.replace)

![Minimum Rust Version: 1.31](https://img.shields.io/badge/Minimum%20Rust%20Version-1.31-brightgreen**)

`std::mem::replace(option, Some(value))`の短縮です。

```rust
let mut x = Some(1);
assert_eq!(x.replace(2), Some(1));
assert_eq!(x, Some(2));

let mut x = None;
assert_eq!(x.replace(1), None);
assert_eq!(x, Some(1));
```

### [`std::dbg!`](https://doc.rust-lang.org/stable/std/macro.dbg.html)

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen**)

[`file!`](https://doc.rust-lang.org/stable/std/macro.file.html)と[`line!`](https://doc.rust-lang.org/stable/std/macro.line.html)と[`stringify!`](https://doc.rust-lang.org/stable/std/macro.stringify.html), `{:#?}`表記を並べたものを[`eprintln!`](https://doc.rust-lang.org/stable/std/macro.eprintln.html)します。

`format_args!`のように参照が取られるのではなく`(T) -> T`の関数のように振る舞うので、非`Copy`な値はそのまま持っていかれてしまいます。
これは式の中のある部分を`dbg!()`で囲う用途のためです。
非`Copy`な値のムーブを防ぐには、`deb(&expr)`としましょう。

またやっている事が事なので非常に遅いです。
release buildでも消えないのでループ内に残した場合、まず間違いなく`TLE`の原因になります。

```rust
let xs = vec![1, 2, 3];
dbg!(&xs);
```

```console
[src/main.rs:3] &xs = [
    1,
    2,
    3,
]
```

### [`std::convert::identity`](https://doc.rust-lang.org/1.42.0/std/convert/fn.identity.html)

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen**)

恒等関数です。

`|x| x`のかわりに使うことができます。

```diff
+use std::convert;

-perform(|x| x);
+perform(convert::identity);
```

### `resize_with`

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen**)

- [`std::vec::Vec::resize_with`](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.resize_with)
- [`std::collections::VecDeque_with`](https://doc.rust-lang.org/1.42.0/std/collections/struct.VecDeque.html#method.resize_with)

[`Vec::resize`](https://doc.rust-lang.org/1.42.0/std/vec/struct.Vec.html#method.resize), [`VecDeque::resize`](https://doc.rust-lang.org/1.42.0/std/collections/struct.VecDeque.html#method.resize)の`_with`版です。

```diff
-vec.resize(10, f());
+vec.resize_with(10, f);
```

### [`std::convert::Infallible`](https://doc.rust-lang.org/1.42.0/std/convert/enum.Infallible.html)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

インスタンスを持たない型です。

用途としては[`!`](https://doc.rust-lang.org/stable/std/primitive.never.html)の代用で、そのためいくつかのトレイトを実装しています。
[`never_type`](https://github.com/rust-lang/rust/issues/35121)が安定化されれば`!`のエイリアスとなる予定ですが、今まで幾度となく安定化が試みられてはrevertされ続けているので当分先かもしれません。

```rust
use std::{convert::Infallible, marker::PhantomData};

struct Marker<T>(Infallible, PhantomData<fn() -> T>);
```

```rust
use std::{convert::Infallible, str::FromStr};

enum Enum {
    A,
    B,
    Other(String),
}

impl FromStr for Enum {
    type Err = Infallible;

    fn from_str(s: &str) -> Result<Self, Infallible> {
        match s {
            "a" => Ok(Self::A),
            "b" => Ok(Self::B),
            s => Ok(Self::Other(s.to_owned())),
        }
    }
}
```

### <code>std::convert::\{[TryFrom](https://doc.rust-lang.org/1.42.0/std/convert/trait.TryFrom.html), [TryInto](https://doc.rust-lang.org/1.42.0/std/convert/trait.TryInto.html)\}</code>

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

[`From`](https://doc.rust-lang.org/1.42.0/std/convert/trait.From.html), [`Into`](https://doc.rust-lang.org/1.42.0/std/convert/trait.Into.html)の`try_`版です。

ジェネリックな整数型を変換するのに使えます。

```rust
use std::{
    convert::{TryFrom, TryInto},
    fmt,
};

fn f<T: TryFrom<i128> + TryInto<i128>>(x: T, y: T) -> T
where
    <T as TryFrom<i128>>::Error: fmt::Debug,
    <T as TryInto<i128>>::Error: fmt::Debug,
{
    let x = x.try_into().unwrap();
    let y = y.try_into().unwrap();
    return f(x, y).try_into().unwrap();

    fn f(x: i128, y: i128) -> i128 {
        unimplemented!();
    }
}
```

### [`std::iter::from_fn`](https://doc.rust-lang.org/1.42.0/std/iter/fn.from_fn.html)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

`FnMut() -> Option<T>`からイテレータを生成します。

```rust
todo!("なんか良い例");
```

### [`std::iter::successors`](https://doc.rust-lang.org/1.42.0/std/iter/fn.successors.html)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

`Option<T>`と`FnMut(&T) -> Option<T>`からイテレータを生成します。

```rust
todo!("なんか良い例");
```

### [`<[_]>::sort_by_cached_key`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_by_cached_key)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

それぞれの要素に対して一度しか関数を呼ばない[`sort_by_key`](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_by_key)です。

`ToString::to_string`等関数が重い場合に使えます。

### `{integer}::{checked_pow, saturating_pow, wrapping_pow, overflowing_pow}`

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen**)

それぞれ`{integer}::pow`の`checked_`, `saturating_`, `wrapping_`, `overflowing_`版です。

例えば以下の問題が簡単にできるようになります。

[第三回 アルゴリズム実技検定 - C - 等比数列](https://atcoder.jp/contests/past202005-open/tasks/past202005_c)

```rust
let a: u64 = unimplemented!();
let r: u64 = unimplemented!();
let n: u32 = unimplemented!();

let x = a.saturating_mul(r.saturating_pow(n - 1));
if x > 10u64.pow(9) {
    println!("large");
} else {
    println!("{}", x);
}
```

### `copysign`

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen**)

- [`f32::copysign`](https://doc.rust-lang.org/1.42.0/std/primitive.f32.html#method.copysign)
- [`f64::copysign`](https://doc.rust-lang.org/1.42.0/std/primitive.f64.html#method.copysign)

C++をはじめとした他の言語での同名な関数と同じく、片方の絶対値にもう片方の符号が付いた値を返します。

### [`std::cell::Ref::map_split`](https://doc.rust-lang.org/1.42.0/std/cell/struct.Ref.html#method.map_split)

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen**)

`FnOnce(&T) -> (&U, &T)`を通し、ある`Ref<'a T>`から`(Ref<'a, T>, Ref<'a, U>)`を得ます。

```rust
use std::cell::{Ref, RefCell};

let s = RefCell::new(b"user@pass"[..].to_owned());
let (user, pass) = Ref::map_split(s.borrow(), |s| {
    let words = s.splitn(2, |&c| c == b'@').collect::<Vec<_>>();
    (words[0], words[1])
});
```

### [`std::cell::RefCell::replace_with`](https://doc.rust-lang.org/1.42.0/std/cell/struct.RefCell.html#method.replace_with)

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen**)

[`replace`](https://doc.rust-lang.org/1.42.0/std/cell/struct.RefCell.html#method.replace)の`_with`版です。

### [`RangeFull`](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeFull.html)を除いた[`RangeBounds`](https://doc.rust-lang.org/1.42.0/std/ops/trait.RangeBounds.html)のインスタンスの`contains`

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen**)

- [`std::ops::Range::contains`](https://doc.rust-lang.org/1.42.0/std/ops/struct.Range.html#method.contains)
- [`std::ops::RangeFrom::contains`](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeFrom.html#method.contains)
- [`std::ops::RangeTo::contains`](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeTo.html#method.contains)
- [`std::ops::RangeInclusive::contains`](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeInclusive.html#method.contains)
- [`std::ops::RangeToInclusive::contains`](https://doc.rust-lang.org/1.42.0/std/ops/struct.RangeToInclusive.html#method.contains)

`l <= x && x < r`を`(l..r).contains(&x)`と書けるようになります。

`l..r`等の範囲自体を取り回すときに便利です。

```diff
 use std::ops::Range;

 let x: i32 = unimplemented!();
 let range: Range<i32> = unimplemented!();

-let p = range.start <= x && x < range.end;
+let p = range.contains(&x);
```

### `copied`

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen**)
![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen**)

- [`std::option::Option::copied`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.copied)
- [`std::iter::Iterator::copied`](https://doc.rust-lang.org/1.42.0/std/iter/trait.Iterator.html#method.copied)

`.cloned()`と同じ働きをしますが対象が[`Copy`](https://doc.rust-lang.org/1.42.0/std/marker/trait.Copy.html)に限定されていて、ディーブコピーしている感を出しません。

```diff
-    .cloned()
+    .copied()
     .collect::<Vec<_>>();
```

```diff
-    .map(|&x| x)
+    .copied()
     .collect::<Vec<_>>();
```

### [`std::cell::Cell::from_mut`](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.from_mut)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

`&mut T`から`&Cell<T>`を得ます。

```rust
use std::cell::Cell;

let mut x: i32 = unimplemented!();

let x_ref1 = Cell::from_mut(&mut x);
let x_ref2 = x_ref1.clone();
```

### [`std::cell::Cell::as_slice_of_cells`](https://doc.rust-lang.org/1.42.0/std/cell/struct.Cell.html#method.as_slice_of_cells)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

`&[Cell<T>]`から`&Cell<[T]>`を得ます。

```rust
use std::cell::Cell;

let x: i32 = unimplemented!();
let y: i32 = unimplemented!();
let z: i32 = unimplemented!();

let slice = &mut [x, y, z][..];
let slice = Cell::from_mut(slice).as_slice_of_cells();
let _: &[Cell<i32>] = slice;
```

### [`std::option::Option::xor`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.xor)

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

片方だけが`Some`であるときかつそのときに限り、その`Some`を返します。

```rust
assert_eq!(None::<i32>.xor(None), None);
assert_eq!(Some(1).xor(None), Some(1));
assert_eq!(None.xor(Some(2)), Some(2));
assert_eq!(Some(1).xor(Some(2)), None);
```

### `reverse_bits`

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

- [`{integer}::reverse_bits`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.reverse_bits)
- [`Wrapping::<{integer}>::reverse_bits`](https://doc.rust-lang.org/1.42.0/std/num/struct.Wrapping.html#method.reverse_bits)

ビットリバースを行ないます。

```rust
#![allow(clippy::unreadable_literal)]

let x = 0b00001011u8;
assert_eq!(x.reverse_bits(), 0b11010000);
```

### [`std::iter::{Peekable, Take}`に`DoubleEndedIterator`を実装](https://github.com/rust-lang/rust/pull/61457/)

![Minimum Rust Version: 1.38](https://img.shields.io/badge/Minimum%20Rust%20Version-1.38-brightgreen)

`.peekable()`や`.take()`したものから`.rev()`できるようになります。

```rust
let mut xs = xs.iter().peekable();
if **xs.peek().unwrap() < 10 {
    let a = xs.next().unwrap();
    let b = xs.rev().next().unwrap();
    println!("{}", a + b);
}
```

### `{,checked_, overflowing_, wrapping_}::euclid_{div, rem}`

![Minimum Rust Version: 1.38](https://img.shields.io/badge/Minimum%20Rust%20Version-1.38-brightgreen)

- [`{integer}::div_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.div_euclid)
- [`{integer}::checked_div_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.checked_div_euclid)
- [`{integer}::overflowing_div_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.overflowing_div_euclid)
- [`{integer}::wrapping_div_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.wrapping_div_euclid)
- [`{integer}::rem_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.rem_euclid)
- [`{integer}::checked_rem_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.checked_rem_euclid)
- [`{integer}::overflowing_rem_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.overflowing_rem_euclid)
- [`{integer}::wrapping_rem_euclid`](https://doc.rust-lang.org/1.42.0/std/primitive.i32.html#method.wrapping_rem_euclid)

余りが非負になるような形で行なう`/`と`%`です。

```rust
assert_eq!(-7 / 3, -2);
assert_eq!((-7i32).div_euclid(3), -3);
```

### <code>std::option::Option::\{[as\_deref](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.as_deref), [as\_deref\_mut](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.as_deref_mut)\}</code>

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

それぞれ`.as_ref().map(Deref::deref)`, `.as_mut().map(DerefMut::deref_mut)`の短縮です。

`&Option<Vec<T>>`を一発で`Option<&[T]>`にすることができます。

`None`と`Some(vec![])`が異なる意味を持ち、かつslice patternや文字列マッチで綺麗に処理できるといった場合に使えるでしょう。

```rust
assert_eq!(f({ None::<Vec<_>> }.as_deref()), 0);
assert_eq!(f({ Some(vec![]) }.as_deref()), 1);
assert_eq!(f({ Some(vec![0.0]) }.as_deref()), 2);

fn f(values: Option<&[f64]>) -> i32 {
    match values {
        None => 0,
        Some([]) => 1,
        Some([..]) => 2,
    }
}
```

### [`std::option::Option::flatten`](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.flatten)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

`Option<Option<T>>`を`Option<T>`にします。

`.and_then(std::convert::identity)`の短縮です。

```diff
 let x: Option<Option<i32>> = unimplemented!();
-let _: Option<i32> = x.and_then(std::convert::identity);
+let _: Option<i32> = x.flatten();
```

### [`std::mem::take`](https://doc.rust-lang.org/stable/std/mem/fn.take.html)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

`std::mem::replace(_, _Default::default())`の短縮です。

```rust
use std::mem;

let mut count = 42;
assert_eq!(mem::take(&mut count), 42);
assert_eq!(count, 0);
```

### [`std::todo!`](https://doc.rust-lang.org/1.42.0/std/macro.todo.html)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

`unimplemented!`のようなものです。
`unimplemented!`と使いわけることが推奨されています。

```rust
let on_one = || unimplemented!();
let on_two = || unimplemented!();

match k {
    1 => on_one(),
    2 => on_two(),
    _ => todo!(),
}
```

### [`format_args!`において`_`から始まるidentifierが許されるようになった](https://github.com/rust-lang/rust/pull/66847/)

![Minimum Rust Version: 1.41](https://img.shields.io/badge/Minimum%20Rust%20Version-1.41-brightgreen)

### <code>std::rc::Weak::\{[weak\_count](https://doc.rust-lang.org/stable/std/rc/struct.Weak.html#method.weak_count), [strong\_count](https://doc.rust-lang.org/stable/std/rc/struct.Weak.html#method.strong_count)\}</code>

![Minimum Rust Version: 1.41](https://img.shields.io/badge/Minimum%20Rust%20Version-1.41-brightgreen)

`std::rc::Weak`から弱参照と強参照のカウントを得られるようになります。

### <code>std::fmt::DebugMap::\{[key](https://doc.rust-lang.org/stable/std/fmt/struct.DebugMap.html#method.key), [value](https://doc.rust-lang.org/stable/std/fmt/struct.DebugMap.html#method.value)\}</code>

![Minimum Rust Version: 1.42](https://img.shields.io/badge/Minimum%20Rust%20Version-1.42-brightgreen)

`.entry(key, value)`のかわりに`.key(key).value(value)`と書けます。

用途としては`key`や`value`だけ別関数に切り出したいときでしょうか。
必要なとき以外は`entry`を使うことが推奨されています。

```diff
 use std::{collections::HashMap, fmt};

 struct ByteStringCounter(HashMap<Vec<u8>, usize>);

 impl fmt::Debug for ByteStringCounter {
     fn fmt(&self, fmt: &mut fmt::Formatter) -> fmt::Result {
         let mut fmt = fmt.debug_map();
         for (key, value) in &self.0 {
-            fmt.entry(&String::from_utf8_lossy(key), value);
+            fmt.key(&String::from_utf8_lossy(key)).value(value);
         }
         fmt.finish()
     }
 }
```

### [`std::matches!`](https://doc.rust-lang.org/stable/std/macro.matches.html)

![Minimum Rust Version: 1.42](https://img.shields.io/badge/Minimum%20Rust%20Version-1.42-brightgreen)

```rust
match $expression {
    $pattern if $guard => true,
    _ => false,
}
```

を

```rust
matches!($expression, $pattern if $guard)
```

と書けるようになります。

`Option`には[`map_or`](https://doc.rust-lang.org/stable/std/option/enum.Option.html#method.map_or)というのがありましたが、それ以外の構造では`match ..`か二重`if`にする必要がありました。

新しいRustならslice pattern等で使う機会が出てくると思います。

```diff
-let p = xs.len() == 3 && xs[0] == 1 && (xs[1] - xs[2]).abs() < 2;
+let p = matches!(*xs, [1, x, y] if (x - y).abs() < 2);
```

```diff
-let p = b'a' <= c && c <= b'z' || b'0' <= c && c <= b'9' || c == b'-' || c == b'_';
+let p = matches!(c, b'a'..=b'z' | b'0'..=b'9' | b'-' | b'_');
```

```diff
 enum Value {
     Int(i64),
     Float(f64),
     String(String),
 }

 impl Value {
     fn is_int(&self) -> bool {
-        match self {
-            Self::Int(_) => true,
-            _ => false,
-        }
+        matches!(self, Self::Int(_))
     }
 }
```

### TODO: 要る?

### The compiler's `dead_code` lint now accounts for type aliases.

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

### Uninhabitable enums (those without any variants) no longer permit wildcard match patterns

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

### std: Fix partial writes in `LineWriter`

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

### std: Clamp max read/write sizes on Unix

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

### [`std::result::Result::unwrap_or_default`](https://doc.rust-lang.org/1.42.0/std/result/enum.Result.html#method.unwrap_or_default)

![Minimum Rust Version: 1.16](https://img.shields.io/badge/Minimum%20Rust%20Version-1.16-brightgreen)

`.ok().unwrap_or_default()`の短縮です。

### [`Cell`が非`Copy`な型を格納できるようになった](https://github.com/rust-lang/rust/pull/39793)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

### [`String`に`FromIterator<&char>`を実装](https://github.com/rust-lang/rust/pull/40028)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

`Iterator<Item = char>`からは1.15.1でもできていました。

### [`std::result::Result::expect_err`](https://doc.rust-lang.org/1.42.0/std/result/enum.Result.html#method.expect_err)

![Minimum Rust Version: 1.17](https://img.shields.io/badge/Minimum%20Rust%20Version-1.17-brightgreen)

### [`impl Clone for SplitWhitespace`](https://github.com/rust-lang/rust/pull/41659)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

```diff
-let mut input = "foo bar baz\n".split_whitespace().peekable();
-let mut peek = || input.peek().copied();
+let mut input = "foo bar baz\n".split_whitespace();
+let peek = || input.clone().next();

 assert_eq!(peek(), Some("foo"));
 assert_eq!(input.next(), Some("foo"));
 assert_eq!(input.next(), Some("bar"));
 assert_eq!(input.next(), Some("baz"));
 assert_eq!(input.next(), None);
```

### [`std::process::Command::envs`](https://doc.rust-lang.org/1.42.0/std/process/struct.Command.html#method.envs)

![Minimum Rust Version: 1.19](https://img.shields.io/badge/Minimum%20Rust%20Version-1.19-brightgreen)

### [`{HashMap, BTreeMap}::{Keys, Values}`の`Debug`条件が緩くなった](https://github.com/rust-lang/rust/pull/42854)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### [unsizedなものが含まれるタプルに `Eq`, `Hash`, `Debug` etc.を実装](https://github.com/rust-lang/rust/pull/43011)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### [`std::cell::{Ref, RefMut}`に`Display`と`Debug`を実装](https://github.com/rust-lang/rust/pull/42822)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### [`impl Clone for DefaultHasher`](https://github.com/rust-lang/rust/pull/42799)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### [Fixed how `{f32, f64}::{is_sign_negative, is_sign_positive}` handles NaN.](https://github.com/rust-lang/rust/pull/42431)

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

そもそもNaN出たらおわりでは?

### `str::from_utf8_mut`

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### `str::{get, get_mut}`

![Minimum Rust Version: 1.20](https://img.shields.io/badge/Minimum%20Rust%20Version-1.20-brightgreen)

### [`{&mut dyn Hasher, Box<Hasher>}`に`Hashser`を実装](https://github.com/rust-lang/rust/pull/44015)

![Minimum Rust Version: 1.22](https://img.shields.io/badge/Minimum%20Rust%20Version-1.22-brightgreen)

### [Arbitrary `auto` traits are now permitted in trait objects](https://github.com/rust-lang/rust/pull/45772)

![Minimum Rust Version: 1.23](https://img.shields.io/badge/Minimum%20Rust%20Version-1.23-brightgreen)

### `std::panic::Location::column`

![Minimum Rust Version: 1.25](https://img.shields.io/badge/Minimum%20Rust%20Version-1.25-brightgreen)

### [`Debug`に指定子`x?`, `X?`を追加](https://github.com/rust-lang/rust/pull/48978)

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen)

### `std::fs::{read, read_to_string, write}`

![Minimum Rust Version: 1.26](https://img.shields.io/badge/Minimum%20Rust%20Version-1.26-brightgreen**)

### 関数とトレイトに`#[must_use]`を付けられるようになった (`fn_must_use`)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen)
![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

- [stabilize `#[must_use]` for functions and must-use comparison operators (RFC 1940) - Pull Request #48925 - rust-lang/rust](https://github.com/rust-lang/rust/pull/48925/)
- [Allow #\[must_use\] on traits - Pull Request #55663 - rust-lang/rust](https://github.com/rust-lang/rust/pull/55663/)

### [`Shl`, `ShlAssign`, `Shr`の`Rhs`がデフォルトで`Self`に](https://github.com/rust-lang/rust/pull/49630/)

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen)

### <code>std::iter::Iterator::\{[try\_fold](https://doc.rust-lang.org/1.42.0/core/iter/trait.Iterator.html#method.try_fold), [try\_for\_each](https://doc.rust-lang.org/1.42.0/core/iter/trait.Iterator.html#method.try_for_each)\}</code>

![Minimum Rust Version: 1.27](https://img.shields.io/badge/Minimum%20Rust%20Version-1.27-brightgreen**)

### [`format!`のエラーメッセージを改善](https://github.com/rust-lang/rust/pull/50610/)

![Minimum Rust Version: 1.28](https://img.shields.io/badge/Minimum%20Rust%20Version-1.28-brightgreen)

### [`BuildHasherDefault` now implements `PartialEq` and `Eq`](https://github.com/rust-lang/rust/pull/52402/)

![Minimum Rust Version: 1.29](https://img.shields.io/badge/Minimum%20Rust%20Version-1.29-brightgreen)

### [`Cell<[]>`などunsizedな型を`Cell`で包めるようになった](https://github.com/rust-lang/rust/pull/50494/)

![Minimum Rust Version: 1.29](https://img.shields.io/badge/Minimum%20Rust%20Version-1.29-brightgreen)

### `#[panic_handler]` (`panic_handler`)

![Minimum Rust Version: 1.30](https://img.shields.io/badge/Minimum%20Rust%20Version-1.30-brightgreen)

[`#[panic_handler]` does not work with std. - Issue #59222 - rust-lang/rust](https://github.com/rust-lang/rust/issues/59222)

### [You can now mark traits with `#[must_use]`](https://github.com/rust-lang/rust/pull/55663/)

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

### `Box<[T]>` now implements `FromIterator<T>`

![Minimum Rust Version: 1.32](https://img.shields.io/badge/Minimum%20Rust%20Version-1.32-brightgreen)

### <code>std::\{[option::Option::transpose](https://doc.rust-lang.org/1.42.0/std/option/enum.Option.html#method.transpose), [result::Result::transpose](https://doc.rust-lang.org/1.42.0/std/result/enum.Result.html#method.transpose)\}</code>

![Minimum Rust Version: 1.33](https://img.shields.io/badge/Minimum%20Rust%20Version-1.33-brightgreen**)

`Option<Result<T, E>>` <-> `Result<Option<T>, E>`の変換を行ないます。

### [`{:#?}`表記にtrailing commaが付くようになった](https://github.com/rust-lang/rust/pull/59076/)

### [`#[deprecated(note = "description")]`の短縮として`#[deprecated("description")]`と書けるようになった](https://github.com/rust-lang/rust/pull/58166/)

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen)

### Indexing a `str` is now generic over all types that implement `SliceIndex<str>`

![Minimum Rust Version: 1.34](https://img.shields.io/badge/Minimum%20Rust%20Version-1.34-brightgreen)

取り得る型は変わらないはず

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen)

### Removed the Read trait bounds on the `BufReader::{get_ref, get_mut, into_inner}` methods

![Minimum Rust Version: 1.35](https://img.shields.io/badge/Minimum%20Rust%20Version-1.35-brightgreen)

### [`HashMap`, `HashSet`の実装が置き換わり、高速になった](https://github.com/rust-lang/rust/pull/58623/)

![Minimum Rust Version: 1.36](https://img.shields.io/badge/Minimum%20Rust%20Version-1.36-brightgreen)

### `BufReader::buffer`, `BufWriter::buffer`

![Minimum Rust Version: 1.37](https://img.shields.io/badge/Minimum%20Rust%20Version-1.37-brightgreen**)

### [`#[deprecated]`がマクロに使えるようになった](https://github.com/rust-lang/rust/pull/62042/)

![Minimum Rust Version: 1.38](https://img.shields.io/badge/Minimum%20Rust%20Version-1.38-brightgreen)

### [`Rc<[T]>`に`FromIterator<T>`を実装](https://github.com/rust-lang/rust/pull/61953/)

![Minimum Rust Version: 1.38](https://img.shields.io/badge/Minimum%20Rust%20Version-1.38-brightgreen)

### [`#[non_exhaustive]` (`non_exhaustive`)](https://github.com/rust-lang/rust/pull/64639/)

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

### `Result::{map_or, map_or_else}`

![Minimum Rust Version: 1.40](https://img.shields.io/badge/Minimum%20Rust%20Version-1.40-brightgreen)

### [*Syntactically* permit visibilities on trait items & enum variants #66183 ](https://github.com/rust-lang/rust/pull/66183/)

![Minimum Rust Version: 1.41](https://img.shields.io/badge/Minimum%20Rust%20Version-1.41-brightgreen)
