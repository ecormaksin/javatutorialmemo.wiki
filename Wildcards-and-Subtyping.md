# Wildcards and Subtyping

ジェネリック クラスやインターフェイス間の関係を作成するためにワイルドカードを使える。

```java
  List<? extends Integer> intList = new ArrayList<>();
  List<? extends Number> numList = intList; // OK List<? extends Integer>はList<? extends Number>
```
