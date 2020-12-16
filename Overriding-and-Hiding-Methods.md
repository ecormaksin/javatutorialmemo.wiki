# Overriding and Hiding Methods

## Instance Methods

サブクラスのインスタンス メソッドが、スーパークラスと同じシグネチャー（名前とパラメーターの数と型）と戻り値の型を持っている場合、スーパークラスのメソッドを`無視する（overrides）`。

スーパークラスのメソッドをオーバーライドする時、戻り値の型をサブタイプにできる。これを`共変戻り値（covariant return type）`と呼ぶ。

## Static Methods

サブクラスがスーパークラスと同じ静的メソッドを持っている場合、スーパークラスのメソッドを隠す(hides)。

インスタンス メソッドが無効になることと、静的メソッドが隠されることには大きな違いがある。

- インスタンス化したサブクラスをスーパークラスの変数へ代入した時、スーパークラスのメソッドを呼び出してもサブクラス側でオーバーライドしたメソッドが呼び出される。
- 静的メソッドを呼び出す時に、スーパークラスを指定するか／サブクラスを指定するかで、呼び出される静的メソッドは変わる。

例）

```java
public class Animal {
  public static void testClassMethod() {
    System.out.println("The static method in Animal");
  }
  public void testInstanceMethod() {
    System.out.println("The instance method in Animal");
  }
}

public class Cat extends Animal {
  public static void testClassMethod() {
    System.out.println("The static method in Cat");
  }
  public void testInstanceMethod() {
    System.out.println("The instance method in Cat");
  }

  public static void main(String[] args) {
    Cat myCat = new Cat();
    Animal myAnimal = myCat;
    Animal.testClassMethod(); // → The static method in Animal
    myAnimal.testInstanceMethod(); // → The instance method in Cat
  }
}
```

## Interface Methods

インターフェイスのデフォルト メソッドや抽象メソッドも、インスタンス メソッドと同じように継承される。しかし、クラスのスーパークラスとインターフェイスに、同じシグネチャーのデフォルト メソッドが複数ある場合、Java コンパイラーは名前の衝突を解消するための継承ルールに従う。

- インスタンス メソッドの方がインターフェイスのデフォルト メソッドより優先される。

例）

```java
public class Horse {
  public String identifyMyself() {
    return "I am a horse.";
  }
}
public interface Flyer {
  default public String identifyMyself() {
    return "I am able to fly.";
  }
}
public interface Mythical {
  default public String identifyMyself() {
    return "I am a mythical creature.";
  }
}
public class Pegasus extends Horse implements Flyer, Mythical {
  public static void main(String... args) {
    Pegasus myApp = new Pegasus();
    System.out.println(myApp.identifyMyself()); // → I am a horse.
  }
}
```

- 他の候補によってすでにオーバーライドされているメソッドは無視される。この状況はスーパータイプが共通の祖先を共有している時に発生する。

```java
public interface Animal {
  default public String identifyMyself() {
    return "I am an animal.";
  }
}
public interface EggLayer extends Animal {
  default public String identifyMyself() {
    return "I am able to lay eggs.";
  }
}
public interface FireBreather extends Animal {}
public class Dragon implements EggLayer, FireBreather {
  public static void main(String... args) {
    Dragon myApp = new Dragon();
    System.out.println(myApp.identifyMyself()); // → I am able to lay eggs.
  }
}
```

2つ以上のデフォルト メソッドが衝突したり、デフォルト メソッドが抽象メソッドと衝突した場合、コンパイル エラーになる。そのため、明示的にスーパータイプのメソッドを無効にしなければならない。

例）

```java
public interface OperateCar {
  // ...
  default public int startEngine(EncryptedKey key) {
    // 実装
  }
}
public interface FlyCar {
  // ...
  default public int startEngine(EncryptedKey key) {
    // 実装
  }
}
public class FlyingCar implements OperateCar, FlyCar {
  // ...
  public int startEngine(EncryptedKey key) {
    FlyCar.super.startEngine(key);
    OperateCar.super.startEngine(key);
  }
}
```

`super`キーワードの前は、呼び出すメソッドがデフォルト メソッドとして定義されているか、あるいは継承しているインターフェイスを直接指定しなければならない。この呼び出し方は、同じシグネチャーのデフォルト メソッドを持つインターフェイスが複数ある時だけでなく、継承元のデフォルト メソッドを呼び出す時に使える。

継承したインスタンス メソッドは実装元のインターフェイスの抽象メソッドを無効にする。

**注釈**: インターフェイスの静的メソッドは継承されない。

## Modifiers

オーバーライドしたメソッドは、オーバーライド対象のメソッドのアクセス範囲よりも大きくできる。例えば、スーパークラスの`protected`なインスタンス メソッドを、サブクラスでは`public`にできる。しかし、`private`にはできない。

スーパークラスのインスタンス メソッドを、サブクラスでは静的メソッドへ変更しようとすると、コンパイル エラーが発生する。逆（スーパークラスの静的メソッドを サブクラスではインスタンス メソッドにすること）も同様。

## Summary

以下の表は、スーパークラスと同じシグネチャーでメソッドを定義した場合の結果をまとめている。

| | スーパークラスのインスタンス メソッド | スーパークラスの静的メソッド |
| --- | --- | --- |
| サブクラスのインスタンス メソッド | オーバーライド（無効にする） | コンパイル エラー |
| サブクラスの静的メソッド | コンパイル エラー | 隠す |

---

**注釈**: サブクラスでは、スーパークラスから継承したメソッドをオーバーロードできる。オーバーロードしたメソッドは、スーパークラスのインスタンス メソッドを無効にしたり隠したりはしない。サブクラス特有の新しいメソッドになる。（ただし、メソッド名が同じになり可読性が下がるので、使用は控えるべき。[[Defining Methods]]より）

---
