# Generic Methods

`ジェネリック メソッド（generic method）`は、独自の型パラメーターを導入するメソッド。ジェネリック型と似ているが、型パラメーターの範囲がメソッドに限定される。ジェネリック クラスのコンストラクターと同様、静的メソッドも非静的メソッドも定義できる。

ジェネリック メソッドの文法

- 戻り値の前に<>で囲まれた型パラメーターのリストを記述する。

ジェネリック メソッドを呼び出す時は、`型推論（type inference）`により、型パラメーターの指定が不要になる。

```java
public class Util {
  public static <K, V> boolean compare(Pair<K, V> p1, Pair<K, V> p2) {
    return p1.getKey().equals(p2.getKey()) && 
          p1.getValue().equals(p2.getValue());
  }
}

public class Pair<K, V> {

  private K key;
  private V key;

  // コンストラクター・setter・getterは省略
}

  // ...
  Pair<Integer, String> p1 = new Pair<>(1, "apple");
  Pair<Integer, String> p2 = new Pair<>(2, "pear");
  boolean same = Util.<Integer, String>compare(p1, p2);
  // 通常は型推論により、型パラメーター不要
  boolean same = Util.compare(p1, p2);
```
