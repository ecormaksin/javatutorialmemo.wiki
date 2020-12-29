# Unbounded Wildcards

`無限ワイルドカード（unbounded wildcard）`型は、`List<?>`のようにワイルドカード文字（?）を使って定義される。この`List<?>`は`不明型のリスト（a list of unknown type）`と呼ばれる。

無限ワイルドカードが有効な2つのシナリオ

1. `Object`クラスで提供されている機能を使ったメソッドを作成している場合。
2. 型パラメーターに依存しないジェネリック クラスでメソッドを使うコードの場合。例えば、`List.size`や`List.clear`。`Class<T>`のほとんどのメソッドは`T`に依存しないので、`Class<?>`がよく使われる。

例）

```java
  public static void printList(List<Object> list) {
    for (Object elem : list)
      System.out.println(elem + " ");
    System.out.println();
  }
```

`printList`の目的はあらゆる型のリストを出力することだが、上記のメソッドでは`Object`インスタンスのリストのみを出力するのでうまくいかない。`List<Integer>`, `List<String>`, `List<Double>`などを出力できない。なぜなら、`List<Object>`のサブタイプではないため。ジェネリックな`printList`メソッドを作成するには、`List<?>`を使う。

```java
  public static void printList(List<?> list) {
    for (Object elem : list)
      System.out.println(elem + " ");
    System.out.println();
  }
````

`List<Object>`と`List<?>`は同じではない。`List<Object>`には、`Object`や`Object`のサブタイプを挿入できる。`List<?>`にはnullしか挿入できない。
