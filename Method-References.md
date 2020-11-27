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
