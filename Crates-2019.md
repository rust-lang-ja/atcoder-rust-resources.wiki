## 利用可能なクレート（案）

AtCoderの2019年言語アップデート以降に利用できるクレート（案）です。（このページは誰でも編集できます）

### 標準ライブラリを補完する

Rust の標準ライブラリにないが、他のいくつかの言語では標準の機能であって、かつ競プロ以外でも広く使われているもの。

| 機能 | クレート名 | バージョン | ビルド オプション （`features`など） | 補足情報 |
|:--|:--|:--|:--|:--|
| 多バイト長整数、複素数 | [num][num-crate] | 0.2.0 | | |
| RNG 擬似乱数 | [rand][rand-crate], rand_chacha, rand_pcg | 0.6.5, 0.1.1, 0.1.2 | 0.7では`small_rng`featureが必要（[Slackでのコメント][slack-small-ring]）| sfmt 0.5.0がrand 0.6.xに依存しているのでrand 0.6.5を採用する |
| 正規表現 | [regex][regex-crate] | 1.1.7 | | |
| staticアイテムの遅延初期化 | [lazy_static][lazy-static-crate] | 1.3.0 | | |
| 〃 | [once\_cell][once-cell-crate] | 0.2.1 | | マクロ無し。localなアイテムも作れる (注: [`#1`][once-cell-issue-1]) |
| `f64`の`Ord`/`Eq`実装 | [ordered-float][ordered-float-crate] | 1.0.2 | | |
| ASCII文字列 | [ascii][ascii-crate] | 0.9.1 | | 英数字などのASCII文字専用の文字列。文字にインデックスでアクセスしたり、substringを簡単に作ったりできる |
| Permutation生成 | [permutohedron][permutohedron-crate] | 0.2.4 | | C++の`next_permutation`に相当する機能を提供 |
| スライスの強化 | [superslice][superslice-crate] | 1.0.0 | | C++の`lower_bound`, `upper_bound`に相当する機能を提供 |
| イテレータの強化 | [itertools][itertools-crate] | 0.8.0 | | |
| 永続データ構造 | [im][im-crate], [im-rc][im-rc-crate] | 13.0.0 | | im はスレッドセーフ、 im-rc はスレッドセーフでないが高速 |
| BitSet | [bitset-fixed][bitset-fixed-crate] | 0.1.0 | | **知名度低** C++の`bitset`に相当 |

### 競技プログラミングに特化したもの

競技プログラミング特化型だが、競プロの面白さを損なわない範囲（ズルにならない範囲）で便利になるもの。

| 機能 | クレート名 | バージョン | ビルド オプション （`features`など） | 補足情報 |
|:--|:--|:--|:--|:--|
| 競プロの入出力サポート | [proconio][proconio-crate], [proconio-derive][proconio-derive-crate] | 0.3.0, 0.1.5 | | **知名度低** 参考：[競プロの入力をスッキリ記述するマクロ][qiita-tanakh-read-macros] |
| modint | [modtype][modtype-crate] | 0.7.0 | | **知名度低** 普通の整数型などと同じ感覚で扱うだけで自動的に`mod`を取ってくれる (参考: [C++での使用例][modtype-example]) |


### 高速化するもの

セキュリティなどの理由から高速性が犠牲になっている機能を置き換え、特にマラソンにおいて威力を発揮するもの。

| 機能 | クレート名 | バージョン | ビルド オプション （`features`など） | 補足情報 |
|:--|:--|:--|:--|:--|
| RNG 擬似乱数 | [sfmt][sfmt-crate] | 0.5.0 | | [SIMD-oriented Fast Mersenne Twister (SFMT)][sfmt-homepage]のpure Rust実装 |
| 高速なHashMap | [hashbrown][hashbrown-crate] | 0.4.0 | | 1.36.0の標準ライブラリからは従来の`HashMap`がこれに置き換わる。ハッシュ関数は引き続き`SipHash`を使用 |
| 高速なハッシュ関数 | [rustc-hash][rustc-hash-crate] | 1.0.1 | | デフォルトの`SipHash`より速いのはもちろん、`FNV`より速いらしい（[hatooさんのツイート][twitter-rustc-hash-perf]） |
| 固定長配列上のベクタ | [smallvec][smallvec-crate], [arrayvec][arrayvec-crate] | 0.6.10, 0.4.10 | | ヒープ領域でなくスタック領域上にアロケートされるので高速かもしれない |
| 代替ヒープアロケータ | [jemallocator][jemallocator-crate], jemalloc-ctl | 0.3.2, 0.3.3 | | 条件によってはシステムアロケータより速い |


[proconio-crate]: https://crates.io/crates/proconio
[proconio-derive-crate]: https://crates.io/crates/proconio-derive
[ordered-float-crate]: https://crates.io/crates/ordered-float
[modtype-crate]: https://crates.io/crates/modtype
[ascii-crate]: https://crates.io/crates/ascii
[bitset-fixed-crate]: https://crates.io/crates/bitset-fixed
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
[im-crate]: https://crates.io/crates/im
[im-rc-crate]: https://crates.io/crates/im-rc
[regex-crate]: https://crates.io/crates/regex
[lazy-static-crate]: https://crates.io/crates/lazy_static
[once-cell-crate]: https://crates.io/crates/once_cell
[once-cell-issue-1]:https://github.com/matklad/once_cell/issues/1
[jemallocator-crate]: https://crates.io/crates/jemallocator

[modtype-example]: http://noshi91.hatenablog.com/entry/2019/03/31/174006
[qiita-tanakh-read-macros]: https://qiita.com/tanakh/items/0ba42c7ca36cd29d0ac8
[slack-small-ring]: https://rust-jp.slack.com/archives/CK3BA7GFR/p1559112886037200?thread_ts=1559039460.010500&cid=CK3BA7GFR
[twitter-rustc-hash-perf]: https://twitter.com/hatookov/status/1133744614412652545
[sfmt-homepage]: http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/SFMT/index-jp.html

