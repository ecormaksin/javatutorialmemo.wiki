# Nested Classes（入れ子クラス）

---

**注釈**  
`Nested Class（入れ子クラス）`は2つのカテゴリに分割される: static, non-static
static: `static nested class（静的入れ子クラス）`
non-static: `inner class（内部クラス、インナークラス）`

---

例）

```java
class OuterClass {
  // ...
  static class StaticNestedClass {
    // ...
  }
  class InnerClass {
    // ...
  }
}
```

インナークラスは外部クラスの他のメンバーへアクセスできる。（privateでも）

静的入れ子クラスは外部クラスの他のメンバーへアクセスできない。

入れ子クラスは`private, public, protected, package private`として定義できる。（通常のクラス(外部クラス)が`public`か`package private`としてのみ定義できるのとは違う。）

## Why Use Nested Classes?（入れ子クラスを使う理由）

- **1箇所のみで使うクラスを論理的にグループ化する方法であるため。** 1つのクラスだけで使うのであれば、内包して2つを一元管理するのが合理的。そのような"ヘルパー クラス"を入れ子にすることによりパッケージがより合理的になる。
- **隠蔽化を高めるため。**クラスAとクラスBがあるとする。クラスBはクラスAのprivateで定義されたメンバーへアクセスする必要があるとする。クラスBをクラスAの入れ子クラスにすることによって、それが実現できる。また、クラスB自体を他のクラスから隠蔽できる。
- **コードの可読性と保守性をより高めることができるため。**クラスを入れ子にすることで、そのクラスのコードを使うコードと密に関連付けられる。

## Static Nested Classes

静的クラス メソッドと同様、静的入れ子クラスは外部クラスに定義されたインスタンス変数やメソッドへ直接アクセスできない。オブジェクトの参照を通じてそれらを使う。

---

**注釈**  
静的入れ子クラスは、外部クラスのインスタンスメンバーと他のトップ レベル（入れ子ではない通常）のクラスと同じようにやりとりする。つまり、静的入れ子クラスは振る舞いの観点ではトップ レベル クラス。パッケージングの利便性の観点から他のトップ レベル クラスに包含されている。

---

静的入れ子クラスのアクセス方法

例）

```java
OuterClass.StaticNestedClass nestedObject = new OuterClass.StaticNestedClass();
```

## Inner Classed

インナー クラスはインスタンスに紐付けられているため、静的メンバーを定義できない。

インナー クラスをインスタンス化するためには、まず外部クラスをインスタンス化しなければならない。

例）

```java
class OuterClass {
  // ...
  class InnerClass {
    // ...
  }
}

// ...
OuterClass outerObject = new OuterClass();
OuterClass.InnerClass innerObject = outerObject.new InnerClass();
```

インナー クラスの特殊な形態2つ: [[Local Classes]](Local-Classes.md) と [[Anonymous-Classes]](Anonymous-Classes.md)

## Shadowing（隠蔽）

内部クラスに外部クラスと同じ名前の型の定義があると、内部クラスの定義が外部クラスの定義を隠してしまう。

例）

```java
public class ShadowTest {

  public int x = 0;

  class FirstLevel {

    public int x = 1;

    void methodInFirstLevel(int x) {
      System.out.println("x = " + x);                                 // 23
      System.out.println("this.x = " + this.x);                       // 1
      System.out.println("ShadowTest.this.x = " + ShadowTest.this.x); // 0
    }
  }

  public static void main(String... args) {
    ShadowTest st = new ShadowTest();
    ShadowTest.FirstLevel fl = st.new FirstLevel();
    fl.methodInFirstLevel(23);
  }
}
```

## Serialization

ローカルおよび匿名クラスを含むインナー クラスのシリアライズは極めて非推奨。
Javaコンパイラーがインナー クラスのような構成物をコンパイルする時、`synthetic constructs（合成構成物）`を生成する。それらはソース コード上に対応するものがないクラス、メソッド、フィールドなど。
合成構成物はJVMを変えることなくJavaの新しい言語機能を実装できる。
しかい、合成構成物は異なるJavaコンパイラーの実装ごとに変わる可能性がある。＝.classファイルが異なったものになる可能性がある。
そのため、インナー クラスを異なるJRE実装でシリアライズ／デシリアライズすると互換性の問題が発生するかもしれない。
詳細は[[Names of Method Parameters]]の「Implicit and Syntetic Parameters」を参照。
