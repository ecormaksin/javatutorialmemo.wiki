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

このアクションをラムダ式で規定できる。`printPerson`と同様のラムダ式（`Person`型のオブジェクトを1つ引数に持ち、返り値はvoid）を作りたいとする。ラムダ式を使うためには、関数型インターフェイスを実装する必要がある。この場合、`Person`型の引数を1つ受け取り、voidを返す抽象メソッドを持つ関数型インターフェイスが必要になる。`Consumer<T>`インターフェイスは、この性質を備えた`void accept(T t)`メソッドを持っている。以下のメソッドは`p.printPerson()`を、`accept`メソッドを呼び出す`Consumer<Person>`インスタンスで置き換えている。

```java
  public static void processPersons(
    List<Person> roster,
    Predicate<Person> tester,
    Consumer<Person> block) {
      for (Person p : roster) {
        if (tester.test(p)) {
          block.accept(p);
        }
      }
  }
```

結果として、次のメソッド呼び出しは`Approach 3: Specify Search Criteria Code in a Local Class`で`printPersons`を呼び出した時と同じになる。

```java
  processPersons(
    roster,
    p -> p.getGender() == Person.Sex.MALE
      && p.getAge() >= 18
      && p.getAge() <= 25,
    p -> p.printPerson()
  );
```

メンバーのプロフィールを出力すること以上のアクションを実行したい場合はどうすればよいだろう？メンバーのプロフィールを検証したり、連絡先を検索したりしたいとする。この場合、値を返す抽象メソッドを備えた関数型インターフェイスが必要になる。`Function<T, R>`インターフェイスはメソッド`R apply(T t`を持っている。次のメソッドはパラメーター`mapper`によって規定されたデータを検索し、パラメーター`block`によって規定されたアクションを検索されたデータに対して実行する。

```java
  public static void processPersonsWithFunction(
    List<Person> roster,
    Predicate<Person> tester,
    Function<Person, String> mapper,
    Consumer<String> block) {

    for (Person p : roster) {
      if (tester.test(p)) {
        String data = mapper.apply(p);
        block.accept(data);
      }
    }
  }
```

次のメソッドは、`roster`（名簿）内の義務兵役（Selective Service ）の条件に適合するメンバーからメール アドレスを検索し、出力する。

```java
  processPersonsWithFunction(
    roster,
    p -> p.getGender() == Person.Sex.MALE
      && p.getAge() >= 18
      && p.getAge() <= 25,
    p -> p.getEmailAddress(),
    email -> System.out.println(email)
  );
```

### Approach 8: Use Generics More Extensively

次のコードはあらゆるデータ型の要素を含む集合をパラメーターとして受け取る汎用的なバージョン。

```java
  public static <X, Y> void processElements (
    Iterable<X> source,
    Predicate<X> tester,
    Function<X, Y> mapper,
    Consumer<Y> block) {

    for (X p : source) {
      if (tester.test(p)) {
        Y data = mapper.apply(p);
        block.accept(data);
      }
    }
  }
```

義務兵役に適合するメンバーのメール アドレスを出力するためには、`processElements`メソッドを次のように呼び出す。

```java
  processElements(
    roster,
    p -> p.getGender() == Person.Sex.MALE
      && p.getAge() >= 18
      && p.getAge() <= 25,
    p -> p.getEmailAddress(),
    email -> System.out.println(email)
  );
```

上記のアクションを集合操作（aggregate operation）で置き換えられる。

### Approach 9: Use Aggregate Operations That Accept Lambda Expressions as Parameters

```java
  roser
    .stream()
    .filter(
      p -> p.getGender() == Person.Sex.MALE
        && p.getAge() >= 18
        && p.getAge() <= 25)
    .map(p -> p.getEmailAddress())
    .forEach(email -> System.out.println(email));
```

以下の表は`processElements`メソッドのそれぞれの操作と集合操作を対応づけたもの。

