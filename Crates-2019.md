## 利用可能なクレート（案）

AtCoderの2019年言語アップデート以降に利用できるクレート（案）です。（このページは誰でも編集できます）

| 機能 | クレート名 | バージョン | ビルド オプション （`features`など） | 補足情報 |
|:--|:--|:--|:--|:--|
| 競プロ用ユーティリティ集 | 入力関連: [proconio][proconio-crate] | 未定 | | [競プロの入力をスッキリ記述するマクロ][qiita-tanakh-read-macros] など |
| `f64`の`Ord`/`Eq`実装 | [ordered-float][ordered-float-crate] | 未定 | | |
| 剰余類 | [modint][modint-crate] | 未定 | | 最も使うであろう`U1000000007`が無い。自分で定義すると一行に収まるが324文字に達する。 (参考: [`U1000000000`][u1000000000-definition]) |
| BitSet | [bitset-fixed][bitset-fixed-crate] | 未定 | | C++の`bitset`に相当 |
| Permutation生成 | [permutohedron][permutohedron-crate] | 未定 | | C++の`next_permutation`に相当する機能を提供 |
| スライスの強化 | [superslice][superslice-crate] | 未定 | | C++の`lower_bound`, `upper_bound`に相当する機能を提供 |
| イテレータの強化 | [itertools][itertools-crate] | 未定 | | |
| RNG 擬似乱数 | [rand][rand-crate] | 未定 | 0.7では`small_rng`featureが必要？（[Slackでのコメント][slack-small-ring]）| |
| RNG 擬似乱数 | [sfmt][sfmt-crate] | 未定 | | [SIMD-oriented Fast Mersenne Twister (SFMT)][sfmt-homepage]のpure Rust実装 |
| 高速なHashMap | [hashbrown][hashbrown-crate] | 未定 | | 1.36.0の標準ライブラリからは従来の`HashMap`がこれに置き換わる。ハッシュ関数は引き続き`SipHash`を使用 |
| 高速なハッシュ関数 | [rustc-hash][rustc-hash-crate] | 未定 | | デフォルトの`SipHash`より速いのはもちろん、`FNV`より速いらしい（[hatooさんのツイート][twitter-rustc-hash-perf]） |
| 固定長配列上のベクタ | [smallvec][smallvec-crate], [arrayvec][arrayvec-crate] | 未定 | | ヒープ領域でなくスタック領域上にアロケートされるので高速かもしれない |
| 多バイト長整数、複素数 | [num][num-crate] | 未定 | | |
| 正規表現 | [regex][regex-crate] | 未定 | | |
| 代替ヒープアロケータ | [jemallocator][jemallocator-crate] | 未定 | | 条件によってはシステムアロケータより速い |
| 永続データ構造 | [im][im-crate], [im-rc][im-rc-crate] | 未定 | | im はスレッドセーフ、 im-rc はスレッドセーフでないが高速 |

[proconio-crate]: https://github.com/statiolake/proconio-rs
[ordered-float-crate]: https://crates.io/crates/ordered-float
[modint-crate]: https://crates.io/crates/modint
[bitset-fixed-crate]: https://github.com/hatoo/bitset-fixed
[permutohedron-crate]: https://crates.io/crates/permutohedron
[superslice-crate]: https://crates.io/crates/superslice
[itertools-crate]: https://crates.io/crates/itertools
[rand-crate]: https://crates.io/crates/rand
[sfmt-crate]: https://crates.io/crates/sfmt
[hashbrown-crate]: https://crates.io/crates/hashbrown
[rustc-hash-crate]: https://crates.io/crates/rustc-hash
[smallvec-crate]: https://crates.io/crates/smallvec
[arrayvec-crate]: https://crates.io/crates/arrayvec
[num-crate]: https://crates.io/crates/num
[regex-crate]: https://crates.io/crates/regex
[jemallocator-crate]: https://crates.io/crates/jemallocator
[im-crate]: https://crates.io/crates/im
[im-rc-crate]: https://crates.io/crates/im-rc

[u1000000000-definition]: https://docs.rs/typenum/1.10.0/typenum/consts/type.U1000000000.html
[qiita-tanakh-read-macros]: https://qiita.com/tanakh/items/0ba42c7ca36cd29d0ac8
[slack-small-ring]: https://rust-jp.slack.com/archives/CK3BA7GFR/p1559112886037200?thread_ts=1559039460.010500&cid=CK3BA7GFR
[twitter-rustc-hash-perf]: https://twitter.com/hatookov/status/1133744614412652545
[sfmt-homepage]: http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/SFMT/index-jp.html
