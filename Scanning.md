# Scanning

Scanner型のオブジェクトは、整形されたデータをトークンに分割し、データ型に従って個々のトークンを変換するのに役立つ。

## Breaking Input into Tokens

スキャナーは通常、トークンの分割に空白を使う。（空白にはスペース、タブ、行末文字を含む。すべてのリストは[Character.isWhitespace](https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html#isWhitespace-char-) を参照）

サンプル クラス（ScanXan）はスキャナーのcloseメソッドを呼び出している。スキャナーはストリームではないけれども、その背後にあるストリームが使い終わったことを示すためにクローズする必要がある。

空白以外のトークン セパレーターを使うためには、正規表現を引数として`useDelimiter()`メソッドを呼び出す。例えば、カンマとオプションで後続の空白によりトークンを分割したい時は次のように呼び出す。

```java
<Scannerクラスのオブジェクト>.useDelimiter(",\\s*");
```

## Translating Individual Tokens

サンプル クラス（ScanXan）はすべての入力トークンを単純にStringの値として処理している。スキャナーはcharを除くJavaのすべてのプリミティブ型とBigIntegerおよびBigDecimalとしてトークンを扱える。また、数値には千単位の区切り文字を使える。USロケールでは、スキャナーは"32,767"をintegerの値として読み込む。

千単位の区切り文字や小数点はロケールによって異なるので、ロケールを指定しない場合や指定したロケールと入力形式が一致しない場合はプログラムの結果が正しくない可能性がある。
