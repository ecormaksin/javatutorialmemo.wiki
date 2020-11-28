# Method References

匿名メソッドをを作成するためにラムダ式を使う。しかし、ラムダ式が既存のメソッドを呼び出すことしかしないことがある。そのような場合、既存のメソッドを名前で参照した方がより分かりやすくなることが多い。メソッド参照がこれを可能にする。メソッド参照はコンパクトで、すでに名前のあるメソッドに対する読み易いラムダ式。

[[Lambda Expressions]]で考察した`Person`クラスを再考察してみよう。

```java
public class Person {

  public enum Sex {
    MALE, FEMALE
  }

  String name;
  LocalDate birthday;
  Sex gender;
  String emailAddress;

  public int getAge() {
    // ...
  }

  public Calendar getBirthday() {
    return birthday;
  }

  public static int compareByAge(Person a, Person b) {
    return a.birthday.compareTo(b.birthday);
  }
}
```

SNSアプリのメンバーが配列に格納されており、年齢で配列を並べ替えたいとする。次のようなコードになるだろう。

```java
  Person[] rosterAsArray = roster.toArray(new Person[roster.size()]);

  class PersonAgeComparator implements Comparator<Person> {
    public int compare(Person a, Person b) {
      return a.getBirthday().compareTo(b.getBirthday());
    }
  }

  Arrays.sort(rosterAsArray, new PersonAgeComparator());
```

`sort`メソッドのシグネチャーは次の通り。

```java
  static <T> void sort(T[] a, Comparator<? super T> c)
```

`Comparator`インターフェイスは関数型インターフェイス。それゆえ、`Comparator`を実装したクラスを定義して新しいインスタンスを作るのではなく、ラムダ式を使える。

```java
  Arrays.sort(rosterAsArray,
    (Person a, Person b) -> {
      return a.getBirthday().compareTo(b.getBirthday());   }
  );
```

しかし、2つ`Person`インスタンスの誕生日を比較するメソッドは、すでに`Person.compareByAge`として存在する。ラムダ式の本体の代わりに、このメソッドを呼び出せる。

```java
  Arrays.sort(rosterAsArray,
    (a, b) -> Person.compareByAge(a, b)
  );
```

ラムダ式は既存のメソッドを呼び出しているので、ラムダ式の代わりにメソッド参照を使える。

```java
  Arrays.sort(rosterAsArray, Person::compareByAge);
```

`Person::compareByAge`のメソッド参照は、意味的に`(a, b) -> Person.compareByAge(a, b)`のラムダ式と意味的に同じ。それぞれが次の性質を持っている。

- パラメーター リスト（`(Person, Person)`）が`Comparator<Person>.compare`からコピーされる。
- 本体は`Person.compareByAge`メソッドを呼んでいる。

## Kinds of Method References

| 種類 | 例 |
| --- | --- |
| 静的メソッドへの参照 | `ContainingClass::staticMethodName` |
| 特定のオブジェクトのインスタンス メソッドへの参照 | `containingObject::instanceMethodName` |
| 特定の型の任意オブジェクトのインスタンス メソッドへの参照 | `ContainingType::methodName` |
| コンストラクターへの参照 | `ClassName::new` |

### Reference to a Static Method

`Person::compareByAge`は静的メソッドへの参照の例。

### Reference to an Instance Method of a Particular Object

例）

```java
  class ComparisonProvider {
    public int compareByName(Person a, Person b) {
      return a.getName().compareTo(b.getName());
    }

    public int compareByAge(Person a, Person b) {
      return a.getBirthday().compareTo(b.getBirthday());
    }

    ComparisonProvider myComparisonProvider = new ComparisonProvider();
    Arrays.sort(rosterAsArray, myComparisonProvider::compareByName);
  }
```

JREがメソッドの引数の型を類推する。（この例では`(Person, Person)`）

### Reference to an Instance Method of an Arbitrary Object of a Particular Type

例）

```java
  String[] stringArray = { "Barbara", "James", "Mary", "John",
    "Patricia", "Robert", "Michael", "Linda" };
  Arrays.sort(stringArray, String::compareToIgnoreCase);
```

`String::compareToIgnoreCase`のメソッド参照と同じラムダ式は`(String a, String b)`のパラメーター リストを持つ（`a`, `b`は説明上の恣意的な名前）。メソッド参照は`a.compareToIgnoreCase(b)`というメソッドを呼び出すことになる。

### Reference to a Constructor

`new`を使うことにより、静的メソッドの呼び出しと同じようにコンストラクターを参照できる。

例）

```java
  public static <T, SOURCE extends Collection<T>, DEST extends Collection<T>> 
    DEST transferElements (
      SOURCE sourceCollection,
      Supplier<DEST> collectionFactory) {

    DEST result = collectionFactory.get();
    for (T t : sourceCollection) {
      result.add(t);
    }

    return result;
  }
```

関数型インターフェイス`Supplier`は、引数なしでオブジェクトを返す`get`メソッドを持っている。そのため、次のようにラムダ式を使って`transferElements`を呼び出せる。

```java
  Set<Person> rosterSetLambda = 
    transferElements(roster, () -> { return new HashSet<>(); });
```

ラムダ式の代わりに、次のようにコンストラクターの参照を使える。

```java
  Set<Person> rosterSet = transferElements(roster, HashSet::new);
```

Javaコンパイラーは、`Person`型の要素を含む`HashSet`を作成すると類推する。
代わりに、次のように型を指定することもできる。

```java
  Set<Person> rosterSet = transferElements(roster, HashSet<Person>::new);
```
