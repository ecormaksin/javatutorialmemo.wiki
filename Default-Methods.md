# Default Methods

新しい機能を追加したい時（自動車の自動運転技術の仕様に「飛ぶ」という機能を追加する、など）、既存のインターフェイスを変更すると、そのインターフェイスを実装しているクラスをすべて変更しなければならない。もし、新しい機能を静的メソッドとして追加すると、重要なメソッドではないユーティリティ メソッドと解釈される可能性がある。

デフォルト メソッドによって、既存のインターフェイスの互換性を保持したまま、新しい機能を追加できる。

## Extending Interfaces That Contain Default Methods

デフォルト メソッドを持つインターフェイスを拡張した時、次のことができる。

- デフォルト メソッドのことを知らせる必要がない。拡張したインターフェイスはデフォルト メソッドを継承している。
- デフォルト メソッドを再宣言する。それは抽象メソッドになる。
- デフォルト メソッドを再定義する。それは元のメソッドをオーバーライドする。

## Integrating Default Methods into Existing Libraries

デフォルト メソッドによって、既存のインターフェイスにラムダ式をパラメーターとして受け取るメソッドを追加できる。

例）

```java
package defaultmethods;

public interface Card extends Comparable<Card> {

  public enum Suit {
    DIAMONS (1, "Diamonds"),
    CLUBS (2, "Clubs"),
    HEARTS (3, "Hearts"),
    SPADES (4, "Spades");

    private final int value;
    private final String text;
    Suit(int value, String text) {
      this.value = value;
      this.text = text;
    }
    public int value() {return value;}
    public String text() {return text;}
  }

  public enum Rank {
    DEUCE (2, "Two"),
    THREE (3, "Three"),
    FOUR (4, "Four"),
    FIVE (5, "Five"),
    SIX (6, "Six"),
    SEVEN (7, "Seven"),
    EIGHT (8, "Eight"),
    NONE (9, "Nine"),
    TEN (10, "Ten"),
    JACK (11, "Jack"),
    QUEEN (12, "Queen"),
    KING (13, "King"),
    ACE (14, "Ace");

    private final int value;
    private final String text;
    Suit(int value, String text) {
      this.value = value;
      this.text = text;
    }
    public int value() {return value;}
    public String text() {return text;}
  }
}
```

```java
package defaultmethods;

import java.util.*;
import java.util.stream.*;
import java.lang.*;

public interface Deck {

  List<Card> getCards();
  Deck deckFactory();
  int size();
  void addCard(Card card);
  void addCards(List<Card> cards);
  void addDeck(Deck deck);
  void shuffle();
  void sort();
  void sort(Comparator<Card> c);
  String deckToString();

  Map<Integer, Deck> deal(int players, int numberOfCards) throws IllegalArgumentExeption;
}
```

```java
public class PlayingCard implements Card {

  // ...

  public int hashCode() {
    return ((suit.value() - 1) * 13) + rank.value();
  }

  public int compareTo(Card o) {
    return this.hashCode() - o.hashCode();
  }

  // ...
}
```

```java
public class StandardDeck implements Deck {

  private List<Card> entireDeck;

  // ...

  public void sort() {
    Collections.sort(entireDeck);
  }

  // ...
}
```

`PlayingCard.compareTo`により、`StandardDeck.sort()`が実行される。

`rank`→`suit`の順にソートしたい場合、新しい並べ替え基準を指定するための`Comparator`インターフェイスを実装する。そして、`sort(List<T) list, Comparator<? super T> c)`を使う。

```java
  public void sort(Comparator<Card> c) {
    Collections.sort(entireDeck, c);
  }
```

このメソッドを使って、`Collections.sort`メソッドで`Card`クラスのインスタンスをどのように並び替えるかを指定する。

### 方法1: Comparatorインターフェイスを実装したクラスを作成する

```java
package defaultmethods;

import java.util.*;
import java.util.stream.*;
import java.lang.*;

public class SortByRankThenSuit implements Comparator<Card> {
  public int compare(Card firstCard, Card secondCard) {
    int compVal = firstCard.getRank().value() - secondCard.getRank().value();
    if (compVal != 0)
      return compVal;
    else
      return firstCard.getSuit().value() - secondCard.getSuit().value();
  }C
}
```

上記のクラスを使って、次のように実行する。

```java
  StandardDeck myDeck = new StandardDeck();
  myDeck.shuffle();
  myDeck.sort(new SortByRankThenSuit());
```

ただし、このアプローチは冗長。
`どのように`並べ替えたいのかではなく、`何を`並べ替えたいのかを指定する方がよい。

自分が`Comparator`インターフェイスを書いている開発者だと考えてみる。他の開発者が並べ替えの基準をより簡単に指定できるように`Comparator`インターフェイスへ、どのようなデフォルト メソッドや静的メソッドを追加すればよいか。

### 方法2: ラムダ式を指定する

`Comparator`インターフェイスは関数型インターフェイスなので、ラムダ式を引数として使える。

```java
  StandardDeck myDeck = new StandardDeck();
  myDeck.shuffle();
  myDeck.sort(
    (firstCard, secondCard) ->
      firstCard.getRank().value() - second.getRank().value()
  );
```

### 方法3: インターフェイスを拡張する

他の開発者にとっては、`Card.getRank`メソッドだけで`Comparator`のインスタンスを作成できれば、より簡単になる。さらに、`getValue`や`hashCode`のように数値を返すオブジェクトであれば何でも比較する`Comparator`インスタンスを作成できるとなおよい。
`Comparator`インターフェイスは、`comparing`という静的メソッドによって、比較機能が拡張されている。

```java
  myDeck.sort(Comparator.comparing((card) -> card.getRank()));
```

メソッド参照を使えば次のようになる。

```java
  myDeck.sort(Comparator.comparing(Card::getRank));
```

このような呼び出し方は、`どのように`するかではなく`何を`するかをよりよく示している。

`comparing`の他のバージョンとして、特定のデータ型に特化した`comparingDouble`や`comparingLong`がある。

#### 複数の項目で並び替える場合

##### ラムダ式を使ったやり方

```java
  StandardDeck myDeck = new StandardDeck();
  myDeck.shuffle();
  myDeck.sort(
    (firstCard, secondCard) -> {
      int compare = firstCard.getRank().value() - secondCard.getRank().value();
      if (compare != 0)
        return compare;
      else
        return firstCard.getSuit().value() - secondCard.getSuit().value();
    }
  );
```

##### Comparatorの機能を使うやり方

```java
  myDeck.sort(
    Comparator
      .comparing(Card::getRank)
      .thenComparing(Comparator.comparing(Card::getSuit))
  );
```

#### 並び替えの順序を逆にする場合

```java
  myDeck.sort(
    Comparator.comparing(Card::getRank)
      .reversed()
      .thenComparing(Comparator.comparing(Card::getSuit))
  );
```

自分でライブラリを作る際は、デフォルト メソッド・静的メソッド・ラムダ式・メソッド参照でインターフェイスを拡張して、より表現力の高いメソッドにする。そうすれば、そのインターフェイスを使うプログラマーが「そのメソッドがどのように呼び出されているか」を見ることで機能をすぐ推測できる。
