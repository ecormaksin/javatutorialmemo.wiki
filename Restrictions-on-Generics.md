# Restrictions on Generics

ジェネリクスを効果的に使うためには、次の制限を考慮しなければならない。

- プリミティブ型でジェネリック型を初期化できない
- 型パラメーターのインスタンスを作成できない
- 型パラメーターの静的フィールドを定義できない
- パラメーター化された型でキャストやinstanceof演算子を使えない
- パラメーター化された型の配列を作成できない
- パラメーター化された型のオブジェクトを作成・キャッチ・スローできない
- 型消去後に同じシグネチャーになるメソッドをオーバーロードできない（※文自体の意味が不明のため、セクション内の第1文を採用）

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
    if (list instanceof ArrayList<Integer>) {
      // ...
    }
  }
```
