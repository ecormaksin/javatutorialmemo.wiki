# Lambda Expressions

ラムダ式は機能をメソッドの引数として扱ったり、コードをデータとして扱ったりできる。

## Ideal Use Case for Lambda Expressions

［架空の前提］
SNSアプリを作っている。
特定の基準を満たしたユーザーに対して、メッセージ送信のような操作を管理者が行える機能を作りたい。

| 項目 | 説明 |
| --- | --- |
| 名前 | 選択したメンバーへアクションを実行する |
| 主要なアクター | 管理者 |
| 前提条件 | 管理者はシステムへログインしている |
| 事後条件 | 指定した条件に合致するメンバーにのみアクションが実行される |
| 主要な成功シナリオ | 1. 管理者は、アクションの対象となるメンバーの条件を決める。</br> 2. 管理者は、選択したメンバーへのアクションを決める。</br>3. 管理者は「実行」ボタンを押す。</br>4. システムは規定の条件に該当するすべてのメンバーを検索する。</br>5. システムは該当メンバー全員に規定のアクションを実行する。 |
| 発生頻度 | 1日に何度も |

このSNSアプリのメンバーは以下の`Person`クラスで表されるものとする。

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

  public void printPerson() {
    // ...
  }
}
```

SNSアプリのメンバーは`List<Person>`のインスタンスに保存されているものとする。

### Approach 1: Create Methods That Search for Members That Match One Characteristic

とても単純なアプローチは、性別や年齢のような1つの特徴に合致するメンバーを検索するメソッドをそれぞれ作成すること。

例）指定した年齢以上のメンバーを出力する

```java
  public static void printPersonsOlderThan(List<Person> roster, int age) {
    for (Person p : roster) {
      if (p.getAge() >= age) {
        p.printPerson();
      }
    }
  }
```

このアプローチはアプリが扱いにくいものになる可能性が高い。（新しいデータ型のような）アプリの更新によって動かなくなる可能性がある。新しいメンバー変数を導入し、それを使って年齢を計算するような変更を行った場合、APIを書き換えなくてはならない。また、このアプローチは不必要に限定的。例えば、指定した年齢より若いメンバーを出力したい場合は別のメソッドを定義しなければならない。

### Approach 2: Create More Generalized Search Methods

次のメソッドは`printPersonsOlderThan`より汎用的。指定した年齢の範囲内に合致するメンバーを出力する。

```java
  public static void printPersonsWithinAgeRange(List<Person> roster, int low, int high) {
    for (Person p : roster) {
      if (low <= p.getAge() && p.getAge() < high) {
        p.printPerson();
      }
    }
  }
```

特定の性別、特定の性別と年齢の範囲の組み合わせに該当するメンバーを出力したい場合はどうする？`Person`クラスに関係の状態や地理的な位置を追加する場合はどうなる？このメソッド（`printPersonsWithinAgeRange`）は`printPersonsOlderThan`より汎用的だが、考えうる検索条件に対するそれぞれのメソッドを作成しようとすると、やはり扱いづらいコードになる。代わりに基準を指定するコードを分割して別クラスにできる。

### Approach 3: Specify Search Criteria Code in a Local Class

以下のメソッドは指定した検索基準に該当するメンバーを出力する。

```java
  public static void printPersons(List<Person> roster, CheckPerson tester) {
    for (Person p : roster) {
      if (tester.test(p)) {
        p.printPerson();
      }
    }
  }

  interface CheckPerson {
    boolean test(Person p);
  }

  class CheckPersonEligibleForSelectiveService implements CheckPerson {
    public boolean test(Person p) {
      return p.gender == Person.Sex.MALE &&
        p.getAge() >= 18 &&
        p.getAge() <= 25;
    }
  }

  // ...

  public static void main(String... args) {
    printPersons(roster, new CheckPersonEligibleForSelectiveService());
  }
