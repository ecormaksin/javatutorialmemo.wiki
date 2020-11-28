# Predefined Annotation Types

## Annotation Types Used by the Java Language

`java.lang`で定義されているアノテーション型は`@Deprecated`, `@Override`, `@SuppressWarnings`

### @Deprecated 

要素が非推奨となる場合、Javadocでも`@deprecated`タグを記載すべき。（アノテーションとコメント タグでは最初が大文字／小文字で違う。）

### @SuppressWarnings

すべてのコンパイラーの警告はカテゴリーに属する。Javaの言語仕様には2つのカテゴリーがある: `deprecation`と`unchecked`。`unchecked`の警告はジェネリクス導入前に書かれた古いコードでインターフェイスを実装している場合に発生しうる。複数カテゴリーの警告を抑制する場合は次のような文法を使う。

```java
@SuppressWarnings({"unchecked", "deprecation"})
```

### @SafeVarargs

メソッドやコンストラクターへ適用された場合、そのコードが`varargs`パラメーターに対して潜在的に安全ではない操作をしないことを断定している。このアノテーション型が使われた場合、`varargs`に関係した`unchecked`警告が抑制される。

### @FunctionalInterface

Java SE 8から導入された。型の定義がJavaの言語仕様で定義された関数型インターフェイスであることを意図している。

## Annotations That Apply to Other Annotations

他のアノテーションに適用するアノテーションのことを`メタ アノテーション（meta-annotation）`と呼ぶ。

### @Retention

`@Retention`アノテーションはマークされたアノテーションがどのように保管されるかを規定する。

- `RetentionPolicy.SOURCE` ソースコードのレベルのみで保管され、コンパイラーには無視される。
- `RetentionPolicy.CLASS` コンパイル時にコンパイラーによって保管され、JVMには無視される。
- `RetentionPolicy.RUNTIME` JVMによって保管されるので、実行環境で使われる可能性がある。

### @Documented

このアノテーションが付与された要素はJavadocツールを使って文書化されるべきであることを示す。

### @Target

適用可能な要素を制限するために使う。

- `ElementType.ANNOTATION_TYPE`
- `ElementType.CONSTRUCTOR`
- `ElementType.FIELD`
- `ElementType.LOCAL_VARIABLE`
- `ElementType.METHOD`
- `ElementType.PACKAGE`
- `ElementType.PARAMETER`
- `ElementType.TYPE`

### @Inherited

アノテーション型がスーパークラスから継承されうることを示す。（デフォルトではtrueではない。）ユーザーがアノテーション型を問い合わせてこの型のアノテーションがない時、クラスのスーパークラスがアノテーション側について問い合わせされる。このアノテーションはクラス定義にのみ適用可能。

### @Repeatable

Java SE 8で導入された。同じ定義や型の使用について1回以上適用可能なことを示す。
