# Generic Types

## Type Parameter Naming Conventions

- E - 要素（Javaのコレクション フレームワークで広く使われる）
- K - キー
- N - 数
- T - 型
- V - 値
- S, U, V など - 2番目, 3番目, 4番目の型

## Invoking and Instantiating a Generic Type

---

**型パラメーター（type parameter）と型引数（type argument）**: `Foo<T>`の`T`は型パラメーター、`Foo<String>`の`String`は型引数。

---

ジェネリック型の呼び出しは一般的に`パラメーター化された型（parameterized type）`と呼ばれる。

## The Diamond

Java SE 7以降、ジェネリック型のコンストラクターを呼び出すために必要な型引数を、コンパイラーが判定できる限りは空の型引数（<>）で置き換えられる。この括弧は略式で`ダイアモンド（diamond）`と呼ばれる。

## Parameterized Types

型パラメーター（KやV）を、パラメーター化された型（List<String>）と置き換えられる。

```java
  OrderedPair<String, Box<Integer>> p = new OrderedPair<>("primes", new Box<Integer>(...));
```
