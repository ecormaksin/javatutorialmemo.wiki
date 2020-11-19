# Passing Information to a Method or a Constructor

**注釈**  
`パラメーター(parameter)`はメソッドを定義する際の変数を表す。
`引数(argument)`はメソッドを呼び出す時に受け渡す実際の変数。
引数は定義のパラメーターの型と順番が合っていなければならない。

## Parameter Types（パラメーターの型）

**注釈**  
メソッドにメソッドを受け渡したい時は`ラムダ式（lambda expression）`や`メソッド参照（method reference）`を使う。

## Arbitrary Number of Arguments（任意の数の引数）

メソッドに受け渡す引数の数が変動する際に、`varargs（可変引数）`を使う。
これは配列の作成をショートカットしている。

メソッド内部では可変引数も配列として扱う。

メソッドを呼び出す時は配列、引数の羅列のどちらでもよい。

## Passing Reference Data Type Arguments（参照データ型の引数を受け渡す）

オブジェクトのような参照データ型のパラメーターもメソッドには`値`で受け渡しされる。メソッドの呼び出しが終わった時、受け渡した参照は変わらない。

オブジェクトのフィールドの値は、適切なアクセスレベルがあれば、メソッド内で変更されうる。

例）`Circle`オブジェクトを動かす任意のクラスのメソッド

```java
public void moveCircle(Circle circle, int deltaX, int deltaY) {
  // 円の座標を x+deltaX, y+deltaY へ移動するコード
  circle.setX(circle.getX() + deltaX);
  circle.setY(circle.getY() + deltaY);

  // circleへ新しい参照を代入するコード
  circle = new Circle(0, 0); // メソッドの呼び出し元へは影響しない
}
```
