# Guidelines for Wildcard Use

上限ワイルドカード、下限ワイルドカードを使うべき状況を検討するに際して、変数に次の2つの機能があると考えるのが有用。

**入力変数（An "In" Variable）**
コードにデータを提供する変数。2つの引数を持ったコピーメソッド`copy(src, dest)`の場合、変数`src`がコピー対象のデータを提供しているので、入力変数。

**出力変数（An "Out" Variable）**
コードの他の場所で使うためにデータを保持する変数。`copy(src, dest)`メソッドの例では、`dest`がコピー後のデータを保持するので、出力変数。

もちろん、入力変数と出力変数、2つの機能を同時に果たす変数もある。

---

**ワイルドカードのガイドライン**

- 入力変数は上限ワイルドカードとして定義する。
- 出力変数は下限ワイルドカードとして定義する。
- 入力変数が`Object`クラスで定義されたメソッドからアクセスされる場合は、無限ワイルドカードを使う。
- 入力変数および出力変数の両方としてアクセスする必要がある場合は、ワイルドカードを使ってはいけない。

---

上記のガイドラインは、メソッドの戻り値には当てはまらない。戻り値にワイルドカードを使うと、そのメソッドの呼び出し元でワイルドカードを考慮しなければいけないので、使うべきではない。

`List<? extends ...>`で定義されたリストは、読み取り専用とみなせる。しかし、厳格な保証があるわけではない。

例）

```java
class NatualNumber {

  private int i;

  public NaturalNumber(int i) { this.i = i; }
}

class EvenNumber extends NaturalNumber {

  public EvenNumber(int i) { super(i); }
}

  // ...
  List<EvenNumber> le = new ArrayList<>();
  List<? extends NaturalNumber> ln = le;
  ln.add(new NaturalNumber(35)); // コンパイル エラー
```

次の操作は可能。

- nullの追加
- clearの呼び出し
- イテレーターを取得してremoveを呼び出す
- ワイルドカードを捕捉してリストから読み込んだ要素を書き込む。

`List<? extends NaturalNumber>`として定義されたリストに新しい要素を保存したり、既存の要素を変更したりできないので、読み取り専用とみなせる。