| `processElements`の操作 | 集合操作 |
| --- | --- |
| オブジェクトの発生元を取得する | Stream<E> stream() |
| `Predicate`オブジェクトに該当するオブジェクトを絞り込む | Stream<T> filter(Predicate<? super T> predicate) |
| オブジェクトを`Function`オブジェクトによって規定された別の値へマッピングする | <R> Stream<R> map(Function<? super T, ? extends R> mapper) |
| `Consumer`オブジェクトによって規定されたアクションを実行する | void forEach(Consumer<? super T> action) |

集合操作は直接集合から操作するのではなく、ストリームから要素を処理する。（そのため最初に`stream`メソッドが呼び出されている。）`stream`は要素の連続。集合と違って、要素を格納するデータ構造ではない。代わりに、ストリームは集合のようなデータの発生元から、パイプラインを通じて値を伝達する。`pipeline`はストリーム操作の連続。前述の例だと`filter-map-forEach`。加えて集合操作は一般的にラムダ式をパラメーターとして受け取る。そのため振る舞いをカスタマイズできる。

集合操作に関する詳細な検討は[[Aggregate Operations]]を参照のこと。

## Lambda Expressions in GUI Applications

GUIのアプリケーションでキーボード操作・マウス操作・スクロール操作のようなイベントを処理するためには、イベントハンドラーを作るのが典型的。その際、特定のインターフェイスの実装も含まれる。多くの場合、イベント ハンドラーのインターフェイスは関数型インターフェイス。単一のメソッドのみを持っている傾向にある。

JavaFXのHelloWorld.javaの例で、匿名クラスをラムダ式に置き換えられる。

```java
  btn.setOnAction(new EventHandler<ActionEvent>() {

    @Override
    public void handle(ActionEvent event) {
      System.out.println("Hello World!");
    }
  });

  // ...

  btn.setOnAction(
    event -> System.out.println("Hello World!");
  );
```

## Syntax of Lambda Expressions

ラムダ式の構成要素

- `()`で囲まれたカンマ区切りのパラメーターのリスト。`CheckPerson.test`メソッドは`Person`クラスのインスタンスを表す`p`のパラメーター1つを受け取る。</br>**注釈**: ラムダ式ではパラメーターのデータ型を省略できる。パラメーターが1つの場合は`()`も省略できる。
- 矢印のトークン `->`
- 本体。単一式やステートメントのブロックで構成される。単一式の場合はJavaのランタイムがその式を評価して値を返す。`return`ステートメントは式ではないので、ラムダ式では大括弧`{}`で囲む必要がある。戻り値が`void`のメソッドは`{}`で囲む必要はない。

ラムダ式はメソッド定義のように見えることが多い。ラムダ式を匿名メソッドと考えることもできる。

次の`Calculator`は、1つ以上のパラメーターを受け取るラムダ式の例。

```java
public class Calculator {

  interface IntegerMath {
    int operation(int a, int b);
  }

  public int operateBinary(int a, int b, IntegerMath op) {
    return op.operation(a, b);
  }

  public static void main(String... args) {

    Calculator myApp = new Calculator();
    IntegerMath addition = (a, b) -> a + b;
    IntegerMath subtraction = (a, b) -> a - b;
    System.out.println("40 + 2 = " + myApp.operateBinary(40, 2, addition));
    System.out.println("20 - 10 = " + myApp.operateBinary(20, 10, subtraction));
  }
}
```

## Accessing Local Variables of the Enclosing Scope

ローカル クラスや匿名クラスと同様、ラムダ式は値を捕捉する。
しかし、ローカル クラスや匿名クラスと違って、隠蔽の問題は発生しない。
スーパー タイプからいかなる名前も継承しないし、新たなスコープを導入することもない。
ラムダ式の定義は、取り囲まれた環境にあると解釈される。

