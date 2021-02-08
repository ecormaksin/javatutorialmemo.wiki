# Properties

`プロパティ（Properties）`は「キー/値」のペア。それぞれのペアで、キーと値はどちらもString型の値。

Propertiesクラスはjava.util.Hashtableを拡張している。

## Getting Property Information

Propertiesクラスはプロパティーの情報を取得するためにいくつかのメソッドを持っている。

- contains(Object value)とcontainsKey(Object key) <br/>Objectクラスを引数に受け取るが、Stringのみを使うべき。
- list(PrintStream s)とlist(PrintWriter w) <br/>すべてのプロパティーを指定したstreamまたはwriterに書き込む。デバッグに有効。
- stringPropertyNames() <br/>キーと値がどちらも文字列であるプロパティーの名前だけを Set<String> で返す。SetオブジェクトはPropertiesオブジェクトから返却されないので、一方の変更は他方へ反映されない。

---

**注釈**: PropertiesクラスはHashtableクラスを拡張しているので、キーや値の引数としてString型以外も受け入れ可能なものがあるが、常にキーと値はStringを使う。また、値を設定する時は、PropertiesクラスでHashtable.setやHashtable.setAllを使うのではなく、常にProperties.setPropertyを使う。

---
