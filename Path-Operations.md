# Path Operations

Pathクラスのメソッドは、パスそのものを操作してもファイル システムにアクセスすることはないため、`シンタックスの操作（syntactic operations）`と呼ばれることがある。

## Creating a Path

Paths（複数形であることに注意）ヘルパー クラスのgetメソッドの1つを使うことにより、Pathオブジェクトを簡単に作成できる。

Paths.getメソッドは、次のコードの短縮形。

```java
  Path <変数名> = FileSystems.getDefault().getPath("<パス>");
```

次のコードは、ホーム ディレクトリーが`/u/joe`とした場合に`/u/joe/logs/foo.log`、あるいはWindowsだと`C:\joe\logs\foo.log`を作成する。

```java
  Path <変数名> = Paths.get(System.getProperty("user.home"), "logs", "foo.log");
```

## Retrieving Information about a Path

Pathは、名前の要素を列として保持していると考えることができる。ディレクトリー構造におけるもっとも上位の要素はインデックス0に位置づけられる。もっとも下位の要素は名前の要素がn個だとするとインデックス[n-1]に位置づけられる。Pathの個々の要素や一部を取得するメソッドはこれらのインデックスを使える。

PathオブジェクトがFileSystems.getDefault().getPath(String)かPath.getで作成された場合、toStringメソッドは軽微な修正を行う。例えば、UNIX OSだと"//home/joe/foo"は"/home/joe/foo"へ修正される。

Path#subpathメソッドが返すパスの一部にはルート要素を含まない。

## Removing Redundancies From a Path

Path#normalizeメソッドはパス中の"."や"<ディレクトリー>/.."のような不要なものを除去してくれる。ただしnormalizeメソッドはファイル システムでのチェックを行うわけではなく、純粋にシンタックスの操作をしているだけ。

正しいファイルを指し示すように結果を保証しながらパスをきれいにするためにはtoRealPathメソッドを使う。

## Converting a Path

ブラウザから開けるようにパスを文字列へ変換する必要がある場合はtoUriメソッドを使える。

絶対パスへ変換するためにはtoAbsolutePathメソッドを使える。Pathオブジェクト生成時に絶対パスが指定されていなかった場合、現在のワーク ディレクトリーが先頭に付加される。このメソッドを使う場合に、ファイルが実際に存在している必要はない。

toRealPathメソッドは存在しているファイルの実際のパスを返す。

- trueが指定されており、ファイル システムがシンボリック リンクをサポートしている場合、このメソッドはパスにおけるあらゆるシンボリック リンクを解決する。
- Pathが相対的な場合、絶対パスを返す。
- Pathに余分な要素（"."や"<ディレクトリー>/.."）が含まれている場合、それらの要素が除去されたパスを返す。

ファイルが存在しない、またはアクセスできない場合、このメソッドは例外をスローする。

## Joining Two Paths

resolveメソッドを使ってパスを結合できる。ルート要素を含まない部分的なパスを渡すと、元のパスに付加される。

```java
  // Solaris
  Path p1 = Paths.get("/home/joe/foo");
  // 結果は /home/joe/foo/bar になる。
  System.out.format("%s%n", p1.resolve("bar"));

  // Microsoft Windows
  Path p1 = Paths.get("C:\\home\\joe\\foo");
  // 結果は C:\home\joe\foo\bar になる。
  System.out.format("%s%n", p1.resolve("bar"));
```

絶対パスをresolveメソッドへ渡すと、渡したパスが返される。

```java
  // 結果は /home/joe になる
  Paths.get("foo").resolve("/home/joe");
```

## Creating a Path Between Two Paths

1つの場所から別の場所へパスを構築するにはrelativizeメソッドが使える。このメソッドは、元のパスから始まり、受け渡された場所で終わるパスを構築する。新しいパスは元のパスに対して相対的。

例）

```java
  Path p1 = Paths.get("joe");
  Path p2 = Paths.get("sally");
```

他の情報がない状態だと、joeとsallyはツリー構造の同じ階層にあると仮定される。joeからsallyへ移動しようと思ったら、まず上の階層へ移動してからsallyへ移動すると考えるだろう。

```java
  // 結果は ../sally になる
  Paht p1_to_p2 =  p1.relativize(p2);
  // 結果は ../joe になる
  Path p2_to_p1 = p2.relativize(p1);
```

より難しい例）

```java
  Path p1 = Paths.get("home");
  Path p3 = Paths.get("home/sally/bar");
  // 結果は sally/bar になる
  Path p1_to_p3 = p1.relativize(p3);
  // 結果は ../.. になる
  Path p3_to_p1 = p3.relativize(p1);
```

パスの1つのみがルート要素を含んでいる場合、相対パスを構築できない。2つのパスが両方ともルート要素を含んでいる場合、相対パスを構築できるかどうかはシステムに依存する。

## Comparing Two Paths

Pathクラスはequalsメソッドをサポートしている。startsWithとendWithメソッドは、パスが特定のパスで始まるか／終わるかを判定できる。

PathクラスはIterableインターフェイスを実装している。iteratorメソッドはパスの中の名前の要素を繰り返すことのできるオブジェクトを返す。返される最初の要素はディレクトリー ツリーのルートにもっとも近い。次のコード スニペットはあるパスを繰り返してそれぞれの名前の要素を出力する。

```java
  Path path = ...;
  for (Path name: path) {
    System.out.println(name);
  }
```

Pathクラスはまた、Comparableインターフェイスを実装している。並べ替えに便利なcompareToメソッドを使ってPathオブジェクトを比較できる。

PathオブジェクトをCollectionへ格納できる。

2つのPathオブジェクトが同じファイルの位置を示しているかを検証したい時は、isSameFileメソッドを使える。
