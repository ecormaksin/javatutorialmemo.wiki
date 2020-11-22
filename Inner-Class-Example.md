# Inner Class Example

```java
public class DataStructure {

  // 配列を作成する
  private final static int SIZE = 15;
  private int[] arrayOfInts = new int[SIZE];

  public DataStructure() {
    // 連続した整数値で配列を埋める
    for (int i = 0; i < SIZE; i++) {
      arrayOfInts[i] = i`;
    }
  }

  public void printEven() {

    // 配列の偶数インデックスの値を出力する
    DataStructureIterator iterator = this.new EvenIterator();
    while (iterator.hasNext()) {
      System.out.println(iterator.next());
    }
    System.out.println();
  }

  interface DataStructureIterator extends java.util.Iterator<Integer> {}

  // DataStructureIterator インターフェイスを実装したインナー クラス
  // DataStructureIteratorはIterator<Integer> インターフェイスを拡張している
  private class EvenIterator extends DataStructureIterator {

    // 配列要素のスキップを始めから開始する
    private int nextIndex = 0;

    public boolean hasNext() {

      // 現在の要素が配列の最後かチェックする
      return (nextIndex <= SIZE - 1);
    }

    public Integer next() {

      // 配列の偶数インデックスの値を記録する
      Integer retValue = Integer.valueOf(arrayOfInts[nextIndex]);

      // 次の偶数要素を取得する
      nextIndex += 2;
      return retValue;
    }
  }

  public static void main(String[] s) {

    // 整数値で配列を埋めて、偶数インデックスの値のみを出力する
    DataStructure ds = new DataStructure();
    ds.printEven();
  }
}
```

この例で示しているようなヘルパー クラスを実装するためにインナー クラスを使える。
ユーザー インターフェイスのイベントを処理するためには、インナー クラスの使い方を知らなければならない。
なぜなら、イベント処理の仕組みがインナー クラスを拡張して使っているから。
