# Anonymous Classes（匿名クラス）

匿名クラスはコードをより簡潔にできる。
定義と初期化を同時にできる。
名前がないことを除いてはローカル クラスのようなもの。
ローカル クラスを1度だけ使う必要がある場合に匿名クラスを使う。

## Declaring Anonymous Classes（匿名クラスの定義）

ローカル クラスがクラス定義である一方、匿名クラスは式（expressions）。
以下の`HelloWorldAnonymousClasses`の例では、ローカル変数`frenchGreeting`と`spanishGreeting`の初期化ステートメントで匿名クラスを使っている。一方、`englishGreeting`の初期化ではローカル クラスを使っている。

```java
public class HelloWorldAnonymousClasses {

  interface HelloWorld {
    public void greet();
    public void greetSomeone(String someone);
  }

  public void sayHello() {

    class EnglishGreeting implements HelloWorld {
      String name = "world";
      public void greet() {
        greetSomeone("world");
      }
      public void greetSomeone(String someone) {
        name = someone;
        System.out.println("Hello " + name);
      }
    }

    HelloWorld englishGreeting = new EnglishGreeting();

    HelloWorld frenchGreeting = new HelloWorld() {
      String name = "tout le monde";
      public void greet() {
        greetSomeone("tout le monde");
      }
      public void greetSomeone(String someone) {
        name = someone;
        System.out.println("Salut " + name);
      }
    };

    HelloWorld spanishGreeting = new HelloWorld() {
      String name = "mundo";
      public void greet() {
        greetSomeone("mundo");
      }
      public void greetSomeone(String someone) {
        name = someone;
        System.out.println("Hola, " + name);
      }
    };
    englishGreeting.greet();
    frenchGreeting.greetSomeone("Fred");
    spanishGreeting.greet();
  }

  public static void main(String... args) {
    HelloWorldAnonymousClasses myApp = new HelloWorldAnonymousClasses();
    myApp.sayHello();
  }
}
```

## Syntax of Anonymous Classes（匿名クラスの文法）

匿名クラスの式の構成要素

- `new`演算子
- 実装するインターフェイス名、または拡張するクラス名。前述の例では、匿名クラスがインターフェイス`HelloWorld`を実装している。
- コンストラクターへの引数を含む丸括弧。通常のクラス インスタンスの生成式と同じ。**注釈**: インターフェイスを実装する時はコンストラクターがない。そのため例のように引数なしの丸括弧を使う。
- クラス内の本体。より具体的には、メソッドの定義はできるがステートメントは定義できない。

匿名クラスは式なので、ステートメントの一部でなければならない。`frenchGreeting`の例では、オブジェクトを初期化するステートメントの一部。（そのため、末尾にセミコロンがある。）

## Accessing Local Variables of the Enclosing Scope, and Declaring and Accessing Members of the Anonymous Class

ローカル クラスのように匿名クラスも値を捕捉できる。外部スコープのローカル変数にアクセスできる。

- 匿名クラスは外部クラスのメンバーへアクセスできる。
- 匿名クラスは`final`または実質的に`final`ではない外部スコープの変数へアクセスできない。
- 入れ子クラスと同様、匿名クラスにおける（変数のような）型の定義は、同じ名前の外部スコープの定義を隠蔽してしまう。

匿名クラスはメンバーについてローカル クラスと同じ制約がある。

- staticな初期化処理やインターフェイスを定義できない。
- 定数として提供される静的メンバーへはアクセスできる。

匿名クラスでは以下のものを定義できる。

- フィールド
- 追加のメソッド（スーパー タイプ（super type）のメソッドを実装していないとしても？）
- ローカル クラス

コンストラクターは定義できない。

## Examples of Anonymous Classes

匿名クラスはGUIアプリでよく使われる。

例）JavaFXの`HelloWorld.java`

```java
// ...
public class HelloWorld extends Application {
  public static void main(String[] args) {
    launch(args);
  }

  @Override
  public void start(Stage primaryStage) {
    primaryStage.setTitle("Hello World!");
    Button btn = new Button();
    btn.setText("Say 'Hello World'");
    btn.setOnAction(new EventHandler<ActionEvent>() {

      @Override
      public void handle(ActionEvent event) {
        System.out.println("Hello World!");
      }
    });

    StackPane root = new StackPane();
    root.getChildren().add(btn);
    primaryStage.setScene(new Scene(root, 300, 250));
    primaryStage.show();
  }
}
```

`btn.setOnAction`メソッドの引数として匿名クラスが渡されている。
ただし、1つしかメソッドがない場合は[[Lambda Expressions]]（ラムダ式）を使うことができる。
匿名クラスは2つ以上のメソッドがあるインターフェイスを実装するのが望ましい。
