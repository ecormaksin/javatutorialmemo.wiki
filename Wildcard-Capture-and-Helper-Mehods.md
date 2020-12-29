# Wildcard Capture and Helper Mehods

コンパイラーがワイルドカードの型を推定する場合がある。例えば、リストが`List<?>`として定義されていても、式を評価する時に特定の型に推定される。この流れは`ワイルドカード捕捉（wildcard capture）`として知られている。

"capture of"というフレーズを含むエラーメッセージが発生する時以外、ワイルドカード捕捉を気にする必要はほとんどない。

以下のサンプルは、コンパイル時に捕捉エラーが発生する。

```java
import java.util.List;

public class WildcardError {

  void foo(List<?> i) {
    i.set(0, i.get(0));
  }
}
```

この例では、コンパイラーがパラメーター`i`を`Object`型として処理する。`foo`メソッドが`List.set(int, E)`を呼び出す時、リストに挿入されているオブジェクトの型を確認できないので、エラーが発生する。このようなエラーが発生する時、変数に間違った型が代入されている、とコンパイラーが判断している。この問題を解決し、コンパイル時の型安全を強化するためにジェネリクスが導入された。

このコンパイル エラーを解決するには、ワイルドカードを捕捉する`private helper method`を作成する。

```java
public class WildcardFixed {

  void foo(List<?> i) {
    fooHelper(i);
  }

  // 型推論によってワイルドカードが捕捉されるように作成されたヘルパー メソッド
  private <T> void fooHelper(List<T> l) {
    l.set(0, l.get(0));
  }
}
```

慣習的に、ヘルパー メソッドは一般的に`originalMethodNameHelper`と命名される。
