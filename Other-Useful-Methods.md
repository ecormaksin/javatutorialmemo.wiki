# Other Useful Methods

## Determining MIME Type

ファイルのMIMEタイプを確認するには、`Files#probeContentType(Path)`を使う。MIMEタイプを特定できない場合、このメソッドはnullを返す。

このメソッドの実装は極めてプラットフォーム依存であり、絶対確実なものではない。ファイルの種類はプラットフォームのデフォルトのファイル種類を検出する仕組みによって判定される。例えば、.classという拡張子に基づいてMIMEタイプがapplication/x-javaと判定する仕様だと、偽装ファイルを検出できない。

デフォルトの振る舞いが要件に合致しない場合、FileTypeDetectorを独自実装する。

## Default File System

デフォルトのファイル システムを取得するには、`FileSystems#getDefault()`を使う。一般的に、このFileSystems(複数形であることに注意)メソッドは、FileSystem(単数形であることに注意)のメソッドに次のようにつなげられる。

```java
  PathMatcher matcher = FileSystems.getDefault().getPathMatcher("glob:*.*");
```

## Path String Separator

デフォルトのファイル システムのパス区切り文字を取得するには、次のいずれかを使える。

```java
  String separator = File.separator;
  String separator = FileSystems.getDefault().getSeparator();
```

## File System's File Stores

ファイル システムは、ファイルとディレクトリーを保持するために、1つ以上のファイル ストアーを持っている。ファイル ストアーはストレージ デバイスを表す。UNIXオペレーティング システムでは、マウントされたそれぞれのファイル システムがファイル ストアーによって表される。Microsoft Windowsでは、それぞれのボリュームがC:やD:などのファイル ストアーによって表される。

ファイル システムのすべてのファイル ストアーを取得するために、`FileSystem#getFileStores()`を使える。このメソッドはIterableを返すので、すべてのルート ディレクトリーを繰り返し処理するために拡張for文を使える。

```java
  for (FileStore store: FileSystems.getDefault().getFileStores()) {
    // ...
  }
```

特定のファイルがあるファイル ストアーを取得するには、`Files#getFileStore(Path)`を使う。
