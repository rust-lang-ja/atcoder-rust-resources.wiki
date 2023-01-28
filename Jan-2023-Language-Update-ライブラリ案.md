**このページは誰でも編集できます。**

## 目次

- [2023年環境に要望するクレート](#2023年環境に要望するクレート)
    - [ac-library-rs](#ac-library-rs)
    - [varisat](#varisat)
    - [once\_cell](#once_cell)
    - [memoise](#memoise)
    - [static\_assertions](#static_assertions)
    - [argio](#argio)
    - [bitvec](#bitvec)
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
    - [whiteread](#whiteread)
    - [rustc-hash](#rustc-hash)
    - [smallvec](#smallvec)
- [ライセンスまとめ](#ライセンスまとめ)

## 2023年環境に要望するクレート

### ac-library-rs

[![badge][ac-library-rs-crate-badge-stars]][ac-library-rs-crate-stars]
[![badge][ac-library-rs-crate-badge-open-issues]][ac-library-rs-crate-open-issues]

##### Version

Crates.ioにまだアップロードしていない

##### Comment

- ac-libraryのRust実装。 (@qryxip)
- このままでもライブラリとしては機能するとはいえ、Crates.ioへのアップロードを含めまだ色々やることがあるため、急いでやっていく。 (@qryxip)

[ac-library-rs-crate-stars]:             https://github.com/rust-lang-ja/ac-library-rs/stargazers
[ac-library-rs-crate-open-issues]:       https://github.com/rust-lang-ja/ac-library-rs/issues
[ac-library-rs-crate-badge-stars]:       https://img.shields.io/github/stars/rust-lang-ja/ac-library-rs?style=social
[ac-library-rs-crate-badge-open-issues]: https://img.shields.io/github/issues-raw/rust-lang-ja/ac-library-rs?style=social

### varisat

[![badge][varisat-crate-badge-docs]][varisat-crate-docs]
[![badge][varisat-crate-badge-l]][varisat-crate-latest]
[![badge][varisat-crate-badge-d]][varisat-crate-latest]
[![badge][varisat-crate-badge-stars]][varisat-crate-stars]
[![badge][varisat-crate-badge-open-issues]][varisat-crate-open-issues]

##### Version

[![badge][varisat-crate-badge-v]][varisat-crate-latest]

##### Comment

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

### once\_cell

[![badge][once-cell-crate-badge-docs]][once-cell-crate-docs]
[![badge][once-cell-crate-badge-l]][once-cell-crate-latest]
[![badge][once-cell-crate-badge-d]][once-cell-crate-latest]
[![badge][once-cell-crate-badge-stars]][once-cell-crate-stars]
[![badge][once-cell-crate-badge-open-issues]][once-cell-crate-open-issues]

##### Version

[![badge][once-cell-crate-badge-v]][once-cell-crate-latest]

##### Comment

- lazy\_staticよりも今はこちらの方が使われているはず。また今標準ライブラリに入りかけている。 (@qryxip)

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

### memoise

[![badge][memoise-crate-badge-docs]][memoise-crate-docs]
[![badge][memoise-crate-badge-l]][memoise-crate-latest]
[![badge][memoise-crate-badge-d]][memoise-crate-latest]
[![badge][memoise-crate-badge-stars]][memoise-crate-stars]
[![badge][memoise-crate-badge-open-issues]][memoise-crate-open-issues]

##### Version

[![badge][memoise-crate-badge-v]][memoise-crate-latest]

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

### static\_assertions

[![badge][static-assertions-crate-badge-docs]][static-assertions-crate-docs]
[![badge][static-assertions-crate-badge-l]][static-assertions-crate-latest]
[![badge][static-assertions-crate-badge-d]][static-assertions-crate-latest]
[![badge][static-assertions-crate-badge-stars]][static-assertions-crate-stars]
[![badge][static-assertions-crate-badge-open-issues]][static-assertions-crate-open-issues]

##### Version

[![badge][static-assertions-crate-badge-v]][static-assertions-crate-latest]

##### Comment

- 実行時には何もしないライブラリであるためコンテスト中の利用用途が思い浮かびにくいが、まあ何かを確認したくなったときに手元ですぐに動くと便利かもしれない。 (@qryxip)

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

### argio

[![badge][argio-crate-badge-docs]][argio-crate-docs]
[![badge][argio-crate-badge-l]][argio-crate-latest]
[![badge][argio-crate-badge-d]][argio-crate-latest]
[![badge][argio-crate-badge-stars]][argio-crate-stars]
[![badge][argio-crate-badge-open-issues]][argio-crate-open-issues]

##### Version

[![badge][argio-crate-badge-v]][argio-crate-latest]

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

[![badge][bitvec-crate-badge-docs]][bitvec-crate-docs]
[![badge][bitvec-crate-badge-l]][bitvec-crate-latest]
[![badge][bitvec-crate-badge-d]][bitvec-crate-latest]
[![badge][bitvec-crate-badge-stars]][bitvec-crate-stars]
[![badge][bitvec-crate-badge-open-issues]][bitvec-crate-open-issues]

##### Version

[![badge][bitvec-crate-badge-v]][bitvec-crate-latest]

##### Comments
- [fixedbitset](#fixedbitset)や[bitset-fixed](#bitset-fixed)と比べてGitHubのStarが多く、機能も充実している。(@falrnd)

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

v0.2.1 → **v0.4**

##### Sub-crates

- num-bigint v0.2.6 -> **v0.4**   [![badge][num-crate-num-bigint-crate-badge-v]][num-crate-num-bigint-crate-latest]      [![badge][num-crate-num-bigint-crate-badge-d]][num-crate-num-bigint-crate-latest]
- num-complex v0.2.4 -> **v0.4**  [![badge][num-crate-num-complex-crate-badge-v]][num-crate-num-complex-crate-latest]    [![badge][num-crate-num-complex-crate-badge-d]][num-crate-num-complex-crate-latest]
- num-integer v0.1.42 -> **v0.1** [![badge][num-crate-num-integer-crate-badge-v]][num-crate-num-integer-crate-latest]    [![badge][num-crate-num-integer-crate-badge-d]][num-crate-num-integer-crate-latest]
- num-iter v0.1.40 -> **v0.1**    [![badge][num-crate-num-iter-crate-badge-v]][num-crate-num-iter-crate-latest]          [![badge][num-crate-num-iter-crate-badge-d]][num-crate-num-iter-crate-latest]
- num-rational v0.2.4 -> **v0.4** [![badge][num-crate-num-rational-crate-badge-v]][num-crate-num-rational-crate-latest]  [![badge][num-crate-num-rational-crate-badge-d]][num-crate-num-rational-crate-latest]
- num-traits v0.2.11 -> **v0.2**  [![badge][num-crate-num-traits-crate-badge-v]][num-crate-num-traits-crate-latest]      [![badge][num-crate-num-traits-crate-badge-d]][num-crate-num-traits-crate-latest]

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

v0.13.0 → **v0.15**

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

v0.20.0 → **v0.32**

##### Sub-crates

- alga v0.9.3 → **v0.9** [![badge][nalgebra-crate-alga-crate-badge-v]][nalgebra-crate-alga-crate-latest] [![badge][nalgebra-crate-alga-crate-badge-d]][nalgebra-crate-alga-crate-latest]

[nalgebra-crate-alga-crate-latest]:  https://crates.io/crates/alga
[nalgebra-crate-alga-crate-badge-v]: https://img.shields.io/crates/v/alga?label=latest
[nalgebra-crate-alga-crate-badge-d]: https://img.shields.io/crates/d/alga

##### Comments

- 色々機能が追加されたと思うが未調査。(@qryxip)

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

v0.2.1 → **v0.2**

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

v0.7.3 → **v0.8**

##### Sub-crates

- getrandom v0.1.14  → **v0.2**  [![badge][rand-crate-getrandom-crate-badge-v]][rand-crate-getrandom-crate-latest]     [![badge][rand-crate-getrandom-crate-badge-d]][rand-crate-getrandom-crate-latest]
- rand\_chacha v0.2.2 → **v0.3** [![badge][rand-crate-rand-chacha-crate-badge-v]][rand-crate-rand-chacha-crate-latest] [![badge][rand-crate-rand-chacha-crate-badge-d]][rand-crate-rand-chacha-crate-latest]
- rand\_core v0.5.1 → **v0.6**   [![badge][rand-crate-rand-core-crate-badge-v]][rand-crate-rand-core-crate-latest]     [![badge][rand-crate-rand-core-crate-badge-d]][rand-crate-rand-core-crate-latest]
- rand\_hc v0.2.0 → **v0.3**     [![badge][rand-crate-rand-hc-crate-badge-v]][rand-crate-rand-hc-crate-latest]         [![badge][rand-crate-rand-hc-crate-badge-d]][rand-crate-rand-hc-crate-latest]
- rand\_pcg v0.2.1 → **v0.3**    [![badge][rand-crate-rand-pcg-crate-badge-v]][rand-crate-rand-pcg-crate-latest]       [![badge][rand-crate-rand-pcg-crate-badge-d]][rand-crate-rand-pcg-crate-latest]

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

v0.2.2 → **0.4**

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

v0.5.0 → **v0.6**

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

v1.3.2 → **v1**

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

v1.3.6 → **v1**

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

v1.4.0 → **v1**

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

v1.0.2 → **v3**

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

v1.0.0 → **v1**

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

v0.2.4 → **v0.2**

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

v1.0.0 → **v1**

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

v0.9.0 → **v0.10**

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

v0.1.3 → **v0.1**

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

v1.0.2 → **v1**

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

v1.5.3 → **v1**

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

v14.3.0 → **v15**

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

v0.2.0 → **v0.4**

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

v0.1.0 → **v0.1**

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

v0.3.6 → **v0.4**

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

v0.1.8 → **v0.1**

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

v0.5.0 → **v0.5**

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

v1.1.0 → **v1**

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

v1.2.0 → **v1**

##### Comments

## ライセンスまとめ

クレートの依存クレートや依存クレートの依存クレートなども含めると次のようになるらしい。

|ライセンス|クレートの名前|
|-|-|
|(MIT OR Apache-2.0) AND Unicode-DFS-2016| unicode-ident|
|0BSD| vec_mut_scan|
|Apache-2.0| alga, approx, approx, nalgebra-macros, simba, superslice|
|Apache-2.0 OR Apache-2.0 WITH LLVM-exception OR MIT| wasi|
|Apache-2.0 OR MIT| anyhow, arbitrary, ascii, autocfg, cfg-if, either, fixedbitset, getrandom, hashbrown, indexmap, itertools, itertools-num, itoa, lazy_static, leb128, libc, libm, log, maplit, matrixmultiply, ndarray, num, num-bigint, num-complex, num-complex, num-derive, num-integer, num-iter, num-rational, num-traits, once_cell, partial_ref, partial_ref_derive, paste, permutohedron, petgraph, ppv-lite86, proc-macro2, proconio, proconio-derive, quote, rand, rand_chacha, rand_core, rand_distr, rand_hc, rand_pcg, rand_xoshiro, rawpointer, regex, regex-syntax, rustc-hash, serde, serde_derive, smallvec, static_assertions, syn, text_io, thiserror, thiserror-impl, typenum, unicode-xid, varisat, varisat-checker, varisat-dimacs, varisat-formula, varisat-internal-macros, varisat-internal-proof, version_check|
|Apache-2.0 OR MIT OR Zlib| bytemuck, safe_arch, wide|
|BSD-3-Clause| memoise, nalgebra|
|CC0-1.0| ac-library-rs|
|MIT| argio, argio-macro, bitset-fixed, bitvec, funty, ordered-float, ordered-float, radium, synstructure, tap, whiteread, wyz|
|MIT OR Unlicense| aho-corasick, memchr|
|MPL-2.0+| bitmaps, im-rc, sized-chunks|

提案されているクレートをすべて含むプロジェクトを作って [cargo-license](https://crates.io/crates/cargo-license) を使うことで取得できます。
