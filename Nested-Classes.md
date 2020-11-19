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

インナークラスは包含元クラスの他のメンバーへアクセスできる。（privateでも）

静的入れ子クラスは包含元クラスの他のメンバーへアクセスできない。

入れ子クラスは`private, public, protected, package private`として定義できる。（通常のクラス(外部クラス)が`public`か`package private`としてのみ定義できるのとは違う。）

## Why Use Nested Classes?（入れ子クラスを使う理由）

- **1箇所のみで使うクラスを論理的にグループ化する方法であるため。** 1つのクラスだけで使うのであれば、内包して2つを一元管理するのが合理的。そのような"ヘルパー クラス"を入れ子にすることによりパッケージがより合理的になる。
- **隠蔽化を高めるため。**クラスAとクラスBがあるとする。クラスBはクラスAのprivateで定義されたメンバーへアクセスする必要があるとする。クラスBをクラスAの入れ子クラスにすることによって、それが実現できる。また、クラスB自体を他のクラスから隠蔽できる。
- **コードの可読性と保守性をより高めることができるため。**クラスを入れ子にすることで、そのクラスのコードを使うコードと密に関連付けられる。
