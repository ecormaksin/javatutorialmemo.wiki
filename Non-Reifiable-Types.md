# Non-Reifiable Types

型消去は、型パラメーターと型引数に関する情報をコンパイラーが消去する。型消去は、可変引数のパラメーターが`非具象型（non-reifiable type）`を持つメソッドにも関連する。

## Non-Reifiable Types

`具象型（reifiable type）`は実行時に型に関する情報が十分に利用可能な型のこと。プリミティブ型、非ジェネリック型、未編集型や無限ワイルドカードの呼び出しを含む。

非具象型は、型消去によってコンパイル時に情報が消去されている型のこと。無限ワイルドカードとして定義されていないジェネリクス型の呼び出しが対象。非具象型は実行時に必要な情報を十分に保持していない。非具象型の例はList<String>とList<Number>。JVMは実行時にこれらの違いを識別できない。instanceof演算子や配列における要素のように、非具象型が使えない状況がある。

## Heap Pollution

`ヒープ汚染（heap pollution）`は、パラメーター化された型の変数が、パラメーター化された型ではないオブジェクトを参照している時に起こる。この状況は、コンパイル時にプログラムが未検証警告（unchecked warning）を発生させる操作をしている場合に起こる。（未編集型とパラメーター化された型が混在している時や、未検証のキャストを実行する時、可変入力引数を含むジェネリック メソッドなど）

通常の状況で、すべてのソースコードを同時にコンパイルする場合は、潜在的なヒープ汚染を注意喚起するために未検証警告が発生する。ソースコードを分割して部分部分でコンパイルする場合、ヒープ汚染の潜在的なリスクを検出することが難しくなる。警告なしでコンパイルできる場合、ヒープ汚染は起こらない。

## Potential Vulnerabilities of Varargs Methods with Non-Reifiable Formal Parameters

可変入力引数を含むジェネリック メソッドは、ヒープ汚染を起こす可能性がある。

例）

```java
public class ArrayBuilder {

  public static <T> void addToList(List<T> listArg, T... elements) {
    for (T x : elements) {
      listArg.add(x);
    }
  }

  public static void faultyMethod(List<String>... l) {
    Object[] objectArray = l; // 妥当。ただし潜在的にヒープ汚染を引き起こす
    objectArray[0] = Arrays.asList(42);
    String s = l[0].get(0); // ClassCastExceptionがここでスローされる
  }
}
```

コンパイラーは可変引数を配列へ変換する。しかし、Java言語はパラメーター化された型の配列を生成することを許可していない。

## Prevent Warnings from Varargs Methods with Non-Reifiable Formal Parameters

パラメーター化された型の可変引数メソッドを定義し、メソッド内で`ClassCastException`や他の同様の例外が発生しないことを保証できるのであれば、`@SafeVarargs`アノテーションを付加することによって警告の発生を抑えられる。（静的メソッドやコンストラクターではないメソッドの定義が対象。）

あまり望ましくはないが、`@SuppressWarnings({"unchecked", "varargs"})`を付加することによって、警告を抑えることもできる。
