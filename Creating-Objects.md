# Creating Objects

オブジェクト作成の例

```java
Point originOne = new Point(23, 94);
```

1. **Declaration(定義)**: `Point(型名(クラス、インターフェイス)) originOne(変数名)`
2. **Instantiation(インスタンス化)**: `new`キーワード
3. **Initialization(初期化)**: コンストラクターの呼び出し

## Instantiating a Class

---

**注釈**
「クラスを初期化する」ということと、「オブジェクトを作成する」ことは同じこと。オブジェクトを作成する時、クラスの「インスタンス」を作成している（= クラスを「初期化」している）。

---

`new` 演算子の後にはコンストラクターを呼び出すための引数が必要。

`new` 演算子は作成されたオブジェクトの参照を返す。

`new` 演算子によって返された参照は、必ずしも変数に代入されれる必要はない。式の中で直接使うこともできる。

例）

```java
int height = new Rectangle().height;
```
