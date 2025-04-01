**このページは誰でも編集できます。**

## 目次

- [2024-2025年環境に要望するクレート](#2024-2025年環境に要望するクレート)
    - [thiserror](#thiserror)
    - [statrs](#statrs)
    - [rand_xorshift](#rand_xorshift)
    - [rpds](#rpds)
    - [rand_xoshiro](#rand_xoshiro)
    - [primal](#primal)
- [2023年環境のクレート](#2023年環境のクレート)
    - [ac-library-rs](#ac-library-rs)
    - [once\_cell](#once_cell)
    - [static\_assertions](#static_assertions)
    - [varisat](#varisat)
    - [memoise](#memoise)
    - [argio](#argio)
    - [bitvec](#bitvec)
    - [counter](#counter)
    - [hashbag](#hashbag)
    - [pathfinding](#pathfinding)
    - [recur-fn](#recur-fn)
    - [indexing](#indexing)
    - [amplify](#amplify)
        - amplify\_derive
        - amplify\_num
    - [easy-ext](#easy-ext)
    - [multimap](#multimap)
    - [btreemultimap](#btreemultimap)
    - [bstr](#bstr)
    - [az](#az)
    - [glidesort](#glidesort)
    - [tap](#tap)
    - [omniswap](#omniswap)
    - [multiversion](#multiversion)
- [2020年環境のクレート](#2020年環境のクレート)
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
    - ~~[whiteread](#whiteread)~~
    - [rustc-hash](#rustc-hash)
    - [smallvec](#smallvec)

## 2024-2025年環境に要望するクレート

### thiserror

[![badge][thiserror-crate-badge-v]][thiserror-crate-latest]
[![badge][thiserror-crate-badge-docs]][thiserror-crate-docs]
[![badge][thiserror-crate-badge-l]][thiserror-crate-latest]
[![badge][thiserror-crate-badge-d]][thiserror-crate-latest]
[![badge][thiserror-crate-badge-stars]][thiserror-crate-stars]
[![badge][thiserror-crate-badge-open-issues]][thiserror-crate-open-issues]
[![badge][thiserror-crate-badge-open-pulls]][thiserror-crate-open-pulls]

##### Version

v2.0.12

##### Comment

- 自作ライブラリやスニペットのエラー処理を適切に実装することは重要です。コードの可読性や整備性の向上に寄与するだけでなく、アルゴリズム・データ構造を見つめ直す機会になるためです。とくにスニペットを提出コードに張り付ける場合、thiserrorによる実装を削除するのは手間です。(@ qdot3)

[thiserror-crate-latest]:              https://crates.io/crates/thiserror
[thiserror-crate-docs]:                https://docs.rs/thiserror
[thiserror-crate-stars]:               https://github.com/dtolnay/thiserror/stargazers
[thiserror-crate-open-issues]:         https://github.com/dtolnay/thiserror/issues
[thiserror-crate-open-pulls]:          https://github.com/dtolnay/thiserror/pulls
[thiserror-crate-badge-v]:             https://img.shields.io/crates/v/thiserror?label=latest
[thiserror-crate-badge-docs]:          https://docs.rs/thiserror/badge.svg
[thiserror-crate-badge-l]:             https://img.shields.io/crates/l/thiserror
[thiserror-crate-badge-d]:             https://img.shields.io/crates/d/thiserror
[thiserror-crate-badge-stars]:         https://img.shields.io/github/stars/dtolnay/thiserror?style=social
[thiserror-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/dtolnay/thiserror?style=social
[thiserror-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/dtolnay/thiserror?style=social

### statrs

[![badge][statrs-crate-badge-v]][statrs-crate-latest]
[![badge][statrs-crate-badge-docs]][statrs-crate-docs]
[![badge][statrs-crate-badge-l]][statrs-crate-latest]
[![badge][statrs-crate-badge-d]][statrs-crate-latest]
[![badge][statrs-crate-badge-stars]][statrs-crate-stars]
[![badge][statrs-crate-badge-open-issues]][statrs-crate-open-issues]
[![badge][statrs-crate-badge-open-pulls]][statrs-crate-open-pulls]

##### Version

v0.18.0

##### Comment

- 例えば、正規分布に従う乱数を出すのはrandでもできます。しかしながら、AHC推定ゲーにおいて必須である、正規分布の確率密度関数（PDF）や累積分布関数（CDF）を求めることは、randにはできません。上位陣は自作しています（AHC030-1位解法のコードを読んで確認済）が、このクレートを使うことで簡単に求められるようになります。 (@toast-uz)
- statrs v0.18.0 時点において、メンテナンス終了が宣言された [paste crate](https://github.com/dtolnay/paste) に依存している問題があります: [RUSTSEC-2024-0436 paste - no longer maintained](https://rustsec.org/advisories/RUSTSEC-2024-0436) (@mizar)

[statrs-crate-latest]:              https://crates.io/crates/statrs
[statrs-crate-docs]:                https://docs.rs/statrs
[statrs-crate-stars]:               https://github.com/statrs-dev/statrs/stargazers
[statrs-crate-open-issues]:         https://github.com/statrs-dev/statrs/issues
[statrs-crate-open-pulls]:          https://github.com/statrs-dev/statrs/pulls
[statrs-crate-badge-v]:             https://img.shields.io/crates/v/statrs?label=latest
[statrs-crate-badge-docs]:          https://docs.rs/statrs/badge.svg
[statrs-crate-badge-l]:             https://img.shields.io/crates/l/statrs
[statrs-crate-badge-d]:             https://img.shields.io/crates/d/statrs
[statrs-crate-badge-stars]:         https://img.shields.io/github/stars/statrs-dev/statrs?style=social
[statrs-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/statrs-dev/statrs?style=social
[statrs-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/statrs-dev/statrs?style=social

### rand_xorshift

[![badge][rand_xorshift-crate-badge-v]][rand_xorshift-crate-latest]
[![badge][rand_xorshift-crate-badge-docs]][rand_xorshift-crate-docs]
[![badge][rand_xorshift-crate-badge-l]][rand_xorshift-crate-latest]
[![badge][rand_xorshift-crate-badge-d]][rand_xorshift-crate-latest]
[![badge][rand_xorshift-crate-badge-stars]][rand_xorshift-crate-stars]
[![badge][rand_xorshift-crate-badge-open-issues]][rand_xorshift-crate-open-issues]
[![badge][rand_xorshift-crate-badge-open-pulls]][rand_xorshift-crate-open-pulls]

##### Version

v0.3.0

##### Comment

- [AHCで使いたいです (@NotLeonian)](https://discord.com/channels/1245258617582653553/1303621018358911076/1303701232388407337)

[rand_xorshift-crate-latest]:              https://crates.io/crates/rand_xorshift
[rand_xorshift-crate-docs]:                https://docs.rs/rand_xorshift
[rand_xorshift-crate-stars]:               https://github.com/rust-random/rngs/stargazers
[rand_xorshift-crate-open-issues]:         https://github.com/rust-random/rngs/issues
[rand_xorshift-crate-open-pulls]:          https://github.com/rust-random/rngs/pulls
[rand_xorshift-crate-badge-v]:             https://img.shields.io/crates/v/rand_xorshift?label=latest
[rand_xorshift-crate-badge-docs]:          https://docs.rs/rand_xorshift/badge.svg
[rand_xorshift-crate-badge-l]:             https://img.shields.io/crates/l/rand_xorshift
[rand_xorshift-crate-badge-d]:             https://img.shields.io/crates/d/rand_xorshift
[rand_xorshift-crate-badge-stars]:         https://img.shields.io/github/stars/rust-random/rngs?style=social
[rand_xorshift-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/rust-random/rngs?style=social
[rand_xorshift-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/rust-random/rngs?style=social


### rpds

[![badge][rpds-crate-badge-v]][rpds-crate-latest]
[![badge][rpds-crate-badge-docs]][rpds-crate-docs]
[![badge][rpds-crate-badge-l]][rpds-crate-latest]
[![badge][rpds-crate-badge-d]][rpds-crate-latest]
[![badge][rpds-crate-badge-stars]][rpds-crate-stars]
[![badge][rpds-crate-badge-open-issues]][rpds-crate-open-issues]
[![badge][rpds-crate-badge-open-pulls]][rpds-crate-open-pulls]

##### Version

v1.1.0

##### Comment

- [永続データ構造のライブラリです AHCで欲しくなったことが数回あります (@White-Green)](https://discord.com/channels/1245258617582653553/1303621018358911076/1303960412156461086)

[rpds-crate-latest]:              https://crates.io/crates/rpds
[rpds-crate-docs]:                https://docs.rs/rpds
[rpds-crate-stars]:               https://github.com/orium/rpds/stargazers
[rpds-crate-open-issues]:         https://github.com/orium/rpds/issues
[rpds-crate-open-pulls]:          https://github.com/orium/rpds/pulls
[rpds-crate-badge-v]:             https://img.shields.io/crates/v/rpds?label=latest
[rpds-crate-badge-docs]:          https://docs.rs/rpds/badge.svg
[rpds-crate-badge-l]:             https://img.shields.io/crates/l/rpds
[rpds-crate-badge-d]:             https://img.shields.io/crates/d/rpds
[rpds-crate-badge-stars]:         https://img.shields.io/github/stars/orium/rpds?style=social
[rpds-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/orium/rpds?style=social
[rpds-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/orium/rpds?style=social


### rand_xoshiro

[![badge][rand_xoshiro-crate-badge-v]][rand_xoshiro-crate-latest]
[![badge][rand_xoshiro-crate-badge-docs]][rand_xoshiro-crate-docs]
[![badge][rand_xoshiro-crate-badge-l]][rand_xoshiro-crate-latest]
[![badge][rand_xoshiro-crate-badge-d]][rand_xoshiro-crate-latest]
[![badge][rand_xoshiro-crate-badge-stars]][rand_xoshiro-crate-stars]
[![badge][rand_xoshiro-crate-badge-open-issues]][rand_xoshiro-crate-open-issues]
[![badge][rand_xoshiro-crate-badge-open-pulls]][rand_xoshiro-crate-open-pulls]

##### Version

v0.6.0

##### Comment

- `rand_xorshift` と同様に小型の乱数生成器
- ただし、同じアルゴリズムの乱数生成器は既に `rand::rngs::SmallRng` から利用可能 https://docs.rs/rand/latest/rand/rngs/struct.SmallRng.html
- 既に`im-rc`から`rand_xoshiro`へのライブラリ依存が存在するため、導入の負担はほぼ無い (@mizar)

[rand_xoshiro-crate-latest]:              https://crates.io/crates/rand_xoshiro
[rand_xoshiro-crate-docs]:                https://docs.rs/rand_xoshiro
[rand_xoshiro-crate-stars]:               https://github.com/rust-random/rngs/stargazers
[rand_xoshiro-crate-open-issues]:         https://github.com/rust-random/rngs/issues
[rand_xoshiro-crate-open-pulls]:          https://github.com/rust-random/rngs/pulls
[rand_xoshiro-crate-badge-v]:             https://img.shields.io/crates/v/rand_xoshiro?label=latest
[rand_xoshiro-crate-badge-docs]:          https://docs.rs/rand_xoshiro/badge.svg
[rand_xoshiro-crate-badge-l]:             https://img.shields.io/crates/l/rand_xoshiro
[rand_xoshiro-crate-badge-d]:             https://img.shields.io/crates/d/rand_xoshiro
[rand_xoshiro-crate-badge-stars]:         https://img.shields.io/github/stars/rust-random/rngs?style=social
[rand_xoshiro-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/rust-random/rngs?style=social
[rand_xoshiro-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/rust-random/rngs?style=social

### primal

[![badge][primal-crate-badge-v]][primal-crate-latest]
[![badge][primal-crate-badge-docs]][primal-crate-docs]
[![badge][primal-crate-badge-l]][primal-crate-latest]
[![badge][primal-crate-badge-d]][primal-crate-latest]
[![badge][primal-crate-badge-stars]][primal-crate-stars]
[![badge][primal-crate-badge-open-issues]][primal-crate-open-issues]
[![badge][primal-crate-badge-open-pulls]][primal-crate-open-pulls]

##### Version

v0.3.3

##### Comment

- [素数のライブラリが欲しいです (@Nanashi.)](https://discord.com/channels/1245258617582653553/1303621018358911076/1342619542760718367)

[primal-crate-latest]:              https://crates.io/crates/primal
[primal-crate-docs]:                https://docs.rs/primal
[primal-crate-stars]:               https://github.com/huonw/primal/stargazers
[primal-crate-open-issues]:         https://github.com/huonw/primal/issues
[primal-crate-open-pulls]:          https://github.com/huonw/primal/pulls
[primal-crate-badge-v]:             https://img.shields.io/crates/v/primal?label=latest
[primal-crate-badge-docs]:          https://docs.rs/primal/badge.svg
[primal-crate-badge-l]:             https://img.shields.io/crates/l/primal
[primal-crate-badge-d]:             https://img.shields.io/crates/d/primal
[primal-crate-badge-stars]:         https://img.shields.io/github/stars/huonw/primal?style=social
[primal-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/huonw/primal?style=social
[primal-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/huonw/primal?style=social

## 2023年環境のクレート

### ac-library-rs

[![badge][ac-library-rs-crate-badge-v]][ac-library-rs-crate-latest]
[![badge][ac-library-rs-crate-badge-docs]][ac-library-rs-crate-docs]
[![badge][ac-library-rs-crate-badge-l]][ac-library-rs-crate-latest]
[![badge][ac-library-rs-crate-badge-d]][ac-library-rs-crate-latest]
[![badge][ac-library-rs-crate-badge-stars]][ac-library-rs-crate-stars]
[![badge][ac-library-rs-crate-badge-open-issues]][ac-library-rs-crate-open-issues]
[![badge][ac-library-rs-crate-badge-open-pulls]][ac-library-rs-crate-open-pulls]

##### Version

v0.1.1 -> **(git)**

##### Comment

- ac-libraryのRust実装。 (@qryxip)

- [本家ACLへの追従][ac-library-rs-crate-issue-91]、バグ修正、API改善、[ドキュメント整備][ac-library-rs-crate-issue-75]等色々やるべきだったが、全く手が回らずアップデートを迎えてしまった。 (@qryxip)

    これを見ている方は是非手を貸して欲しい... issue作るだけだったりPRに横からapprove出すだけでも十分な助けになる。

- 2021年2月に[#89](https://github.com/rust-lang-ja/ac-library-rs/pull/89)をマージして以降も、破壊的変更も含めて色々変更がある。 (@qryxip)

    例えば"crate name"が`ac_library`になった。後でGitHub ReleasesなりCHANGELOGなりにちゃんと書く。

[ac-library-rs-crate-latest]:              https://crates.io/crates/ac-library-rs
[ac-library-rs-crate-docs]:                https://docs.rs/ac-library-rs
[ac-library-rs-crate-stars]:               https://github.com/rust-lang-ja/ac-library-rs/stargazers
[ac-library-rs-crate-open-issues]:         https://github.com/rust-lang-ja/ac-library-rs/issues
[ac-library-rs-crate-open-pulls]:          https://github.com/rust-lang-ja/ac-library-rs/pulls
[ac-library-rs-crate-badge-v]:             https://img.shields.io/crates/v/ac-library-rs?label=latest
[ac-library-rs-crate-badge-docs]:          https://docs.rs/ac-library-rs/badge.svg
[ac-library-rs-crate-badge-l]:             https://img.shields.io/crates/l/ac-library-rs
[ac-library-rs-crate-badge-d]:             https://img.shields.io/crates/d/ac-library-rs
[ac-library-rs-crate-badge-stars]:         https://img.shields.io/github/stars/rust-lang-ja/ac-library-rs?style=social
[ac-library-rs-crate-badge-open-issues]:   https://img.shields.io/github/issues-raw/rust-lang-ja/ac-library-rs?style=social
[ac-library-rs-crate-badge-open-pulls]:    https://img.shields.io/github/issues-pr-raw/rust-lang-ja/ac-library-rs?style=social

[ac-library-rs-crate-issue-91]: https://github.com/rust-lang-ja/ac-library-rs/issues/91
[ac-library-rs-crate-issue-75]: https://github.com/rust-lang-ja/ac-library-rs/issues/75
[ac-library-rs-crate-pr-89]:    https://github.com/rust-lang-ja/ac-library-rs/pull/89

### once\_cell

[![badge][once-cell-crate-badge-v]][once-cell-crate-latest]
[![badge][once-cell-crate-badge-docs]][once-cell-crate-docs]
[![badge][once-cell-crate-badge-l]][once-cell-crate-latest]
[![badge][once-cell-crate-badge-d]][once-cell-crate-latest]
[![badge][once-cell-crate-badge-stars]][once-cell-crate-stars]
[![badge][once-cell-crate-badge-open-issues]][once-cell-crate-open-issues]

##### Version

v1.17.1 -> **v1.20.2**

##### Comment

- lazy\_staticと同じく、グローバル変数を定義できる。 (@qryxip)

    ```rust
    use std::{collections::HashSet, sync::Mutex};

    use once_cell::sync::Lazy;

    static SET: Lazy<Mutex<HashSet<i32>>> = Lazy::new(|| Mutex::new([0, 1, 2].into()));
    ```

- 2020年環境で導入された[lazy\_static](#lazy_static)よりも今はこちらの方が使われているはず。また今標準ライブラリに入りかけている。 (@qryxip)

- とはいえ今は`Mutex`がconst文脈で用意できたりするので、利用する機会は減ってるかもしれない。 (@qryxip)

    ```rust
    use std::{collections::BTreeSet, sync::Mutex};

    // 中身を入れるのは非const文脈じゃないと無理
    SET.lock().unwrap().extend([0, 1, 2]);

    static SET: Mutex<BTreeSet<i32>> = Mutex::new(BTreeSet::new());
    ```

[once-cell-crate-latest]:            https://crates.io/crates/once_cell
[once-cell-crate-docs]:              https://docs.rs/once_cell
[once-cell-crate-stars]:             https://github.com/matklad/once_cell/stargazers
[once-cell-crate-open-issues]:       https://github.com/matklad/once_cell/issues
[once-cell-crate-badge-v]:           https://img.shields.io/crates/v/once_cell?label=latest
[once-cell-crate-badge-docs]:        https://docs.rs/once_cell/badge.svg
[once-cell-crate-badge-l]:           https://img.shields.io/crates/l/once_cell
[once-cell-crate-badge-d]:           https://img.shields.io/crates/d/once_cell
[once-cell-crate-badge-stars]:       https://img.shields.io/github/stars/matklad/once_cell?style=social
[once-cell-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/matklad/once_cell?style=social

### static\_assertions

[![badge][static-assertions-crate-badge-v]][static-assertions-crate-latest]
[![badge][static-assertions-crate-badge-docs]][static-assertions-crate-docs]
[![badge][static-assertions-crate-badge-l]][static-assertions-crate-latest]
[![badge][static-assertions-crate-badge-d]][static-assertions-crate-latest]
[![badge][static-assertions-crate-badge-stars]][static-assertions-crate-stars]
[![badge][static-assertions-crate-badge-open-issues]][static-assertions-crate-open-issues]

##### Version

v1.1.0 -> **v1.1.0**

##### Comment

- 型の性質やconst文脈での真偽値を、コンパイル時にassertできる。 (@qryxip)

    ```rust
    use static_assertions::{assert_impl_all, const_assert_eq};

    // u16はusizeに変換可能である
    assert_impl_all!(u16: Into<usize>);

    // 1+1=2である
    const_assert_eq!(1 + 1, 2);
    ```

- その性質上手元でさえ動けばいいので、AtCoder側に入れなくてもこうすればいいのでは?と思わなくもない。 (@qryxip)

    ```rust
    // 手元のコードエディタではエラーがちゃんと出て、かつAtCoder側でcargo buildするときは無視される
    #[cfg(test)]
    const _: () = {
        use static_assertions::{assert_impl_all, const_assert_eq};

        // u16はusizeに変換可能である
        assert_impl_all!(u16: Into<usize>);

        // 1+1=2である
        const_assert_eq!(1 + 1, 2);
    };
    ```

[static-assertions-crate-latest]:            https://crates.io/crates/static_assertions
[static-assertions-crate-docs]:              https://docs.rs/static_assertions
[static-assertions-crate-stars]:             https://github.com/nvzqz/static-assertions-rs/stargazers
[static-assertions-crate-open-issues]:       https://github.com/nvzqz/static-assertions-rs/issues
[static-assertions-crate-badge-v]:           https://img.shields.io/crates/v/static_assertions?label=latest
[static-assertions-crate-badge-docs]:        https://docs.rs/static_assertions/badge.svg
[static-assertions-crate-badge-l]:           https://img.shields.io/crates/l/static_assertions
[static-assertions-crate-badge-d]:           https://img.shields.io/crates/d/static_assertions
[static-assertions-crate-badge-stars]:       https://img.shields.io/github/stars/nvzqz/static-assertions-rs?style=social
[static-assertions-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/nvzqz/static-assertions-rs?style=social

### varisat

[![badge][varisat-crate-badge-v]][varisat-crate-latest]
[![badge][varisat-crate-badge-docs]][varisat-crate-docs]
[![badge][varisat-crate-badge-l]][varisat-crate-latest]
[![badge][varisat-crate-badge-d]][varisat-crate-latest]
[![badge][varisat-crate-badge-stars]][varisat-crate-stars]
[![badge][varisat-crate-badge-open-issues]][varisat-crate-open-issues]

##### Version

v0.2.2 -> **v0.2.2**

##### Comment

- SATソルバー。 (@qryxip)
- まあ一応提案するだけした方がいいかもしれない? (@qryxip)

[varisat-crate-latest]:            https://crates.io/crates/varisat
[varisat-crate-docs]:              https://docs.rs/varisat
[varisat-crate-stars]:             https://github.com/jix/varisat/stargazers
[varisat-crate-open-issues]:       https://github.com/jix/varisat/issues
[varisat-crate-badge-v]:           https://img.shields.io/crates/v/varisat?label=latest
[varisat-crate-badge-docs]:        https://docs.rs/varisat/badge.svg
[varisat-crate-badge-l]:           https://img.shields.io/crates/l/varisat
[varisat-crate-badge-d]:           https://img.shields.io/crates/d/varisat
[varisat-crate-badge-stars]:       https://img.shields.io/github/stars/jix/varisat?style=social
[varisat-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/jix/varisat?style=social

### memoise

[![badge][memoise-crate-badge-v]][memoise-crate-latest]
[![badge][memoise-crate-badge-docs]][memoise-crate-docs]
[![badge][memoise-crate-badge-l]][memoise-crate-latest]
[![badge][memoise-crate-badge-d]][memoise-crate-latest]
[![badge][memoise-crate-badge-stars]][memoise-crate-stars]
[![badge][memoise-crate-badge-open-issues]][memoise-crate-open-issues]

##### Version

v0.3.2 -> **v0.3.2**

##### Comment

- @tanakh氏製の、競プロ用途に特化したメモ化ライブラリ。 (@qryxip)
    - [氏のブログ記事][memoise-crate-hatenablog]
- [cached][memoise-crate-cached]がよくメンテされているようだが、上記のブログの通りAtCoderには向かないかもしれない。 (@qryxip)

[memoise-crate-latest]:            https://crates.io/crates/memoise
[memoise-crate-docs]:              https://docs.rs/memoise
[memoise-crate-stars]:             https://github.com/tanakh/memoise/stargazers
[memoise-crate-open-issues]:       https://github.com/tanakh/memoise/issues
[memoise-crate-badge-v]:           https://img.shields.io/crates/v/memoise?label=latest
[memoise-crate-badge-docs]:        https://docs.rs/memoise/badge.svg
[memoise-crate-badge-l]:           https://img.shields.io/crates/l/memoise
[memoise-crate-badge-d]:           https://img.shields.io/crates/d/memoise
[memoise-crate-badge-stars]:       https://img.shields.io/github/stars/tanakh/memoise?style=social
[memoise-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/tanakh/memoise?style=social

[memoise-crate-hatenablog]: https://tanakh.hatenablog.com/entry/2020/02/01/160442
[memoise-crate-cached]:     https://docs.rs/crate/cached

### argio

[![badge][argio-crate-badge-v]][argio-crate-latest]
[![badge][argio-crate-badge-docs]][argio-crate-docs]
[![badge][argio-crate-badge-l]][argio-crate-latest]
[![badge][argio-crate-badge-d]][argio-crate-latest]
[![badge][argio-crate-badge-stars]][argio-crate-stars]
[![badge][argio-crate-badge-open-issues]][argio-crate-open-issues]

##### Version

v0.2.0 -> **v0.2.0**

##### Comment

- @tanakh氏製の、競プロ用標準入出力ライブラリ。 (@qryxip)
    - [氏のブログ記事][argio-crate-qiita]
- 今のRust Analyzerならproconioの補完も十分にできるため、相対的な重要性は下がっている気はする。 (@qryxip)

[argio-crate-latest]:            https://crates.io/crates/argio
[argio-crate-docs]:              https://docs.rs/argio
[argio-crate-stars]:             https://github.com/tanakh/argio/stargazers
[argio-crate-open-issues]:       https://github.com/tanakh/argio/issues
[argio-crate-badge-v]:           https://img.shields.io/crates/v/argio?label=latest
[argio-crate-badge-docs]:        https://docs.rs/argio/badge.svg
[argio-crate-badge-l]:           https://img.shields.io/crates/l/argio
[argio-crate-badge-d]:           https://img.shields.io/crates/d/argio
[argio-crate-badge-stars]:       https://img.shields.io/github/stars/tanakh/argio?style=social
[argio-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/tanakh/argio?style=social

[argio-crate-qiita]: https://qiita.com/tanakh/items/73114d3c8402e90912b4

### bitvec

[![badge][bitvec-crate-badge-v]][bitvec-crate-latest]
[![badge][bitvec-crate-badge-docs]][bitvec-crate-docs]
[![badge][bitvec-crate-badge-l]][bitvec-crate-latest]
[![badge][bitvec-crate-badge-d]][bitvec-crate-latest]
[![badge][bitvec-crate-badge-stars]][bitvec-crate-stars]
[![badge][bitvec-crate-badge-open-issues]][bitvec-crate-open-issues]

##### Version

v1.0.1 -> **v1.0.1**

##### Comments

- [fixedbitset](#fixedbitset)や[bitset-fixed](#bitset-fixed)と比べてGitHubのStarが多く、機能も充実している。(@falrnd)

- fixedbitsetを置き換えるものではないと思う。bitvecは`Vec<bool>`のように振る舞い、fixedbitsetは`BTreeSet<usize>`のように振る舞う。(@qryxip)

- `[bool]`/`Vec<bool>`のように振る舞う型を提供する。 (@qryxip)

    整数をビット列として挿入することもできる。

    ```rust
    use bitvec::prelude::*;

    let mut bits = bitvec![u8, Msb0;];

    bits.extend(0b00010101u8.view_bits::<Lsb0>());
    bits.push(true);

    assert_eq!(
        bits.into_iter().map(u8::from).collect::<Vec<_>>(),
        [1, 0, 1, 0, 1, 0, 0, 0, 1],
    );
    //   ^^^^^^^^^^^^^^^^^^^^^^  ^
    //   0b00010101              true
    ```

[bitvec-crate-latest]:            https://crates.io/crates/bitvec
[bitvec-crate-docs]:              https://docs.rs/bitvec
[bitvec-crate-stars]:             https://github.com/ferrilab/bitvec/stargazers
[bitvec-crate-open-issues]:       https://github.com/ferrilab/bitvec/issues
[bitvec-crate-badge-v]:           https://img.shields.io/crates/v/bitvec?label=latest
[bitvec-crate-badge-docs]:        https://docs.rs/bitvec/badge.svg
[bitvec-crate-badge-l]:           https://img.shields.io/crates/l/bitvec
[bitvec-crate-badge-d]:           https://img.shields.io/crates/d/bitvec
[bitvec-crate-badge-stars]:       https://img.shields.io/github/stars/ferrilab/bitvec?style=social
[bitvec-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/ferrilab/bitvec?style=social

### counter

[![badge][counter-crate-badge-v]][counter-crate-latest]
[![badge][counter-crate-badge-docs]][counter-crate-docs]
[![badge][counter-crate-badge-l]][counter-crate-latest]
[![badge][counter-crate-badge-d]][counter-crate-latest]
[![badge][counter-crate-badge-stars]][counter-crate-stars]
[![badge][counter-crate-badge-open-issues]][counter-crate-open-issues]

##### Version

v0.5.7 -> **v0.6.0**

##### Comments

- Pythonの`collections.Counter`のようなものを提供する。 (@qryxip)


    ```rust
    use counter::Counter;

    let mut counts = Counter::<_>::new();

    counts += *b"abbccc";
    counts[&b'd'] += 4;

    assert_eq!(counts[&b'a'], 1);
    assert_eq!(counts[&b'b'], 2);
    assert_eq!(counts[&b'c'], 3);
    assert_eq!(counts[&b'd'], 4);

    assert_eq!(
        counts.most_common_ordered(),
        [(b'd', 4), (b'c', 3), (b'b', 2), (b'a', 1)],
    );
    ```

    ```rust
    use counter::Counter;

    let counts1 = (*b"abc").into_iter().collect::<Counter<_>>();
    let counts2 = (*b"cde").into_iter().collect::<Counter<_>>();

    assert_eq!(
        (counts1.clone() + counts2.clone()).into_map(),
        [(b'a', 1), (b'b', 1), (b'c', 2), (b'd', 1), (b'e', 1)].into(),
    );
    assert_eq!(
        (counts1 - counts2).into_map(),
        [(b'a', 1), (b'b', 1)].into(),
    );
    ```

- 2020年の時は`__getitem__`/`__setitem__`にあたる操作ができない、それほど有名ではないという2つの理由で提案から外したが、前者は私が実装し、後者についてはいつの間にかめちゃくちゃ使われるようになっていた。 (@qryxip)

[counter-crate-latest]:            https://crates.io/crates/counter
[counter-crate-docs]:              https://docs.rs/counter
[counter-crate-stars]:             https://github.com/coriolinus/counter-rs/stargazers
[counter-crate-open-issues]:       https://github.com/coriolinus/counter-rs/issues
[counter-crate-badge-v]:           https://img.shields.io/crates/v/counter?label=latest
[counter-crate-badge-docs]:        https://docs.rs/counter/badge.svg
[counter-crate-badge-l]:           https://img.shields.io/crates/l/counter
[counter-crate-badge-d]:           https://img.shields.io/crates/d/counter
[counter-crate-badge-stars]:       https://img.shields.io/github/stars/coriolinus/counter-rs?style=social
[counter-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/coriolinus/counter-rs?style=social

### hashbag

[![badge][hashbag-crate-badge-v]][hashbag-crate-latest]
[![badge][hashbag-crate-badge-docs]][hashbag-crate-docs]
[![badge][hashbag-crate-badge-l]][hashbag-crate-latest]
[![badge][hashbag-crate-badge-d]][hashbag-crate-latest]
[![badge][hashbag-crate-badge-stars]][hashbag-crate-stars]
[![badge][hashbag-crate-badge-open-issues]][hashbag-crate-open-issues]

##### Version

v0.1.11 -> **v0.1.12**

##### Comments

- C++の`std::unordered_multiset`にあたるものを提供する。 (@qryxip)

    ```rust
    use hashbag::HashBag;

    let mut bag = HashBag::new();

    bag.insert(b'a');
    bag.insert(b'b');
    bag.insert(b'b');
    ```

- `BTreeMap<T, usize>`などで頑張ることもできるが、結構手間であるためコンテスト後によく悲鳴が聞こえた記憶がある。 (@qryxip)

- hashbagと下記の[multimap](#multimap)と[btreemultimap](#btreemultimap)はすべて作者が別。

[hashbag-crate-latest]:            https://crates.io/crates/hashbag
[hashbag-crate-docs]:              https://docs.rs/hashbag
[hashbag-crate-stars]:             https://github.com/jonhoo/hashbag/stargazers
[hashbag-crate-open-issues]:       https://github.com/jonhoo/hashbag/issues
[hashbag-crate-badge-v]:           https://img.shields.io/crates/v/hashbag?label=latest
[hashbag-crate-badge-docs]:        https://docs.rs/hashbag/badge.svg
[hashbag-crate-badge-l]:           https://img.shields.io/crates/l/hashbag
[hashbag-crate-badge-d]:           https://img.shields.io/crates/d/hashbag
[hashbag-crate-badge-stars]:       https://img.shields.io/github/stars/jonhoo/hashbag?style=social
[hashbag-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/jonhoo/hashbag?style=social

### pathfinding

[![badge][pathfinding-crate-badge-v]][pathfinding-crate-latest]
[![badge][pathfinding-crate-badge-docs]][pathfinding-crate-docs]
[![badge][pathfinding-crate-badge-l]][pathfinding-crate-latest]
[![badge][pathfinding-crate-badge-d]][pathfinding-crate-latest]
[![badge][pathfinding-crate-badge-stars]][pathfinding-crate-stars]
[![badge][pathfinding-crate-badge-open-issues]][pathfinding-crate-open-issues]

##### Version

v4.2.1 -> **v4.13.0**

##### Comments

- グラフ関係のアルゴリズムを提供する。 (@qryxip)

    ```rust
    #[rustfmt::skip]
    let maze = [
        b"0111111",
        b"1#1###1",
        b"1#1#111",
        b"1#1#1##",
        b"1#91110",
    ];

    let h = maze.len();
    let w = maze[0].len();

    let (path, cost) = pathfinding::directed::dijkstra::dijkstra::<(usize, usize), _, _, _, _>(
        &(0, 0),
        |&(i, j)| {
            [(0, -1), (0, 1), (-1, 0), (1, 0)]
                .into_iter()
                .map(move |(di, dj)| (i.wrapping_add_signed(di), j.wrapping_add_signed(dj)))
                .filter(|&(i, j)| i < h && j < w && maze[i][j] != b'#')
                .map(|(i, j)| ((i, j), usize::from(maze[i][j] - b'0')))
        },
        |&p| p == (h - 1, w - 1),
    )
    .unwrap();

    assert_eq!(
        path,
        [
            (0, 0),
            (0, 1),
            (0, 2),
            (0, 3),
            (0, 4),
            (0, 5),
            (0, 6),
            (1, 6),
            (2, 6),
            (2, 5),
            (2, 4),
            (3, 4),
            (4, 4),
            (4, 5),
            (4, 6),
        ],
    );
    assert_eq!(cost, 13);
    ```

- petgraphと比べてAPIが簡略化されており、こちらであればアルゴリズムコンテストでの利用に耐えるのではないか。 (@qryxip)

[pathfinding-crate-latest]:            https://crates.io/crates/pathfinding
[pathfinding-crate-docs]:              https://docs.rs/pathfinding
[pathfinding-crate-stars]:             https://github.com/samueltardieu/pathfinding/stargazers
[pathfinding-crate-open-issues]:       https://github.com/samueltardieu/pathfinding/issues
[pathfinding-crate-badge-v]:           https://img.shields.io/crates/v/pathfinding?label=latest
[pathfinding-crate-badge-docs]:        https://docs.rs/pathfinding/badge.svg
[pathfinding-crate-badge-l]:           https://img.shields.io/crates/l/pathfinding
[pathfinding-crate-badge-d]:           https://img.shields.io/crates/d/pathfinding
[pathfinding-crate-badge-stars]:       https://img.shields.io/github/stars/samueltardieu/pathfinding?style=social
[pathfinding-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/samueltardieu/pathfinding?style=social

### recur-fn

[![badge][recur-fn-crate-badge-v]][recur-fn-crate-latest]
[![badge][recur-fn-crate-badge-docs]][recur-fn-crate-docs]
[![badge][recur-fn-crate-badge-l]][recur-fn-crate-latest]
[![badge][recur-fn-crate-badge-d]][recur-fn-crate-latest]
[![badge][recur-fn-crate-badge-stars]][recur-fn-crate-stars]
[![badge][recur-fn-crate-badge-open-issues]][recur-fn-crate-open-issues]

##### Version

v2.2.0 -> **v2.2.0**

##### Comments

- Rustでは自己再帰するクロージャを書くのに一手間要るが、その一手間をやってくれる。 (@qryxip)

    ```rust
    use proconio::input;
    use recur_fn::RecurFn as _;

    input! {
        f0: u32,
        f1: u32,
        n: [u32],
    }

    let fib = recur_fn::recur_fn(|fib, n| match n {
        0 => f0,
        1 => f1,
        n => fib(n - 2) + fib(n - 1),
    });
    let fib = |n| fib.call(n);

    for n in n {
        println!("{}", fib(n));
    }
    ```

- 上記の例を書いているときに気付いたが、rust-analyzerがハングしてしまう。 (@qryxip)

[recur-fn-crate-latest]:            https://crates.io/crates/recur-fn
[recur-fn-crate-docs]:              https://docs.rs/recur-fn
[recur-fn-crate-stars]:             https://github.com/Jason5Lee/rust-recur-fn/stargazers
[recur-fn-crate-open-issues]:       https://github.com/Jason5Lee/rust-recur-fn/issues
[recur-fn-crate-badge-v]:           https://img.shields.io/crates/v/recur-fn?label=latest
[recur-fn-crate-badge-docs]:        https://docs.rs/recur-fn/badge.svg
[recur-fn-crate-badge-l]:           https://img.shields.io/crates/l/recur-fn
[recur-fn-crate-badge-d]:           https://img.shields.io/crates/d/recur-fn
[recur-fn-crate-badge-stars]:       https://img.shields.io/github/stars/Jason5Lee/rust-recur-fn?style=social
[recur-fn-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/Jason5Lee/rust-recur-fn?style=social

### indexing

[![badge][indexing-crate-badge-v]][indexing-crate-latest]
[![badge][indexing-crate-badge-docs]][indexing-crate-docs]
[![badge][indexing-crate-badge-l]][indexing-crate-latest]
[![badge][indexing-crate-badge-d]][indexing-crate-latest]
[![badge][indexing-crate-badge-stars]][indexing-crate-stars]
[![badge][indexing-crate-badge-open-issues]][indexing-crate-open-issues]

##### Version

v0.4.1 -> **v0.4.1**

##### Comments

- [`[T]`][indexing-crate-slice]への境界チェックを先に行うことで、「特定の`[T]`にチェック無しで何度でもアクセスできる添字型/範囲型」を作れる。 (@qryxip)

    `[T]`からは[0, n-1]の範囲の`indexing::Range`が取れ、そこから「より小さな」`indexing::{Index, Range}`が取れる。そこから境界チェック無しのアクセスが何度でもできる。

    ```rust
    let mut xs = vec![0, 1, 2, 3, 4];

    indexing::scope(&mut xs, |xs| {
        let range = xs.range();

        // 境界チェックをスキップしてアクセス
        for &x in &xs[range] {
            println!("{x}");
        }

        // 空ではないことをチェック
        let range = range.nonempty().unwrap();

        // そうすると「最初の要素」と「最後の要素」に境界チェック無しでアクセスできる
        println!("{}", xs[range.first()]);
        println!("{}", xs[range.last()]);
    });
    ```

    ```rust
    // これはコンパイルエラーになる
    fn f(xs: &[i32], ys: &[i32]) {
        indexing::scope(xs, |xs| {
            indexing::scope(ys, |ys| {
                let index_of_xs = xs.vet(0).unwrap();
                let _ = ys[index_of_xs];
            });
        });
    }
    ```

- 上記のrecur-fnもそうだが、原理がわかってしまえば手作りできる類のものではある。 (@qryxip)

[indexing-crate-latest]:            https://crates.io/crates/indexing
[indexing-crate-docs]:              https://docs.rs/indexing
[indexing-crate-stars]:             https://github.com/bluss/indexing/stargazers
[indexing-crate-open-issues]:       https://github.com/bluss/indexing/issues
[indexing-crate-badge-v]:           https://img.shields.io/crates/v/indexing?label=latest
[indexing-crate-badge-docs]:        https://docs.rs/indexing/badge.svg
[indexing-crate-badge-l]:           https://img.shields.io/crates/l/indexing
[indexing-crate-badge-d]:           https://img.shields.io/crates/d/indexing
[indexing-crate-badge-stars]:       https://img.shields.io/github/stars/bluss/indexing?style=social
[indexing-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/bluss/indexing?style=social

[indexing-crate-slice]:             https://doc.rust-lang.org/stable/std/primitive.slice.html

### amplify

[![badge][amplify-crate-badge-v]][amplify-crate-latest]
[![badge][amplify-crate-badge-docs]][amplify-crate-docs]
[![badge][amplify-crate-badge-l]][amplify-crate-latest]
[![badge][amplify-crate-badge-d]][amplify-crate-latest]
[![badge][amplify-crate-badge-stars]][amplify-crate-stars]
[![badge][amplify-crate-badge-open-issues]][amplify-crate-open-issues]

##### Version

v3.14.2 -> **v4.8.0**

##### Sub-crates

- amplify\_derive v2.11.3 -> **v4.0.1** [![badge][amplify-crate-amplify-derive-crate-badge-v]][amplify-crate-amplify-derive-crate-latest] [![badge][amplify-crate-amplify-derive-crate-badge-d]][amplify-crate-amplify-derive-crate-latest]
- amplify\_num v0.4.1 -> **v0.5.3** [![badge][amplify-crate-amplify-num-crate-badge-v]][amplify-crate-amplify-num-crate-latest]       [![badge][amplify-crate-amplify-num-crate-badge-d]][amplify-crate-amplify-num-crate-latest]

[amplify-crate-amplify-derive-crate-latest]:    https://crates.io/crates/amplify_derive
[amplify-crate-amplify-num-crate-latest]:   https://crates.io/crates/amplify_num
[amplify-crate-amplify-derive-crate-badge-v]:   https://img.shields.io/crates/v/amplify_derive?label=latest
[amplify-crate-amplify-num-crate-badge-v]:  https://img.shields.io/crates/v/amplify_num?label=latest
[amplify-crate-amplify-derive-crate-badge-d]:   https://img.shields.io/crates/d/amplify_derive
[amplify-crate-amplify-num-crate-badge-d]:  https://img.shields.io/crates/d/amplify_num

##### Comments

- 手書きで書くにはだるいが、ライブラリとして持つほどでも無いようなショートハンドを多数提供する。 (@qryxip)

    maplit風のマクロや、`i1024`型や`u7`型とかもある。

    ```rust
    use std::collections::BTreeMap;

    use amplify::{
        bmap,
        num::{i1024, u7},
        s,
    };

    let _: String = s!("foo");
    let _: BTreeMap<i32, i32> = bmap!(0 => 1);
    let _ = u7::try_from(42).unwrap();
    let _ = i1024::from(1) << 1000;
    ```
- amplify v4.8.0 時点において、メンテナンス終了が宣言された [paste crate](https://github.com/dtolnay/paste) に依存している問題があります: [RUSTSEC-2024-0436 paste - no longer maintained](https://rustsec.org/advisories/RUSTSEC-2024-0436) (@mizar)

[amplify-crate-latest]:            https://crates.io/crates/amplify
[amplify-crate-docs]:              https://docs.rs/amplify
[amplify-crate-stars]:             https://github.com/rust-amplify/rust-amplify/stargazers
[amplify-crate-open-issues]:       https://github.com/rust-amplify/rust-amplify/issues
[amplify-crate-badge-v]:           https://img.shields.io/crates/v/amplify?label=latest
[amplify-crate-badge-docs]:        https://docs.rs/amplify/badge.svg
[amplify-crate-badge-l]:           https://img.shields.io/crates/l/amplify
[amplify-crate-badge-d]:           https://img.shields.io/crates/d/amplify
[amplify-crate-badge-stars]:       https://img.shields.io/github/stars/rust-amplify/rust-amplify?style=social
[amplify-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-amplify/rust-amplify?style=social

### easy-ext

[![badge][easy-ext-crate-badge-v]][easy-ext-crate-latest]
[![badge][easy-ext-crate-badge-docs]][easy-ext-crate-docs]
[![badge][easy-ext-crate-badge-l]][easy-ext-crate-latest]
[![badge][easy-ext-crate-badge-d]][easy-ext-crate-latest]
[![badge][easy-ext-crate-badge-stars]][easy-ext-crate-stars]
[![badge][easy-ext-crate-badge-open-issues]][easy-ext-crate-open-issues]

##### Version

v1.0.1 -> **v1.0.2**

##### Comments

- [extension trait pattern][easy-ext-rfc445]のショートハンドを提供する。 (@qryxip)

    ```rust
    use easy_ext::ext;
    use proconio::input;

    input! {
        n: usize,
    }

    n.times(|| println!("Yes"));

    #[ext]
    impl usize {
        fn times(self, mut f: impl FnMut()) {
            for _ in 0..self {
                f();
            }
        }
    }
    ```

[easy-ext-crate-latest]:            https://crates.io/crates/easy-ext
[easy-ext-crate-docs]:              https://docs.rs/easy-ext
[easy-ext-crate-stars]:             https://github.com/taiki-e/easy-ext/stargazers
[easy-ext-crate-open-issues]:       https://github.com/taiki-e/easy-ext/issues
[easy-ext-crate-badge-v]:           https://img.shields.io/crates/v/easy-ext?label=latest
[easy-ext-crate-badge-docs]:        https://docs.rs/easy-ext/badge.svg
[easy-ext-crate-badge-l]:           https://img.shields.io/crates/l/easy-ext
[easy-ext-crate-badge-d]:           https://img.shields.io/crates/d/easy-ext
[easy-ext-crate-badge-stars]:       https://img.shields.io/github/stars/taiki-e/easy-ext?style=social
[easy-ext-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/taiki-e/easy-ext?style=social

[easy-ext-rfc445]: https://github.com/rust-lang/rfcs/blob/HEAD/text/0445-extension-trait-conventions.md

### multimap

[![badge][multimap-crate-badge-v]][multimap-crate-latest]
[![badge][multimap-crate-badge-docs]][multimap-crate-docs]
[![badge][multimap-crate-badge-l]][multimap-crate-latest]
[![badge][multimap-crate-badge-d]][multimap-crate-latest]
[![badge][multimap-crate-badge-stars]][multimap-crate-stars]
[![badge][multimap-crate-badge-open-issues]][multimap-crate-open-issues]

[multimap-crate-latest]:            https://crates.io/crates/multimap
[multimap-crate-docs]:              https://docs.rs/multimap
[multimap-crate-stars]:             https://github.com/havarnov/multimap/stargazers
[multimap-crate-open-issues]:       https://github.com/havarnov/multimap/issues
[multimap-crate-badge-v]:           https://img.shields.io/crates/v/multimap?label=latest
[multimap-crate-badge-docs]:        https://docs.rs/multimap/badge.svg
[multimap-crate-badge-l]:           https://img.shields.io/crates/l/multimap
[multimap-crate-badge-d]:           https://img.shields.io/crates/d/multimap
[multimap-crate-badge-stars]:       https://img.shields.io/github/stars/havarnov/multimap?style=social
[multimap-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/havarnov/multimap?style=social

##### Version

v0.9.0 -> **v0.10.0**

##### Comments

- C++の`std::unordered_multimap`にあたるものを提供する。 (@qryxip)

    ```rust
    use multimap::MultiMap;

    let mut map = MultiMap::new();
    map.insert(b'a', 1);
    map.insert(b'b', 2);
    map.insert(b'b', 3);
    ```

### btreemultimap

[![badge][btreemultimap-crate-badge-v]][btreemultimap-crate-latest]
[![badge][btreemultimap-crate-badge-docs]][btreemultimap-crate-docs]
[![badge][btreemultimap-crate-badge-l]][btreemultimap-crate-latest]
[![badge][btreemultimap-crate-badge-d]][btreemultimap-crate-latest]
[![badge][btreemultimap-crate-badge-stars]][btreemultimap-crate-stars]
[![badge][btreemultimap-crate-badge-open-issues]][btreemultimap-crate-open-issues]

[btreemultimap-crate-latest]:            https://crates.io/crates/btreemultimap
[btreemultimap-crate-docs]:              https://docs.rs/btreemultimap
[btreemultimap-crate-stars]:             https://github.com/john-sharratt/btree-multimap/stargazers
[btreemultimap-crate-open-issues]:       https://github.com/john-sharratt/btree-multimap/issues
[btreemultimap-crate-badge-v]:           https://img.shields.io/crates/v/btreemultimap?label=latest
[btreemultimap-crate-badge-docs]:        https://docs.rs/btreemultimap/badge.svg
[btreemultimap-crate-badge-l]:           https://img.shields.io/crates/l/btreemultimap
[btreemultimap-crate-badge-d]:           https://img.shields.io/crates/d/btreemultimap
[btreemultimap-crate-badge-stars]:       https://img.shields.io/github/stars/john-sharratt/btree-multimap?style=social
[btreemultimap-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/john-sharratt/btree-multimap?style=social

##### Version

v0.1.1 -> **v0.1.1**

##### Comments

- C++の`std::multimap`にあたるものを提供する。 (@qryxip)

    ```rust
    use btreemultimap::BTreeMultiMap;

    let mut map = BTreeMultiMap::new();
    map.insert(b'a', 1);
    map.insert(b'b', 2);
    map.insert(b'b', 3);
    ```

### bstr

[![badge][bstr-crate-badge-v]][bstr-crate-latest]
[![badge][bstr-crate-badge-docs]][bstr-crate-docs]
[![badge][bstr-crate-badge-l]][bstr-crate-latest]
[![badge][bstr-crate-badge-d]][bstr-crate-latest]
[![badge][bstr-crate-badge-stars]][bstr-crate-stars]
[![badge][bstr-crate-badge-open-issues]][bstr-crate-open-issues]

[bstr-crate-latest]:            https://crates.io/crates/bstr
[bstr-crate-docs]:              https://docs.rs/bstr
[bstr-crate-stars]:             https://github.com/BurntSushi/bstr/stargazers
[bstr-crate-open-issues]:       https://github.com/BurntSushi/bstr/issues
[bstr-crate-badge-v]:           https://img.shields.io/crates/v/bstr?label=latest
[bstr-crate-badge-docs]:        https://docs.rs/bstr/badge.svg
[bstr-crate-badge-l]:           https://img.shields.io/crates/l/bstr
[bstr-crate-badge-d]:           https://img.shields.io/crates/d/bstr
[bstr-crate-badge-stars]:       https://img.shields.io/github/stars/BurntSushi/bstr?style=social
[bstr-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/BurntSushi/bstr?style=social

##### Version

v1.4.0 -> **v1.11.1**

##### Comments

- `[u8]`/`Vec<u8>`に文字列操作っぽいメソッドを生やせる。 (@qryxip)

    ```rust
    use bstr::{ByteSlice as _, ByteVec as _};

    let mut s = b"aaabbbccc"[..].to_owned();

    assert!(s.contains_str("aaa"));
    assert!(!s.contains_str("aaaa"));

    assert_eq!(s.find(b"b"), Some(3));
    assert_eq!(s.find_byte(b'b'), Some(3));
    assert_eq!(s.find_byteset(b"bB"), Some(3));
    assert_eq!(s.find_not_byteset(b"a"), Some(3));
    assert_eq!(s.rfind(b"b"), Some(5));
    assert_eq!(s.rfind_byte(b'b'), Some(5));
    assert_eq!(s.rfind_byteset(b"bB"), Some(5));
    assert_eq!(s.rfind_not_byteset(b"c"), Some(5));
    assert_eq!(s.trim_end_with(|c| c == 'c'), b"aaabbb");
    assert_eq!(s.split_str("bbb").collect::<Vec<_>>(), [b"aaa", b"ccc"]);
    assert_eq!(s.splitn_str(2, "bbb").collect::<Vec<_>>(), [b"aaa", b"ccc"]);
    assert_eq!(s.split_once_str("bbb"), Some((&b"aaa"[..], &b"ccc"[..])));
    assert_eq!(s.replace("a", "A"), b"AAAbbbccc");
    assert_eq!(s.replacen("a", "A", 2), b"AAabbbccc");
    assert_eq!(s.to_str().unwrap(), "aaabbbccc");

    s.replace_range(3..6, b"B");
    assert_eq!(s, b"aaaBccc");

    assert_eq!(s.drain_bytes(..3).collect::<Vec<_>>(), b"aaa");
    assert_eq!(s, b"Bccc");

    assert_eq!(s.into_string().unwrap(), "Bccc");
    ```

    また[`BStr`][bstr-crate-bstr-bstr]と[`BString`][bstr-crate-bstr-bstring]という`[u8]`/`Vec<u8>`のラッパー型も提供している。残念ながら[まだ][bstr-crate-issue-64]`FromStr`ではないため[proconio](#proconio)で直接取れたりはしないが、[`Display`][bstr-crate-std-fmt-display]ではあるため直接`println!`できる。

    ```rust
    use bstr::BString;
    use proconio::{input, marker::Bytes};

    input! {
        s: Bytes,
    }

    let mut s = BString::new(s);
    s.sort_unstable();
    println!("{s}");
    ```

- 2020年環境に導入したasciiは使い勝手に難があったが、これなら使いやすいはず。 (@qryxip)

[bstr-crate-bstr-bstr]: https://docs.rs/bstr/1/bstr/struct.BStr.html
[bstr-crate-bstr-bstring]: https://docs.rs/bstr/1/bstr/struct.BString.html
[bstr-crate-issue-64]: https://github.com/BurntSushi/bstr/issues/64
[bstr-crate-std-fmt-display]: https://doc.rust-lang.org/stable/std/fmt/trait.Display.html

### az

[![badge][az-crate-badge-v]][az-crate-latest]
[![badge][az-crate-badge-docs]][az-crate-docs]
[![badge][az-crate-badge-l]][az-crate-latest]
[![badge][az-crate-badge-d]][az-crate-latest]
[![badge][az-crate-badge-stars]][az-crate-stars]
[![badge][az-crate-badge-open-issues]][az-crate-open-issues]

[az-crate-latest]:            https://crates.io/crates/az
[az-crate-docs]:              https://docs.rs/az
[az-crate-stars]:             https://gitlab.com/tspiteri/az/stargazers
[az-crate-open-issues]:       https://gitlab.com/tspiteri/az/-/issues
[az-crate-badge-v]:           https://img.shields.io/crates/v/az?label=latest
[az-crate-badge-docs]:        https://docs.rs/az/badge.svg
[az-crate-badge-l]:           https://img.shields.io/crates/l/az
[az-crate-badge-d]:           https://img.shields.io/crates/d/az
[az-crate-badge-stars]:       https://img.shields.io/gitlab/stars/tspiteri/az?style=social
[az-crate-badge-open-issues]: https://img.shields.io/gitlab/issues/open/tspiteri/az?style=social

##### Version

v1.2.1 -> **v1.2.1**

##### Comments

- プリミティブ整数型に以下の形の変換メソッドを生やせる。 (@qryxip)

    - [`.checked_as::<_>()`][az-crate-az-checkedas]
    - [`.overflowing_as::<_>()`][az-crate-az-overflowingas]
    - [`.saturating_as::<_>()`][az-crate-az-saturatingas]
    - [`.wrapping_as::<_>()`][az-crate-az-wrappingas]

    ```rust
    use az::{CheckedAs as _, OverflowingAs as _, SaturatingAs as _, WrappingAs as _};

    assert_eq!(1i32.checked_as::<usize>(), Some(1));
    assert_eq!((-1i32).checked_as::<usize>(), None);

    assert_eq!(1i32.overflowing_as::<usize>(), (1, false));
    assert_eq!((-1i32).overflowing_as::<usize>(), (usize::MAX, true));

    assert_eq!(1i32.saturating_as::<usize>(), 1);
    assert_eq!((-1i32).saturating_as::<usize>(), 0);

    assert_eq!(1i32.wrapping_as::<usize>(), 1);
    assert_eq!((-1i32).wrapping_as::<usize>(), usize::MAX);
    ```

- 符号付き整数から`usize`に変換する際、役に立つことがあるはず。 (@qryxip)

[az-crate-az-checkedas]: https://docs.rs/az/1/az/trait.CheckedAs.html
[az-crate-az-overflowingas]: https://docs.rs/az/1/az/trait.OverflowingAs.html
[az-crate-az-saturatingas]: https://docs.rs/az/1/az/trait.SaturatingAs.html
[az-crate-az-wrappingas]: https://docs.rs/az/1/az/trait.WrappingAs.html

### glidesort

[![badge][glidesort-crate-badge-v]][glidesort-crate-latest]
[![badge][glidesort-crate-badge-docs]][glidesort-crate-docs]
[![badge][glidesort-crate-badge-l]][glidesort-crate-latest]
[![badge][glidesort-crate-badge-d]][glidesort-crate-latest]
[![badge][glidesort-crate-badge-stars]][glidesort-crate-stars]
[![badge][glidesort-crate-badge-open-issues]][glidesort-crate-open-issues]

[glidesort-crate-latest]:            https://crates.io/crates/glidesort
[glidesort-crate-docs]:              https://docs.rs/glidesort
[glidesort-crate-stars]:             https://github.com/orlp/glidesort/stargazers
[glidesort-crate-open-issues]:       https://github.com/orlp/glidesort/issues
[glidesort-crate-badge-v]:           https://img.shields.io/crates/v/glidesort?label=latest
[glidesort-crate-badge-docs]:        https://docs.rs/glidesort/badge.svg
[glidesort-crate-badge-l]:           https://img.shields.io/crates/l/glidesort
[glidesort-crate-badge-d]:           https://img.shields.io/crates/d/glidesort
[glidesort-crate-badge-stars]:       https://img.shields.io/github/stars/orlp/glidesort?style=social
[glidesort-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/orlp/glidesort?style=social

##### Version

v0.1.2 -> **v0.1.2**

##### Comments

- Glidesort sorting algorithm
- [2023-02-04 の FOSDEM 2023 にて発表](https://fosdem.org/2023/schedule/event/rust_glidesort/)されたGlidesortは、マージソート(mergesort)・クイックソート(quicksort)・ブロック挿入ソート(block insertion sort)をハイブリッドした、任意の([全順序(total order)な](https://ja.wikipedia.org/wiki/%E5%85%A8%E9%A0%86%E5%BA%8F)) [std::cmp::Ord 比較演算](https://doc.rust-lang.org/std/cmp/trait.Ord.html) をサポートする安定な比較ソート(stable
comparison sort)の実装。 (@mizar)
  - [Pattern-defeating quicksort (pdqsort)](https://github.com/orlp/pdqsort) (2015年、pdqsortをもとにした実装は、 [Rust 1.20.0 以降の sort_unstable](https://doc.rust-lang.org/1.42.0/std/primitive.slice.html#method.sort_unstable)、 [Go 1.19](https://tip.golang.org/doc/go1.19) など) の作者による発表。
  - 「ほぼソート済みな入力(pre-sorted data)（Timsort型マージソートが得意とする）」「ユニークな値が少ない入力（値の種類が要素数に比べて少ない）(many duplicates, low-cardinality inputs)（Pattern-defeating quicksortが得意とする）」の双方に良く適応する。また、パターンを持つデータに対する卓越した性能を発揮する一方で、ランダムなデータに対しても非常に高速。
  - $n$ 要素・ $k$ 種類の入力に対する特性:
    - 最善ケース計算量: $n$
    - 平均ケース計算量: $n \log k$
    - 最悪ケース計算量: $n \log n$ ( $O(1)$ メモリのみが与えられた場合: $O(n (\log n)^2)$ )
    - メモリ: $n / 8$ 要素 ( 1MB以下の時: $n$ 要素、 1GB以下の時: $n / 2$ 要素 )
    - 安定的: `Yes`
    - 決定論的: `Yes`
  - 使用法: [`a.sort()`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort) としていた部分を [`glidesort::sort(&mut a)`](https://docs.rs/glidesort/0.1.2/glidesort/fn.sort.html) のように置き換える。 [`sort_by`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_by) や [`sort_by_key`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_by_key) を使っていた部分も似たような具合に。
  - Benchmark: 2021 Apple M1 にて `u64` のさまざまな入力に対する [`[T]::sort`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort) や [`[T]::sort_unstable`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_unstable) との性能比較
    ![Performance graph](https://i.imgur.com/8fIACqY.png)
  - Visualization: (両ビジュアライゼーションともに、技術の動作を示すため、小さなソートのしきい値と補助的なメモリパラメータは異なる値を使っている)
    - glidesortの高度なマージ技術のデモ:

      https://user-images.githubusercontent.com/202547/216675278-e4c8f15c-e42d-4224-b8c7-fdc67fdc2bde.mp4

    - glidesortが既存のrun(昇順もしくは降順で連続して並んでいる・並べようとしている区間)と同様に、多くの重複した値に対しても適応的(adaptive)である事を示すデモ:
      
      https://user-images.githubusercontent.com/202547/216675274-6e61689f-a120-4b7c-b1a7-9b5aa5fd013e.mp4
- Rust 1.81.0 にて、標準のソートアルゴリズムが更新された [Replace sort implementations with stable driftsort and unstable ipnsort.](https://github.com/rust-lang/rust/pull/124032/) ため、このクレートの必要性は下がったと思われる。 (@mizar)

### tap

[![badge][tap-crate-badge-v]][tap-crate-latest]
[![badge][tap-crate-badge-docs]][tap-crate-docs]
[![badge][tap-crate-badge-l]][tap-crate-latest]
[![badge][tap-crate-badge-d]][tap-crate-latest]
[![badge][tap-crate-badge-stars]][tap-crate-stars]
[![badge][tap-crate-badge-open-issues]][tap-crate-open-issues]

[tap-crate-latest]:            https://crates.io/crates/tap
[tap-crate-docs]:              https://docs.rs/tap
[tap-crate-stars]:             https://github.com/myrrlyn/tap/stargazers
[tap-crate-open-issues]:       https://github.com/myrrlyn/tap/issues
[tap-crate-badge-v]:           https://img.shields.io/crates/v/tap?label=latest
[tap-crate-badge-docs]:        https://docs.rs/tap/badge.svg
[tap-crate-badge-l]:           https://img.shields.io/crates/l/tap
[tap-crate-badge-d]:           https://img.shields.io/crates/d/tap
[tap-crate-badge-stars]:       https://img.shields.io/github/stars/myrrlyn/tap?style=social
[tap-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/myrrlyn/tap?style=social

##### Version

v1.0.1 -> **v1.0.1**

##### Comments

- すべてをメソッドチェーンで書きたい人向けのライブラリ。 (@qryxip)

    大別して次の3種類の拡張メソッドを提供する。

    1. `{ let mut x = ..; modify(&mut x); x }`のシンタックスシュガーとして`x.tap(modify)`や`x.tap_mut(modify)`など
    2. `f(x)`のシンタックスシュガーとして、ML系言語の`|>`のような`x.pipe(f)`など
    3. `Into::<T>::into(x)`のシンタックスシュガーとして`x.conv::<T>()`など

    ```rust
    use std::collections::VecDeque;

    use tap::prelude::*;

    let do_sort: bool = ..;

    let q = [1, 2, 3]
        .into_iter()
        .scan(0, |acc, x| Some(*acc.tap_mut(|acc| **acc += x))) // [1, 3, 6]
        .chain([3]) // [1, 3, 6, 3]
        .collect::<Vec<_>>()
        .tap_mut(|q| {
            if do_sort {
                q.sort_unstable(); // [1, 3, 3, 6]
            }
        })
        .tap_dbg(|q| dbg!(q).pipe(drop))
        .pipe(rlc)
        .conv::<VecDeque<_>>();

    if do_sort {
        assert_eq!(q, [(1, 1), (3, 2), (6, 1)]);
    } else {
        assert_eq!(q, [(1, 1), (3, 1), (6, 1), (3, 1)]);
    }

    fn rlc<T: PartialEq, I: IntoIterator<Item = T>>(items: I) -> Vec<(T, usize)> {
        ..
    }
    ```

- stdの`{Read, Write, Iterator}::by_ref`や[itertools](#itertools)の[`Itertools::batching`][tap-crate-itertools-batching]もあるし、Rustらしさから外れた発想ではないと思う。 (@qryxip)

[tap-crate-itertools-batching]: https://docs.rs/itertools/0.10/itertools/trait.Itertools.html#method.batching

### omniswap

[![badge][omniswap-crate-badge-v]][omniswap-crate-latest]
[![badge][omniswap-crate-badge-docs]][omniswap-crate-docs]
[![badge][omniswap-crate-badge-l]][omniswap-crate-latest]
[![badge][omniswap-crate-badge-d]][omniswap-crate-latest]
[![badge][omniswap-crate-badge-stars]][omniswap-crate-stars]
[![badge][omniswap-crate-badge-open-issues]][omniswap-crate-open-issues]

[omniswap-crate-latest]:            https://crates.io/crates/omniswap
[omniswap-crate-docs]:              https://docs.rs/omniswap
[omniswap-crate-stars]:             https://github.com/qnighy/omniswap/stargazers
[omniswap-crate-open-issues]:       https://github.com/qnighy/omniswap/issues
[omniswap-crate-badge-v]:           https://img.shields.io/crates/v/omniswap?label=latest
[omniswap-crate-badge-docs]:        https://docs.rs/omniswap/badge.svg
[omniswap-crate-badge-l]:           https://img.shields.io/crates/l/omniswap
[omniswap-crate-badge-d]:           https://img.shields.io/crates/d/omniswap
[omniswap-crate-badge-stars]:       https://img.shields.io/github/stars/qnighy/omniswap?style=social
[omniswap-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/qnighy/omniswap?style=social

##### Version

v0.1.0 -> **v0.1.0**

##### Comments

- [Rustの「うわ、swapできない」を解消するパッケージを作った](https://zenn.dev/qnighy/articles/a62e5c2a6ba8ef) (@qryxip)

    Rustでは通称shared XOR mutableと呼ばれる原則があるため、重複しないことを保証できない場所の`&mut`を同時に取ることができない。例えば次のコードはコンパイルできない。

    ```rust
    use std::mem;

    let mut a: Vec<i32> = ..;
    let i: usize = ..;
    let j: usize = ..;

    mem::swap(&mut a[i], &mut a[j]); // i ≠ j を示せない
    ```

    ```console
    error[E0499]: cannot borrow `a` as mutable more than once at a time
      --> src/main.rs:10:31
       |
    10 |     mem::swap(&mut a[i], &mut a[j]);
       |     ---------      -          ^ second mutable borrow occurs here
       |     |              |
       |     |              first mutable borrow occurs here
       |     first borrow later used by call

    For more information about this error, try `rustc --explain E0499`.
    ```

    大抵の場合型を提供する側に何とかするためのAPIが用意されていたりはする。この場合stdに[`<[_]>::split_at_mut`][omniswap-crate-slice-split-at-mut]というメソッドが用意されている。

    ```rust
    assert!(i < j && j < a.len());

    let (left, right) = a.split_at_mut(i + 1);
    mem::swap(&mut left[i], &mut right[j - i - 1]);
    ```

    [`<[_]>::swap`][omniswap-crate-slice-swap]というメソッドもあるので、直接こう書くこともできる。

    ```rust
    a.swap(i, j);
    ```

    しかしコレクションが入れ子になっていたりすると、そのようなAPIは無くなってくる。例えば2次元以上の配列になった時点で直接的にやることは無理になる。

    ```rust
    let mut a: Vec<Vec<i32>> = ..;
    let i: usize = ..;
    let j: usize = ..;
    let k: usize = ..;
    let l: usize = ..;

    // ???
    //mem::swap(&mut a[i][j], &mut a[k][l]);
    ```

    このクレートが提供する[`swap!`][omniswap-crate-swap]および[`rotate!`][omniswap-crate-rotate]は、次の条件と引き換えに任意の場所のスワップを行う。

    1. 第一引数の式が2回評価される
    2. スワップ操作の間、次の値が番兵として第一引数の場所に入る
        1. [`Copy`][omniswap-crate-std-marker-copy]であるなら元々の値
        2. そうではなく[`Default`][omniswap-crate-std-default-default]であるなら`Default::default()`
        3. そうではなく[`Clone`][omniswap-crate-std-clone-clone]であるなら元々の値の`.clone()`

    ```rust
    use std::collections::HashMap;

    use omniswap::swap;

    let mut map = HashMap::from([(0, vec![10, 20, 30]), (1, vec![40, 50, 60])]);

    swap!(
        &mut map.get_mut(&0).unwrap()[0],
        &mut map.get_mut(&1).unwrap()[0],
    );

    assert_eq!(
        map,
        HashMap::from([(0, vec![40, 20, 30]), (1, vec![10, 50, 60])]),
    );
    ```

    ```rust
    use omniswap::rotate;

    let mut a = [1, 0, 2, 0, 3];
    rotate!(&mut a[0], &mut a[2], &mut a[4]);

    assert_eq!(a, [3, 0, 1, 0, 2]);
    ```

[omniswap-crate-slice-split-at-mut]: https://doc.rust-lang.org/stable/std/primitive.slice.html#method.split_at_mut
[omniswap-crate-slice-swap]: https://doc.rust-lang.org/stable/std/primitive.slice.html#method.swap
[omniswap-crate-swap]: https://docs.rs/omniswap/0.1/omniswap/macro.swap.html
[omniswap-crate-rotate]: https://docs.rs/omniswap/0.1/omniswap/macro.rotate.html
[omniswap-crate-std-marker-copy]: https://doc.rust-lang.org/stable/std/marker/trait.Copy.html
[omniswap-crate-std-default-default]: https://doc.rust-lang.org/stable/std/default/trait.Default.html
[omniswap-crate-std-clone-clone]: https://doc.rust-lang.org/stable/std/clone/trait.Clone.html

### multiversion

[![badge][multiversion-crate-badge-v]][multiversion-crate-latest]
[![badge][multiversion-crate-badge-docs]][multiversion-crate-docs]
[![badge][multiversion-crate-badge-l]][multiversion-crate-latest]
[![badge][multiversion-crate-badge-d]][multiversion-crate-latest]
[![badge][multiversion-crate-badge-stars]][multiversion-crate-stars]
[![badge][multiversion-crate-badge-open-issues]][multiversion-crate-open-issues]
[![badge][multiversion-crate-badge-open-pulls]][multiversion-crate-open-pulls]

##### Version

v0.7.1 -> **v0.8.0**

##### Comment

- Function multiversioning attribute macros for Rust.
- AtCoder Jan 2023 環境では [インストール時とそれ以外(提出時のコンパイル・実行)では同一マシンという保証ができない](https://docs.google.com/spreadsheets/d/1HXyOXt5bKwhKWXruzUvfMFHQtBxfZQ0047W7VVObnXI/edit#gid=1835616968&range=I66) 件に対して、（インストール時にライブラリのコンパイルを行っているので）ジャッジ環境のビルドオプションから `-Ctarget-cpu=native` を削除した代わりに導入。 (@mizar)

[multiversion-crate-latest]:            https://crates.io/crates/multiversion
[multiversion-crate-docs]:              https://docs.rs/multiversion
[multiversion-crate-stars]:             https://github.com/calebzulawski/multiversion/stargazers
[multiversion-crate-open-issues]:       https://github.com/calebzulawski/multiversion/issues
[multiversion-crate-open-pulls]:        https://github.com/calebzulawski/multiversion/pulls
[multiversion-crate-badge-v]:           https://img.shields.io/crates/v/multiversion?label=latest
[multiversion-crate-badge-docs]:        https://docs.rs/multiversion/badge.svg
[multiversion-crate-badge-l]:           https://img.shields.io/crates/l/multiversion
[multiversion-crate-badge-d]:           https://img.shields.io/crates/d/multiversion
[multiversion-crate-badge-stars]:       https://img.shields.io/github/stars/calebzulawski/multiversion?style=social
[multiversion-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/calebzulawski/multiversion?style=social
[multiversion-crate-badge-open-pulls]:  https://img.shields.io/github/issues-pr-raw/calebzulawski/multiversion?style=social

## 2020年環境のクレート

[AtCoder 2020](https://github.com/rust-lang-ja/atcoder-rust-resources/wiki/2020-Update)

### num

[![badge][num-crate-badge-v]][num-crate-latest]
[![badge][num-crate-badge-docs]][num-crate-docs]
[![badge][num-crate-badge-l]][num-crate-latest]
[![badge][num-crate-badge-d]][num-crate-latest]
[![badge][num-crate-badge-stars]][num-crate-stars]
[![badge][num-crate-badge-open-issues]][num-crate-open-issues]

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

##### Version

v0.2.1 → v0.4.0 -> **v0.4.3**

##### Sub-crates

- num-bigint v0.2.6 -> v0.4.3 -> **v0.4.6**   [![badge][num-crate-num-bigint-crate-badge-v]][num-crate-num-bigint-crate-latest]      [![badge][num-crate-num-bigint-crate-badge-d]][num-crate-num-bigint-crate-latest]
- num-complex v0.2.4 -> v0.4.3 -> **v0.4.6**   [![badge][num-crate-num-complex-crate-badge-v]][num-crate-num-complex-crate-latest]    [![badge][num-crate-num-complex-crate-badge-d]][num-crate-num-complex-crate-latest]
- num-integer v0.1.42 -> v0.1.45 -> **v0.1.46** [![badge][num-crate-num-integer-crate-badge-v]][num-crate-num-integer-crate-latest]    [![badge][num-crate-num-integer-crate-badge-d]][num-crate-num-integer-crate-latest]
- num-iter v0.1.40 -> v0.1.43 -> **v0.1.45**    [![badge][num-crate-num-iter-crate-badge-v]][num-crate-num-iter-crate-latest]          [![badge][num-crate-num-iter-crate-badge-d]][num-crate-num-iter-crate-latest]
- num-rational v0.2.4 -> v0.4.1 -> **v0.4.2**  [![badge][num-crate-num-rational-crate-badge-v]][num-crate-num-rational-crate-latest]  [![badge][num-crate-num-rational-crate-badge-d]][num-crate-num-rational-crate-latest]
- num-traits v0.2.11 -> v0.2.15 -> **v0.2.19**  [![badge][num-crate-num-traits-crate-badge-v]][num-crate-num-traits-crate-latest]      [![badge][num-crate-num-traits-crate-badge-d]][num-crate-num-traits-crate-latest]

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

##### Comments

- なんだかんだでみんな使っていた印象。(@qryxip)
- 色々機能が追加されたと思うが未調査。(@qryxip)

### ndarray

[![badge][ndarray-crate-badge-v]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-docs]][ndarray-crate-docs]
[![badge][ndarray-crate-badge-l]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-d]][ndarray-crate-latest]
[![badge][ndarray-crate-badge-stars]][ndarray-crate-stars]
[![badge][ndarray-crate-badge-open-issues]][ndarray-crate-open-issues]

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

##### Version

v0.13.0 → v0.15.6 -> **v0.16.1**

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

### nalgebra

[![badge][nalgebra-crate-badge-v]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-docs]][nalgebra-crate-docs]
[![badge][nalgebra-crate-badge-l]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-d]][nalgebra-crate-latest]
[![badge][nalgebra-crate-badge-stars]][nalgebra-crate-stars]
[![badge][nalgebra-crate-badge-open-issues]][nalgebra-crate-open-issues]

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

##### Version

v0.20.0 → v0.32.3 → **v0.33.2**

##### Sub-crates

- alga v0.9.3 → v0.9.3 [![badge][nalgebra-crate-alga-crate-badge-v]][nalgebra-crate-alga-crate-latest] [![badge][nalgebra-crate-alga-crate-badge-d]][nalgebra-crate-alga-crate-latest]

[nalgebra-crate-alga-crate-latest]:  https://crates.io/crates/alga
[nalgebra-crate-alga-crate-badge-v]: https://img.shields.io/crates/v/alga?label=latest
[nalgebra-crate-alga-crate-badge-d]: https://img.shields.io/crates/d/alga

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)
- nalgebra v0.33.2 時点において、メンテナンス終了が宣言された [paste crate](https://github.com/dtolnay/paste) に依存している問題があります: [RUSTSEC-2024-0436 paste - no longer maintained](https://rustsec.org/advisories/RUSTSEC-2024-0436) (@mizar)

### libm

[![badge][libm-crate-badge-v]][libm-crate-latest]
[![badge][libm-crate-badge-docs]][libm-crate-docs]
[![badge][libm-crate-badge-l]][libm-crate-latest]
[![badge][libm-crate-badge-d]][libm-crate-latest]
[![badge][libm-crate-badge-stars]][libm-crate-stars]
[![badge][libm-crate-badge-open-issues]][libm-crate-open-issues]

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

##### Version

v0.2.1 → v0.2.6 -> **v0.2.11**

##### Comments

### rand

[![badge][rand-crate-badge-v]][rand-crate-latest]
[![badge][rand-crate-badge-docs]][rand-crate-docs]
[![badge][rand-crate-badge-l]][rand-crate-latest]
[![badge][rand-crate-badge-d]][rand-crate-latest]
[![badge][rand-crate-badge-stars]][rand-crate-stars]
[![badge][rand-crate-badge-open-issues]][rand-crate-open-issues]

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

##### Version

v0.7.3 → v0.8.5 -> **v0.8.5**

##### Sub-crates

- getrandom v0.1.14  → v0.2.9 -> **v.2.15**  [![badge][rand-crate-getrandom-crate-badge-v]][rand-crate-getrandom-crate-latest]     [![badge][rand-crate-getrandom-crate-badge-d]][rand-crate-getrandom-crate-latest]
- rand\_chacha v0.2.2 → v0.3.1 -> **v0.3.1** [![badge][rand-crate-rand-chacha-crate-badge-v]][rand-crate-rand-chacha-crate-latest] [![badge][rand-crate-rand-chacha-crate-badge-d]][rand-crate-rand-chacha-crate-latest]
- rand\_core v0.5.1 → v0.6.4 -> **v0.6.4**   [![badge][rand-crate-rand-core-crate-badge-v]][rand-crate-rand-core-crate-latest]     [![badge][rand-crate-rand-core-crate-badge-d]][rand-crate-rand-core-crate-latest]
- rand\_hc v0.2.0 → v0.3.1 -> **v0.3.1**     [![badge][rand-crate-rand-hc-crate-badge-v]][rand-crate-rand-hc-crate-latest]         [![badge][rand-crate-rand-hc-crate-badge-d]][rand-crate-rand-hc-crate-latest]
- rand\_pcg v0.2.1 → v0.3.1 -> **v0.3.1**    [![badge][rand-crate-rand-pcg-crate-badge-v]][rand-crate-rand-pcg-crate-latest]       [![badge][rand-crate-rand-pcg-crate-badge-d]][rand-crate-rand-pcg-crate-latest]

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

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

### rand\_distr

[![badge][rand-distr-crate-badge-v]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-docs]][rand-distr-crate-docs]
[![badge][rand-distr-crate-badge-l]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-d]][rand-distr-crate-latest]
[![badge][rand-distr-crate-badge-stars]][rand-distr-crate-stars]
[![badge][rand-distr-crate-badge-open-issues]][rand-distr-crate-open-issues]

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

##### Version

v0.2.2 → v0.4.3 -> **v0.4.3**

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

### petgraph

[![badge][petgraph-crate-badge-v]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-docs]][petgraph-crate-docs]
[![badge][petgraph-crate-badge-l]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-d]][petgraph-crate-latest]
[![badge][petgraph-crate-badge-stars]][petgraph-crate-stars]
[![badge][petgraph-crate-badge-open-issues]][petgraph-crate-open-issues]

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

##### Version

v0.5.0 → v0.6.3 -> **v0.6.5**

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

### indexmap

[![badge][indexmap-crate-badge-v]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-docs]][indexmap-crate-docs]
[![badge][indexmap-crate-badge-l]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-d]][indexmap-crate-latest]
[![badge][indexmap-crate-badge-stars]][indexmap-crate-stars]
[![badge][indexmap-crate-badge-open-issues]][indexmap-crate-open-issues]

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

##### Version

v1.3.2 → v1.9.3 -> **v2.7.0**

##### Comments

### regex

[![badge][regex-crate-badge-v]][regex-crate-latest]
[![badge][regex-crate-badge-docs]][regex-crate-docs]
[![badge][regex-crate-badge-l]][regex-crate-latest]
[![badge][regex-crate-badge-d]][regex-crate-latest]
[![badge][regex-crate-badge-stars]][regex-crate-stars]
[![badge][regex-crate-badge-open-issues]][regex-crate-open-issues]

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

##### Version

v1.3.6 → v1.7.3 -> **v1.11.1**

##### Comments

### lazy\_static

[![badge][lazy-static-crate-badge-v]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-docs]][lazy-static-crate-docs]
[![badge][lazy-static-crate-badge-l]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-d]][lazy-static-crate-latest]
[![badge][lazy-static-crate-badge-stars]][lazy-static-crate-stars]
[![badge][lazy-static-crate-badge-open-issues]][lazy-static-crate-open-issues]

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

##### Version

v1.4.0 → v1.4.0 -> **v1.5.0**

##### Comments

### ordered-float

[![badge][ordered-float-crate-badge-v]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-docs]][ordered-float-crate-docs]
[![badge][ordered-float-crate-badge-l]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-d]][ordered-float-crate-latest]
[![badge][ordered-float-crate-badge-stars]][ordered-float-crate-stars]
[![badge][ordered-float-crate-badge-open-issues]][ordered-float-crate-open-issues]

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

##### Version

v1.0.2 → v3.6.0 -> **v4.6.0**

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

### ascii

[![badge][ascii-crate-badge-v]][ascii-crate-latest]
[![badge][ascii-crate-badge-docs]][ascii-crate-docs]
[![badge][ascii-crate-badge-l]][ascii-crate-latest]
[![badge][ascii-crate-badge-d]][ascii-crate-latest]
[![badge][ascii-crate-badge-stars]][ascii-crate-stars]
[![badge][ascii-crate-badge-open-issues]][ascii-crate-open-issues]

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

##### Version

v1.0.0 → v1.1.0 -> **v1.1.0**

##### Comments

- 個人的には使い道が見出せなかったが、そこそこ使われていた印象。(@qryxip)

### permutohedron

[![badge][permutohedron-crate-badge-v]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-docs]][permutohedron-crate-docs]
[![badge][permutohedron-crate-badge-l]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-d]][permutohedron-crate-latest]
[![badge][permutohedron-crate-badge-stars]][permutohedron-crate-stars]
[![badge][permutohedron-crate-badge-open-issues]][permutohedron-crate-open-issues]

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

##### Version

v0.2.4 → v0.2.4 -> **v0.2.4**

##### Comments

### superslice

[![badge][superslice-crate-badge-v]][superslice-crate-latest]
[![badge][superslice-crate-badge-docs]][superslice-crate-docs]
[![badge][superslice-crate-badge-l]][superslice-crate-latest]
[![badge][superslice-crate-badge-d]][superslice-crate-latest]
[![badge][superslice-crate-badge-stars]][superslice-crate-stars]
[![badge][superslice-crate-badge-open-issues]][superslice-crate-open-issues]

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

##### Version

v1.0.0 → v1.0.0 -> **v1.0.0**

##### Comments

### itertools

[![badge][itertools-crate-badge-v]][itertools-crate-latest]
[![badge][itertools-crate-badge-docs]][itertools-crate-docs]
[![badge][itertools-crate-badge-l]][itertools-crate-latest]
[![badge][itertools-crate-badge-d]][itertools-crate-latest]
[![badge][itertools-crate-badge-stars]][itertools-crate-stars]
[![badge][itertools-crate-badge-open-issues]][itertools-crate-open-issues]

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

##### Version

v0.9.0 → v0.10.5 -> **v0.13.0**

##### Comments

- 使い道は多分結構多い。使っていた人も多いのではないか。(@qryxip)
- 色々機能が追加されたと思うが未調査。(@qryxip)

### itertools-num

[![badge][itertools-num-crate-badge-v]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-docs]][itertools-num-crate-docs]
[![badge][itertools-num-crate-badge-l]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-d]][itertools-num-crate-latest]
[![badge][itertools-num-crate-badge-stars]][itertools-num-crate-stars]
[![badge][itertools-num-crate-badge-open-issues]][itertools-num-crate-open-issues]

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

##### Version

v0.1.3 → v0.1.3 -> **v0.1.3**

##### Comments

- 使っていた人はいるのか。(@qryxip)

### maplit

[![badge][maplit-crate-badge-v]][maplit-crate-latest]
[![badge][maplit-crate-badge-docs]][maplit-crate-docs]
[![badge][maplit-crate-badge-l]][maplit-crate-latest]
[![badge][maplit-crate-badge-d]][maplit-crate-latest]
[![badge][maplit-crate-badge-stars]][maplit-crate-stars]
[![badge][maplit-crate-badge-open-issues]][maplit-crate-open-issues]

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

##### Version

v1.0.2 → v1.0.2 -> **v1.0.2**

##### Comments

- 今のRustだと`HashSet::from([1, 2, 3])`のように書けるとはいえ、maplitの書き方に慣れている人も多いのではないか。(@qryxip)

### either

[![badge][either-crate-badge-v]][either-crate-latest]
[![badge][either-crate-badge-docs]][either-crate-docs]
[![badge][either-crate-badge-l]][either-crate-latest]
[![badge][either-crate-badge-d]][either-crate-latest]
[![badge][either-crate-badge-stars]][either-crate-stars]
[![badge][either-crate-badge-open-issues]][either-crate-open-issues]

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

##### Version

v1.5.3 → v1.8.1 -> **v1.13.0**

##### Comments

- itertoolsがこれを返すことがあるので、それで使っていた人もいるのではないか。(@qryxip)

### im-rc

[![badge][im-rc-crate-badge-v]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-docs]][im-rc-crate-docs]
[![badge][im-rc-crate-badge-l]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-d]][im-rc-crate-latest]
[![badge][im-rc-crate-badge-stars]][im-rc-crate-stars]
[![badge][im-rc-crate-badge-open-issues]][im-rc-crate-open-issues]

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

##### Version

v14.3.0 → v15.1.0 -> **v15.1.0**

##### Comments

- なんか遅いらしいし、実用していた人はいるのか。(@qryxip)

### fixedbitset

[![badge][fixedbitset-crate-badge-v]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-docs]][fixedbitset-crate-docs]
[![badge][fixedbitset-crate-badge-l]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-d]][fixedbitset-crate-latest]
[![badge][fixedbitset-crate-badge-stars]][fixedbitset-crate-stars]
[![badge][fixedbitset-crate-badge-open-issues]][fixedbitset-crate-open-issues]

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

##### Version

v0.2.0 → v0.4.2 -> **v0.5.7**

##### Comments

- まあまあ手軽に使えたはずだし、使っていた人もいたかも。(@qryxip)

### bitset-fixed

[![badge][bitset-fixed-crate-badge-v]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-docs]][bitset-fixed-crate-docs]
[![badge][bitset-fixed-crate-badge-l]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-d]][bitset-fixed-crate-latest]
[![badge][bitset-fixed-crate-badge-stars]][bitset-fixed-crate-stars]
[![badge][bitset-fixed-crate-badge-open-issues]][bitset-fixed-crate-open-issues]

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

##### Version

v0.1.0 → v0.1.0 -> **v0.1.0**

##### Comments

### proconio

[![badge][proconio-crate-badge-v]][proconio-crate-latest]
[![badge][proconio-crate-badge-docs]][proconio-crate-docs]
[![badge][proconio-crate-badge-l]][proconio-crate-latest]
[![badge][proconio-crate-badge-d]][proconio-crate-latest]
[![badge][proconio-crate-badge-stars]][proconio-crate-stars]
[![badge][proconio-crate-badge-open-issues]][proconio-crate-open-issues]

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

##### Version

v0.3.6 → v0.4.3 -> **v0.5.0**

##### Comments

- RustでAtCoderに参加している人にとっては、言わずと知れたライブラリ。 (@qryxip)
- v0.3からの変更として致命的なバグの修正と、APIの追加がある(後で書く)。 (@qryxip)

### text\_io

[![badge][text-io-crate-badge-v]][text-io-crate-latest]
[![badge][text-io-crate-badge-docs]][text-io-crate-docs]
[![badge][text-io-crate-badge-l]][text-io-crate-latest]
[![badge][text-io-crate-badge-d]][text-io-crate-latest]
[![badge][text-io-crate-badge-stars]][text-io-crate-stars]
[![badge][text-io-crate-badge-open-issues]][text-io-crate-open-issues]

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

##### Version

v0.1.8 → v0.1.12 -> **v0.1.12**

##### Comments

- [The MIT non-military non-spy Licenseというライセンスだったのが純粋な`MIT OR Apache-2.0`に変わった][text-io-gh-17]。 (@qryxip)
- その他の変更点は特に無いはず。[`read!`時にstdoutをflushするようになった][text-io-gh-44]ことくらい?(text\_ioでやるべきことか?という気もする) (@qryxip)

[text-io-gh-17]: https://github.com/oli-obk/rust-si/issues/17
[text-io-gh-44]: https://github.com/oli-obk/rust-si/pull/44

### whiteread

[![badge][whiteread-crate-badge-v]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-docs]][whiteread-crate-docs]
[![badge][whiteread-crate-badge-l]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-d]][whiteread-crate-latest]
[![badge][whiteread-crate-badge-stars]][whiteread-crate-stars]
[![badge][whiteread-crate-badge-open-issues]][whiteread-crate-open-issues]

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

##### Version

v0.5.0 → ~~v0.5.0~~ 削除 -> 削除

##### Comments

- つい最近気付いたが、ライセンスは`MIT`といいつつThe MIT non-military non-spy License。罠でしょこれは (@qryxip)

### rustc-hash

[![badge][rustc-hash-crate-badge-v]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-docs]][rustc-hash-crate-docs]
[![badge][rustc-hash-crate-badge-l]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-d]][rustc-hash-crate-latest]
[![badge][rustc-hash-crate-badge-stars]][rustc-hash-crate-stars]
[![badge][rustc-hash-crate-badge-open-issues]][rustc-hash-crate-open-issues]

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

##### Version

v1.1.0 → v1.1.0 -> **v2.1.0**

##### Comments

### smallvec

[![badge][smallvec-crate-badge-v]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-docs]][smallvec-crate-docs]
[![badge][smallvec-crate-badge-l]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-d]][smallvec-crate-latest]
[![badge][smallvec-crate-badge-stars]][smallvec-crate-stars]
[![badge][smallvec-crate-badge-open-issues]][smallvec-crate-open-issues]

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

##### Version

v1.2.0 → v1.10.0 -> **v1.13.2**

##### Comments
