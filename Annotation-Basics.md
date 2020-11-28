# Annotation Basics

## Where Annotations Can Be Used

アノテーションは定義に適用できる。: クラス・フィールド・メソッド・他のプログラム要素
アノテーションが定義に使われる時は、それぞれの行に書くのが慣習。

Java SE 8からは型の使用時にも適用できるようになった。

例）

- クラス生成式

```java
  new @Interned MyObject();
```

- 型キャスト

```java
  myString = (@NonNull String) str;
```

- `implements`節

```java
  class UnmodifiableList<T> implements @Readonly List<@Readonly T>  { ... }
```

- スローされる例外の定義

```java
  void monitorTemperature() throws @Critical TemperatureException { ... }
```

上記のような形式のアノテーションを`型アノテーション（type annotation）`と呼ぶ。
