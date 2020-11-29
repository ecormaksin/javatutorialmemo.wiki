# Repeating Annotations

定義や型の使用に対して同じアノテーションを適用したい状況がある。Java SE 8から`repeateing annotations`により、このことが可能になった。

例えば、UNIXのcronサービスのように、指定した時刻や特定のスケジュールでメソッドを実行可能にするタイマー サービスを使うコードを書いているとする。`doPeriodicCleanup`メソッドを月末と毎週金曜日の午後11時に実行するようタイマーをセットしたいとする。タイマーをセットするために`@Schedule`アノテーションを作成して`doPeriodicCleanup`メソッドに2回適用する。コードは次のようになる。

```java
  @Schedule(dayOfMonth="last")
  @Schedule(dayOfWeek="Fri", hour="23")
  public void doPeriodicCleanup() { ... }
```

前述の例はメソッドにアノテーションを適用しているけれども、通常のアノテーションを使いたい箇所であればどこでもアノテーションを繰り返すことができる。例えば、未認証時のアクセス例外を処理するためのクラスがあるとする。対象のクラスに`@Alert`アノテーションをマネージャーと管理者用に付与するとする。

```java
  @Alert(role="Manager")
  @Alert(role="Administrator")
  public class UnauthorizedAccessException extends SecurityException { ... }
```

互換性のために`repeateing annotations`はJavaコンパイラーによって自動生成される`container annotation`に格納される。`repeateing annotations`を使用するには2つの定義が必要になる。

## Step 1: Declare a Repeatable Annotation Type

対象のアノテーション型には、`@Repeatable`メタ アノテーションを付与しなければならない。

例）

```java
import java.lang.annotation.Repeatable;

@Repeatable(Schedules.class)
public @interface Schedule {
  String dayOfMonth() default "first";
  String dayOfWeek() default "Mon";
  int hour() default 12;
}
```

`@Repeatable`メタ アノテーションの括弧内の値が、Javaコンパイラーが`repeating annotations`を格納するために生成する`container annotaion`の型。この例では、格納するアノテーション型は`Schedules`になる。そのため、繰り返しの`@Schedule`アノテーションは`@Schedules`アノテーションに格納される。

最初の定義なしで同じアノテーションを定義しようとするとコンパイル時にエラーになる。

## Step 2: Declare the Containing Annotaion Type

コンテナー アノテーション型は配列型の`value`要素を持っていなければならない。配列型のコンポーネントは繰り返し可能なアノテーション型でなければならない。

```java
public @interface Schedules {
  Schedule[] value();
}
```

## Retrieving Annotations

リフレクションAPIの中には、アノテーションを検索できるメソッドがいくつかある。`AnnotatedElement.getAnnotation(Class<T>)`は単一のアノテーションを返す。対象クラスに複数のアノテーションが含まれる場合は、コンテナー アノテーションを最初に取得することで、格納されたアノテーションを取得できる。Java SE 8では、コンテナー アノテーション内をスキャンして複数のアノテーションを1度に取得できる`AnnotatedElement.getAnnotaionsByType(Class<T>)`のようなメソッドが導入された。

## Design Considerations

アノテーション型を設計する時、その型の`カーディナリティ（cardinality）`を考慮しなければならない。アノテーションを使わないことも可能だし、1回使うことも、`@Repeatable`アノテーションをつけることで複数回使うこともできる。`@Target`メタ アノテーションを使うことで、アノテーションが使える場所を制限することもできる。使うプログラマーができる限り柔軟性があって強力だと感じるように、アノテーションを注意して設計することが重要。
