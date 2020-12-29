# Type Inference

`型推論（type inference）`により、Javaコンパイラーはそれぞれのメソッド呼び出しと対応する定義を、型引数が適合するかどうか判定することによって紐付けることができる。推論のアルゴリズムは、引数の型・可能なら結果が代入される型や戻り値の型を決定する。最終的に、推論のアルゴリズムは、すべての引数に当てはまる最適な型を見つけようとする。

```java
  static <T> pick(T a1, T a2) { return a2; }
  // ...
    Serializable s = pick("d", new ArrayList<String>()); // 2番目の引数がSerializable型と判定される
```

## Type Inference and Instantiation of Generic Classes

ジェネリック クラスのインスタンス化の際に、型推論を利用する場合はダイアモンド演算子を使わなければならない。

```java
  Map<String, List<String>> myMap = new HashMap<String, List<String>>();

  // 型推論を使用
  Map<String, List<String>> myMap = new HashMap<>();

  // 未編集型なので警告される
  Map<String, List<String>> myMap = new HashMap(); // unchecked conversion warning
```

## Target Types

Javaコンパイラーは、ジェネリック メソッド呼び出しの型パラメーターを推論するために、ターゲット タイピングを使う。式の`ターゲット タイプ（target type）`はJavaコンパイラーが式の発生箇所によって予測するデータ型。

```java
public class Collections {

  static <T> List<T> emptyList();
}

  // ...
  List<String> listOne = Collections.emptyList(); // Java SE 7でも8でも動く
```

上記のステートメントは`List<String>`を期待しており、そのデータ型がターゲット タイプ。`emptyList`メソッドは`List<T>`型の値を返すので、型引数`T`が`String`でなければならないということを、コンパイラーが推論する。型証明（type witness）を使って、`T`の値を明示することもできる。

```java
  List<String> listOne = Collections.<String>emptyList();
```

Java SE 7では、型引数の値を明示しなければならない。

```java
  void processStringList(List<String> stringList) {
    // stringListを処理する
  }

  // Java SE 7ではエラーになる: List<Object> cannot be converted to List<String>
  processStringList(Collections.emptyList());

  // Java SE 7でも動く
  processStringList(Collections.<String>emptyList());
```
