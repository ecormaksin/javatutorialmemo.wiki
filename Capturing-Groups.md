# Capturing Groups

## Numbering

例）: `((A)(B(C)))`

4つのグループがある。

1. ((A)(B(C)))
2. (A)
3. (B(C))
4. (C)

式の中のグループの個数を調べるには、matcherオブジェクトのgroupCountメソッドを使う。

特殊なグループ（グループ0）は、常に式全体を表す。これはgroupCountが返す個数には含まれない。

## Backreferences

正規表現グループは後続の再呼び出しのために、`後方参照（backreferences）`を通じてメモリへ保存される。

例）

正規表現: `(\d\d)\1`
合致する文字列: `1212`