```java
import java.util.function.Consumer;

public class LambdaScopeTest {

  public int x = 0;

  class FirstLevel {

    public int x = 1;

    void methodInFirstLevel(int x) {

      // 次のステートメントは「ステートメントA」でコンパイル エラーになる。
      // "local variables referenced from a lambda expression must be final or effectively final"

      // x = 99;

      Consumer<Integer> myConsumer = (y) ->
      {
        System.out.println("x = " + x); // x = 23 // ステートメントA
        System.out.println("y = " + y); // y = 23
        System.out.println("this.x = " + this.x); // this.x = 1
        System.out.println("LambdaScopeTest.this.x = " + LambdaScopeTest.this.x); // LambdaScopeTest.this.x = 0
      };

      myConsumer.accept(x);
    }
  }

  public static void main(String... args) {
    LambdaScopeTest st = new LambdaScopeTest();
    LambdaScopeTest.FirstLevel fl = st.new FirstLevel();
    fl.methodInFirstLevel(23);
  }
}
```

ラムダ式`myConsumer`の定義で使っている`y`を`x`に置き換えると、ラムダ式は新しいスコープを作らないのでコンパイル エラーが発生する。"variable x is already defined in method methodInFirstLevel(int)"そのため、外部スコープのフィールド・メソッド・変数へ直接アクセスできる。

## Target Typing

ラムダ式の型をどうやって決めるか？既存の例を思い出してみよう。

```java
  p -> p.getGender() == Person.Sex.MALE
    && p.getAge() >= 18
    && p.getAge() <= 25
```

このラムダ式は次の2つのメソッドで使われた。

- `Approach 3: Specify Search Criteria Code in a Local Class`の`public static void printPersons(List<Person> roster, CheckPerson tester)`
- `Approach 6: Use Standard Functional Interfaces with Lambda Expressions`の`public void printPersonsWithPredicate(List<Person> roster, Predicate<Person> tester)`

Javaランタイムが`printPersons`メソッドを呼び出す時、`CheckPerson`というデータ型を期待している。しかし、`printPersonsWithPredicate`メソッドを呼び出す時は、`Predicate<Person>`というデータ型を期待している。これらのメソッドが期待しているデータ型のことを`target type（ターゲット型）`と呼ぶ。ラムダ式の型を決めるために、Javaコンパイラーはコンテキストのターゲット型やラムダ式が使われている状況を活用する。ラムダ式が使えるのは、Javaコンパイラーがターゲット型を決められる状況の時だけ。

- 変数の宣言
- 代入
- return文
- 配列の初期化
- メソッドやコンストラクターの引数
- ラムダ式の本体
- 条件式、`?:`
- キャスト式

### Target Types and Method Arguments

メソッドの引数に関して、Javaコンパイラーは他に2つの言語機能（オーバーロード（overload resolution）と型引数の推論(type argument inference)）を使ってターゲット型を決める。

次の2つの関数型インターフェイス（`java.lang.Runnable`と`java.util.concurrent.Callable<V>`）を見てみよう。

```java
  public interface Runnable {
    void run();
  }

  public interface Callable<V> {
    V call();
  }
```

`Runnable.run`メソッドは値を返さない。一方、`Callable<V>.call`は値を返す。

`invoke`メソッドを次のようにオーバーロードしているとする。

```java
  void invoke(Runnable r) {
    r.run();
  }

  <T> T invoke(Callable<T> c) {
    return c.call();
  }
```

次のステートメントでは、どちらのメソッドが呼び出されるだろうか？

```java
  String s = invoke(() -> "done");
```

メソッドは値を返すので、`invoke(Callable<T>)`メソッドが呼び出される。この場合、ラムダ式`() -> "done"`の型は`Callable<T>`になる。

## Serialization

ターゲット型とその捕捉された引数が直列化可能であれば、ラムダ式を直列化できる。しかし、インナー クラスと同様、ラムダ式の直列化は極めて非推奨となっている。

