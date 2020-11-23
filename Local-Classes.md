# Local Classes（ローカル クラス）

- `ブロック（block）`内で定義される
- `{}`内にある、0以上のステートメントのグループ
- メソッドの本体でよく定義されている

## Declaring Local Classes

どんなブロック内でも定義できる。

例）
2つの電話番号を検証する。
`validatePhoneNumber`メソッド内で`PhoneNumber`クラスを定義している。

```java
public class LocalClassExample {

  static String regularExpression = "[^0-9]";

  public static void validatePhoneNumber(String phoneNumber1, String phoneNumber2) {

    final int numberLength = 10;

    // JDK8以降で有効
    // int numberLength = 10;

    class PhoneNumber {

      String formattedPhoneNumber = null;

      PhoneNumber(String phoneNumber) {
        // numberLength = 7; // このステートメントが有効だと、実質的にfinalではなくなるのでコンパイル エラーになる。
        String currentNumber = phoneNumber.replaceAll(regularExpression, "");
        if (currentNumber.length() == numberLength) {
          formattedPhoneNumber = currentNumber;
        } else {
          formattedPhoneNumber = null;
        }
      }

      public String getNumber() {
        return formattedPhoneNumber;
      }

      // JDK8以降で有効
      // public void printOriginalNumbers() {
      //   System.out.println("Original numbers are " + phoneNumber1 + " and " + phoneNumber2);
      // }
    }

    PhoneNumber myNumber1 = new PhoneNumber(phoneNumber1);
    PhoneNumber myNumber2 = new PhoneNumber(phoneNumber2);

    // JDK8以降で有効
    // myNumber1.printOriginalNumbers();

    if (myNumber1.getNumber() == null) {
      System.out.println("First number is invalid");
    } else {
      System.out.println("First number is " + myNumber1.getNumber()); // → First number is 1234567890
    }
    if (myNumber2.getNumber() == null) {
      System.out.println("Second number is invalid"); // → こちらが出力される
    } else {
      System.out.println("Second number is " + myNumber2.getNumber());
    }
  }

  public static void main(String... args) {
    validatePhoneNumber("123-456-7890", "456-7890");
  }
}
```

## Accessing Members of Enclosing Class

ローカル クラスは外部クラスのメンバーへアクセスできる。
前述の例では、`PhoneNumber`クラスのコンストラクターで`LocalClassExample.regularExpression`へアクセスしている。

ローカル クラスはfinalとして定義されたローカル変数へもアクセスできる。
ローカル クラスが外部ブロックのローカル変数やパラメーターへアクセスするとき、それらを`capture（捕捉）`している。

---

Java SE 8からの変更点

- ローカル クラスは外部ブロックで`final`または`effectively final（実質的にfinal）`となっているローカル変数やパラメーターへアクセスできるようになった。
「実質的に」というのは初期化されて以降に値が変更されないこと。

- メソッド内でローカル クラスを定義した場合に、メソッドのパラメーターへアクセスできるようになった。

---

### Shadowing（隠蔽）とローカル クラス

ローカル クラスで定義した型名と外部スコープで定義した型名が同じだと、外部スコープ側の定義が隠蔽されてしまう。`Shadowing`を参照。

## Local Classes are Similar to Inner Classes

staticメンバーを定義できないという点で、ローカル クラスはインナー クラスと似ている。

`validatePhoneNumber`のようなstaticメソッド内の`PhoneNumber`のようなローカルクラスは、外部クラス（例だと`LocalClassExample`）のstaticメンバー（例だと`regularExpression`）にのみアクセスできる。`regularExpression`がstaticでない場合は、"non-static variable regularExpression cannot be referenced from a static context."のようなコンパイル エラーが発生する。

ローカル クラスは外側のブロックのインスタンス メンバーへアクセスできるのでstaticではない。そのため、staticの定義を含むことができない。

インターフェイスはstaticなため、ブロック内で定義できない。

例）以下のコードは、インターフェイス`HelloThere`がメソッド`greetInEnglish`の中で定義されているので、コンパイルできない。

```java
  public void greetInEnglish() {
    interface HelloThere {
      public void greet();
    }
    class EnglishHelloThere implements HelloThere {
      public void greet() {
        System.out.println("");
      }
    }
  }
```

ローカル クラスでは静的初期化ブロックやインターフェイスを定義できない。

例）以下のコードは、メソッド`EnglishGoodbye.sayGoodbye`がstaticで定義されているのでコンパイルできない。コンパイラーは次のようなエラーを生成する`"modifier 'static' is only allowed in constant variable declaration"`。

```java
public void sayGoodbyeInEnglish() {
  class EnglishGoodbye {
    public static void sayGoodbye() {
      System.out.println("Bye bye");
    }
  }
  EnglishBoodbye.sayGoodbye();
}
```

ローカル クラスは定数としてstaticなメンバーを持つことができる。

例）

```java
  public void sayGooodbyeInEnglish() {
    class EnglishGoodbye {
      public static final String farewell = "Bye bye";
      public void sayGoodbye() {
        System.out.println(farewell);
      }
    }
    EnglishGoodbye myEnglishGoodbye = new EnglishGoodbye();
    myEnglishGoodbye.sayGoodbye();
  }
```
