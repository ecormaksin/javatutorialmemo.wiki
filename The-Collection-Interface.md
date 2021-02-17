# The Collection Interface

## Traversing Collections

### Aggregate Operations

コレクション フレームワークが提供する"一括操作（bulk operations）"と、JDK8で導入された集合操作（aggregate operations）を混同してはいけない。重要な違いは、古いバージョンの一括操作（containsAll, addAll, など）がすべて要素を変更しうるのに対して、新しい集合操作は要素を変更しないこと。

### Iterators

次のような場合に、`for-each`の代わりに`Iterator`を使う。

- 現在の要素を削除する。`for-each`はイテレーターを隠すので、`remove`メソッドを呼び出せない。そのため、`for-each`はフィルタリングに適さない。
- 複数の要素を並列で繰り返す。
