# Object as a Superclass

`java.lang.Object`クラスはクラス階層ツリーの最上位に位置する。すべてのクラスは直接的あるいは間接的に`Object`クラスの子孫。すべてのクラスは`Object`クラスのインスタンス メソッドを継承している。それらのメソッドを使う時は、対象クラスに適合するように`Object`クラスのメソッドをオーバーライドする必要がある。

チュートリアルで扱われる`Object`クラスから継承したメソッド

- `protected Object clone() throws CloneNotSupportedException`  
対象オブジェクトのコピーを作成して返す。
- `public boolean equals(Object obj)`  
他のオブジェクトがこのオブジェクトと等しいかどうかを判定する。
- `protected void finalize() throws Throwable`  
ガーベージ コレクションがそのオブジェクトへの参照がなくなったと判定した時に、ガーベージ コレクターによって呼び出される。
- `public final Class getClass()`  
そのオブジェクトの実行時クラスを返す。
- `public int hashCode()`  
そのオブジェクトに対するハッシュ コード値を返す。
- `public String toString()`  
そのオブジェクトの文字列表現を返す。

`Object`クラスの`notify, notifyAll, wait`メソッドはすべて、プログラムで独立して動いているスレッドの振る舞いを同期する役割を果たす。

- `public final void notify()`
- `public final void notifyAll()`
- `public final void wait()`
- `public final void wait(long timeout)`
- `public final void wait(long timeout, int nanos)`

## The clone() Method

あるクラス、またはそのスーパークラスの1つが、`Cloneable`インターフェイスを実装している場合、既存のオブジェクトからコピーを作成するために`clone()`メソッドを使える。

```java
  aCloneableObject.clone();
```

このメソッドの`Object`クラスの実装は、`clone()`メソッドを呼び出されたオブジェクトが`Cloneable`インターフェイスを実装しているか検証するようになっている。もしそのオブジェクトが`Cloneable`インターフェイスを実装していない場合、`clone()`メソッドは`CloneNotSupportedException`をスローする。

`clone()`メソッドは次のように定義されなければならない。

```java
  protected Object clone() throws CloneNotSupportedException
```

または

```java
  public Object clone() throws CloneNotSupportedException
```

`clone()`メソッドを呼び出されたオブジェクトが、`Cloneable`インターフェイスを実装している場合、`clone()`メソッドの`Object`クラスの実装は、元のオブジェクトと同じクラスを作成し、新しいオブジェクトのメンバー変数が元のオブジェクトのメンバー変数と同じ値になるように初期化するようになっている。

自作クラスをクローン可能にする最も簡単な方法は、クラス定義に`implements Cloneable`を追加すること。そうすることによって、`clone()`メソッドを呼び出せるようになる。

`Object`クラスの`clone()`メソッドのデフォルトの振る舞いでうまくいくクラスもある。しかし、外部オブジェクトへの参照を含むオブジェクトの場合は、`clone()`メソッドの振る舞いを修正するために、オーバーライドする必要があるかもしれない。そうでない場合、あるオブジェクトによって行われた外部オブジェクトへの変更が、そのクローンにも影響してしまう可能性がある。その状態では、元のオブジェクトとそのクローンは独立していないことになる。それらを分離するためには、そのオブジェクトと外部オブジェクトをクローンするように`clone()`メソッドをオーバーライドしなければならない。

## The equals() Method

`Object`クラスの`equals()`メソッドは、2つのオブジェクトが等しいかどうかを判定するために等価演算子（==）を使う。プリミティブ データ型であれば、これは正しい結果になる。しかし、オブジェクトの場合はそうではない。`Object`クラスの`equals()`メソッドは、そのオブジェクトの**参照**が等しいかどうかを検証している。つまり、比較されるオブジェクトが正確に同じオブジェクトかどうかを検証している。

2つのオブジェクトが等価（同じ情報を含む）の意味で等しいかどうかを検証するためには、`equals()`メソッドをオーバーライドしなければならない。

例）

```java
public class Book {

  //...

  public boolean equals(Object obj) {
    if (obj instanceof Book)
      return ISBN.equals((Book)obj.getISBN());
    else
      return false;
  }
}
```

---

**注釈**: `equals()`メソッドをオーバーライドする場合は、`hashCode()`メソッドもオーバーライドしなければならない。

---

## The finalize() Method

`Object`クラスは`finalize()`メソッドというコールバック メソッドを提供している。オブジェクトが未使用になった時に呼び出される。`Object`クラスの`finalize()`メソッドの実装は何もしない。

`finalize()`メソッドはシステムによって自動的に呼び出されるが、呼び出されるとしてもタイミングは不安定。そのため、リソースのクリーンアップのためにこのメソッドに頼ってはいけない。例えば、入出力を実施した後にファイル記述子をクローズしなかった場合に、ファイル記述子が不足するかもしれない。

## The getClass() Method

`getClass()`メソッドをオーバーライドすることはできない。

`getClass()`メソッドは`Class`オブジェクトを返す。`Class`オブジェクトは、そのクラスに関する情報を取得するためのメソッドを持っている。例）名前（`getSimpleName()`）、スーパークラス（`getSuperclass()`）、実装しているインターフェイス（`getInterfaces()`）

`java.lang.Class`クラスは、50以上のメソッドを持っている。例）クラスがアノテーションかどうか（`isAnnotation()`）、インターフェイス（`isInterface()`）、列挙型（`isEnum()`）、オブジェクトのフィールドが何か（`getFields()`）、どのようなメソッドがあるか（`getMethods()`）、など。

## The hashCode() Method

`hashCode()`メソッドによって返される値は、そのオブジェクトのハッシュ コード（16進数で表されるオブジェクトのメモリー アドレス）。

定義によれば、2つのオブジェクトが等しい場合、それらのハッシュ コードも等しくなければならない。`equals()`メソッドをオーバーライドする場合、2つのオブジェクトを等価とする方法を変更していることになる。そのため、`Object`クラスの`hashCode()`メソッドの実装は無効になる。そのため、`equals()`メソッドをオーバーライドする場合は、`hashCode()`メソッドもオーバーライドしなければならない。

## The toString() Method

自作クラスでは、常に`toString()`メソッドをオーバーライドすることを検討すべき。

`Object`クラスの`toString()`メソッドはオブジェクトの文字列表現を返す。それはデバッグ時に非常に役立つ。オブジェクトの文字列表現は、そのオブジェクト次第。

オブジェクトの文字列表現を表示するために、`toString()`メソッドを`System.out.println()`と組み合わせることができる。
