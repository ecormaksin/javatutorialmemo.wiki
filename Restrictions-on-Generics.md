# Restrictions on Generics

ジェネリクスを効果的に使うためには、次の制限を考慮しなければならない。

- プリミティブ型でジェネリック型を初期化できない
- 型パラメーターのインスタンスを作成できない
- 型パラメーターの静的フィールドを定義できない
- パラメーター化された型でキャストやinstanceof演算子を使えない
- パラメーター化された型の配列を作成できない
- パラメーター化された型のオブジェクトを作成・キャッチ・スローできない
- 型パラメーターをそれぞれオーバーロードして型消去の結果が同じ未編集型になるメソッドをオーバーロードできない

## Cannot Instantiate Generics Types with Primitive Types

```java
  Pair<int, char> p = new Pair<>(8, 'a'); // NG。コンパイル エラー
```

```java
  Pair<Integer, Character> p = new Pair<>(8, 'a'); // OK
```

## Cannot Create Instances of Type Parameters

```java
  public static <E> void append(List<E> list) {
    E elem = new E(); // コンパイル エラー
    list.add(elem);
  }
```

応急措置として、リフレクションを通じて型引数のオブジェクトを作成できる。

```java
  public static <E> void append(List<E> list, Class<E> cls) throws Exception {
    E elem = cls.newInstance(); // OK
    list.add(elem);
  }

  // ...
    List<String> ls = new ArrayList<>();
    append(ls, String.class);
```

## Cannot Declare Static Fields Whose Types are Type Parameters

静的フィールドは対象クラスのオブジェクト内で共通なので、パラメーター化された型だと実際の型の特定ができなくなる。

```java
public class MobileDevice<T> {
  private static T os;
}

  // ...
  MobileDevice<Smartphone> phone = new MobileDevice<>();
  MobileDevice<Pager> pager = new MobileDevice<>();
  MobileDevice<TabletPC> pc = new MobileDevice<>();
  // phone.os, pager.os, pc.osがバラバラなので静的フィールドに型パラメーターを指定できない
```

## Cannot Use Casts or instanceof with Parameterized Types

Javaコンパイラーはジェネリック コードにおけるすべての型パラメーターを消去するので、ジェネリック型に対してどのパラメーター化された型が実行時に使われているか検証できない。

```java
  public static <E> void rtti(List<E> list) {
    if (list instanceof ArrayList<Integer>) { // コンパイル エラー
      // ...
    }
  }
```

rttiメソッドに受け渡されるパラメーター化された型のセットは次の通り:

```java
  S = { ArrayList<Integer>, ArrayList<String>, LinkedList<Character>, ... }
```

Javaランタイムは型パラメーターを追跡しないので、`ArrayList<Integer>`と`ArrayList<Integer>`の違いを識別できない。リストが`ArrayList`であることを検証するためにできることは、無限ワイルドカードを使うこと。

```java
  public static void rtti(List<?> list) {
    if (list instanceof ArrayList<?>) { // OK; instanceof演算子には具象型が必要となる
      // ...
    }
  }
```

無限ワイルドカードでパラメーター化していない限り、パラメーター化された型へキャストできない。

例）

```java
  List<Integer> li = new ArrayList<>();
  ArrayList<Number> ln = (List<Number>) li; // コンパイル エラー
```

しかし、型パラメーターが常に妥当で、キャストが許可されるケースがある。

```java
  List<String> l1 = ...;
  ArrayList<String> l2 = (ArrayList<String>) l1; // OK
```

## Cannot Create Arrays of Parameterized Types

パラメーター化された型の配列を作成できない。

例）

```java
  List<Integer>[] arrayOfLists = new List<Integer>[2]; // コンパイル エラー
```

次のコードは配列に異なる型が挿入された時に何が起こるかを示している。

```java
  Object[] strings = new String[2];
  strings[0] = "hi";  // OK
  strings[1] = 100; // ArrayStoreExceptionがスローされる
```

ジェネリックのリストに同じ操作を行うと問題になる。

```java
  Object[] stringLists = new List<String>[]; // コンパイル エラーになるが、仮にOKとする。
  stringLists[0] = new ArrayList<String>(); // OK
  stringLists[1] = new ArrayList<Integer>();  // ArrayStoreExceptionがスローされるべきだが、実行時に検出できない。
```

パラメーター化されたリストが実装可能だと、上記のコードでArrayStoreExceptionをスローできない。

## Cannot Create, Catch, or Throw Objects of Parameterized Types

ジェネリック クラスはThrowableクラスを直接的にも間接的にも拡張できない。

```java
  // Throwableを間接的に拡張
  class MathException<T> extends Exception { /* ... */ }  // コンパイル エラー

  // Throwableを直接的に拡張
  class QueueFullException<T> extends Throwable { /* ... */ }
```

メソッドは型パラメーターのインスタンスをキャッチできない。

```java
  public static <T extends Exception, J> void execute(List<J> jobs) {
    try {
      for (J job : jobs)
        // ...
    } catch (T e) { // コンパイル エラー
      // ...
    }
  }
```

ただし、throws節で型パラメーターを使える。

```java
class Parser<T extends Exception> {
  public void parse(File file) throws T { // OK
    // ...
  }
}
```

## Cannot Overload a Method Where the Formal Parameter Types of Each Overload Erase to the Same Raw Type

型消去後に同じシグネチャーになるメソッドをオーバーロードできない。

```java
// コンパイル エラー
public class Example {
  public void print(Set<String> strSet) {  }
  public void print(Set<Integer> intSet) {  }
}
```
