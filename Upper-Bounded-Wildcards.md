# Upper Bounded Wildcards

変数に対する制約を緩和したい時に`上限ワイルドカード（upper bounded wildcard）`を使える。例えば、`List<Integer>`, `List<Double>`, `List<Number>`で動作するメソッドを作りたいとする。上限ワイルドカードを使ってこれを実現できる。

上限ワイルドカードの定義

```java
  <? extends [上限となるクラスやインターフェイス]>
```

`Number`や`Number`のサブタイプ（`Integer`, `Double`, `Float`など）のリストで動作するメソッドを作成するには、`List<? extends Number>`を定義する。
