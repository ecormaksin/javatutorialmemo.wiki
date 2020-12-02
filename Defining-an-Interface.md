# Defining an Interface

インターフェイスの構成要素

- 修飾子（public, privateなど）
- `interface`キーワード
- （もしあれば）カンマ区切りの継承元のインターフェイス
- インターフェイスの本体

例）

```java
public interface GroupedInterface extends Interface1, Interface2, Interface3 {

  // 定数の宣言
  
  // 自然対数の基数？（base of natural logarithms）
  double E = 2.718282;

  // メソッド シグネチャー
  void doSomeThing (int i, double x);
  int doSomeThingElse(String s);
}
```

クラスが単一のクラスしか継承できないのに対して、インターフェイスはいくつでもインターフェイスを継承できる。

## The Interface Body

- 抽象メソッド
- デフォルト メソッド
- 静的メソッド

メソッドはすべて暗黙的に`public`なので修飾子を省略できる。

定数を定義できる。インターフェイスで定義されるすべての定数は暗黙的に`public static final`。この修飾子も省略できる。

