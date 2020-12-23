# Formatting Numeric Print Output

## The printf and format Methods

`java.io.PrintStream`クラスには、`print`と`println`メソッドの代わりに使える、2つのフォーマット メソッド（`format`, `printf`）がある。この2つのメソッドは等価。
`System.out`は`PrintStream`オブジェクトなので、`System.out`で`PrintStream`クラスのメソッドを呼び出すことができる。
