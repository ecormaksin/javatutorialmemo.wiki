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
