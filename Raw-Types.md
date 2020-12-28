# Raw Types

`未編集型？（raw type）`は型引数のないジェネリック クラスやインターフェイスの名前。

例）

```java
public class Box<T> {
  public void set(T t) { /* ... */ }
}

  // パラメーター化された型
  Box<Integer> intBox = new Box<>();

  // 未編集型
  Box rawBox = new Box();
```

JDK 5.0より前、（`Collections`クラスのような）多くのAPIクラスはジェネリックではなかったので、未編集型は古いコードに現れる。未編集型を使う時はObjectクラスを扱っていることになる。後方互換性のため、パラメーター化された型を未編集型へ代入することが許可されている。

```java
  Box<String> stringBox = new Box<>();
  Box rawBox = stringBox; // OK
```

未編集型をパラメーター化された型へ代入する場合は警告が発生する。

```java
  Box rawBox = new Box();
  Box<Integer> intBox = rawBox; // warning: unchecked conversion
```

ジェネリック型に定義されたジェネリック メソッドを呼び出すために、未編集型を使う場合も警告が発生する。

```java
  Box<String> stringBox = new Box<>();
  Box rawBox = stringBox;
  rawBox.set(8);  // warning: unchecked invocation to set(T)
```

警告は、未編集型がジェネリック型のチェックを無視していることを表す。つまり、実行時まで安全ではないコードの検出が遅れる。そのため、未編集型を使うべきではない。

## Unchecked Error Messages

古いコードとジェネリックなコードが混在する時、次のような警告メッセージが発生する。

```java
Note: Example.java uses unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.
```

"unchecked"という言葉は、コンパイラーが型安全を保証するために必要な型情報が不足していることを意味する。"unchecked"警告はデフォルトでは無効にされているが、コンパイラーはヒントをくれる。すべての"unchecked"警告を見るためには、`-Xlint:unchecked`オプションをつけて再コンパイルする。

完全にunchecked警告を無効にするには、`-Xlint:-unchecked`フラグを使う。`@SuppressWarnings("unchecked")`アノテーションはunchecked警告を抑制する。
