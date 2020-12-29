# Generics, Inheritance, and Subtypes

型に互換性がある限り、ある型を別の型に代入できる。例えば、`Integer`は`Object`のサブタイプなので、`Integer`を`Object`へ代入できる。

```java
  Object someObject = new Object();
  Integer someInteger = new Integer(10);
  sumeObject = someInteger; // OK
```

オブジェクト指向の用語では、この関係を"is-a"と呼ぶ。`Integer`は`Number`のサブタイプでもあるので、次のコードも同様に妥当。

```java
  public void someMethod(Number n) {/* ... */}

  someMethod(new Integer(10)); // OK
  someMethod(new Double(10.1)); // OK
```

ジェネリクスにも同じことが当てはまる。

```java
  Box<Number> box = new Box<Number>();
  box.add(new Integer(10)); // OK
  box.add(new Double(10.1)); // OK
```

ただし、型パラメーターが一致しない場合はエラーになる。

```java
  public void boxTest(Box<Number> n) { /* ... */ }
```

`boxTest`の引数として、`Box<Integer>`や`Box<Double>`を指定できない。
`Integer`は`Number` のサブタイプでも、`Box<Integer>`は`Box<Number>`のサブタイプではない。`Box<Integer>`と
`Box<Number>`の共通の親は`Object`。

## Generic Classes and Subtyping

型引数が一貫している限り、サブタイプの関係は保持される。

```text
Collection<String>
↑
List<String>
↑
ArrayList<String>
```

```java
interface PayloadList<E, P> extends List<E> {
  void setPayload(int index, P val);
}
```

```text
Collection<String>
↑
List<String>
↑
PayloadList<String, String>, PayloadList<String, Integer>, PayloadList<String, Exception>
```