```

このアプローチは多少扱いやすくはなっている。`Person`クラスの構造を変更した場合でも、メソッドを書き直す必要がない。しかし、追加のコード（インターフェイスと実行したい検索に対するローカル クラス）が必要になる。`CheckPersonEligibleForSelectiveService`はインターフェイスを実装しているので、ローカル クラスの代わりに匿名クラスを使ってクラス作成を不要にできる。

### Approach 4: Specify Search Criteria Code in an Anonymous Class

```java
  printPersons(
      roster,
      new CheckPerson() {
        public boolean test(Person p) {
          return p.getGender == Person.Sex.MALE
            && p.getAge() >= 18
            && p.getAge() <= 25;
        }
      }
  );
```

このアプローチはそれぞれの検索のために新しいクラスを作成する必要がないので、コード量は減る。しかし、`CheckPerson`インターフェイスがメソッド1つだけであることを考えると、まだコード量が多い。この場合に、匿名クラスの代わりにラムダ式を使うことができる。

### Approach 5: Specify Search Criteria Code with a Lambda Expression

`CheckPerson`インターフェイスは`関数型インターフェイス`。関数型インターフェイスは単一の抽象メソッドを持つあらゆるインターフェイスのこと。（関数型インターフェイスは1つ以上のデフォルト メソッドやstaticなメソッドを持っている場合がある。）関数型インターフェイスは単一の抽象メソッドのみを持つので、実装する時に名前を省略できる。この時、匿名クラスの式を使う代わりに、ラムダ式を使うことができる。

```java
  printPersons(
    roster,
    (Person p) -> p.getGender() == Person.Sex.MALE
      && p.getAge() >= 18
      && p.getAge() <= 25
  );
```

インターフェイス`CheckPerson`を使っている箇所で、標準的な関数型インターフェイスを使うことができる。そのことにより、さらにコード量を減らせる。

### Approach 6: Use Standard Functional Interfaces with Lambda Expressions

`CheckPerson`インターフェイスの`test`メソッドは、引数を1つ受け取り`boolean`を返す。このようなメソッドは非常にシンプルで、わざわざ定義する価値はあまりない。そのため、JDKはいくつかの標準的な関数型インターフェイスを`java.util.function`パッケージに定義している。

例えば、`CheckPerson`の代わりに`Predicate<T>`インターフェイスを使える。このインターフェイスはメソッド`boolean test(T t);`を持っている。

```java
  interface Predicate<T> {
    boolean test(T t);
  }
```

`Predicate<T>`インターフェイスはジェネリック インターフェイスの例。ジェネリックな型は1つ以上の型パラメーターを`<>`内に指定する。このインターフェイスは型パラメーター`T`を1つだけ持つ。ジェネリック型を実際の型引数で定義または初期化する時、パラメーター化された型を持つ。例えば、パラメーター化された型`Predicate<Person>`は次のようになる。

```java
  interface Predicate<Person> {
    boolean test(Person t);
  }
```

このパラメーター化された型は、`CheckPerson.boolean test(Person p)`と同じ戻り値型とパラメーターを持つメソッドを含んでいる。そのため、次のメソッド例のように`CheckPerson`を`Predicate<T>`に置き換えられる。

```java
  public static void printPersonsWithPredicate(
    List<Person> roster, Predicate<Person> tester) {

    for (Person p : roster) {
      if (tester.test(p)) {
        p.printPerson();
      }
    }
  }
```

結果的に`Approach 3: Specify Search Criteria Code in a Local Class`で`printPersons`を呼び出した時と、この`printPersonsWithPredicate`メソッドの呼び出しは同じになる。

```java
  printPersonsWithPredicate(
    roster,
    p -> p.getGender() == Person.Sex.MALE
      && p.getAge() >= 18
      && p.getAge() <= 25
  );
```

このような箇所以外でもラムダ式を使うことができる。次のアプローチではラムダ式を使う別の方法を示す。

### Approach 7: Use Lambda Expressions Throughout Your Application

`printPerson`メソッドを呼び出す代わりに、`tester`によって規定された基準を満たす`Person`インスタンスに異なるアクションの実行を指定できる。

このアクションをラムダ式で規定できる。`printPerson`と同様のラムダ式（`Person`型のオブジェクトを1つ引数に持ち、返り値はvoid）を作りたいとする。ラムダ式を使うためには、関数型インターフェイスを実装する必要がある。この場合、`Person`型の引数を1つ受け取り、voidを返す抽象メソッドを持つ関数型インターフェイスが必要になる。``
