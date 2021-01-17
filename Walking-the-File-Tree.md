# Walking the File Tree

ファイル ツリーを再帰的にアクセスする必要がある場合は、FileVisitorインターフェイスを使う。

## The FileVisitor Interface

FileVisitorインターフェイスの4つのメソッド

- preVisitDirectory ディレクトリー内の要素へアクセスされる前に呼び出される。
- postVisitDirectory ディレクトリー内のすべての要素へアクセスされた後で呼び出される。エラーが発生した場合は、特定の例外がメソッドへ受け渡される。
- visitFile ファイルがアクセスされた時に呼び出される。ファイルのBasicFileAttributesをメソッドへ渡すか、特定の属性を取得するためにfile attributesパッケージを使う。例えば、隠しファイルかどうかを調べるために、DosFileAttributeViewが使える。
- visitFileFailed ファイルへアクセスできない場合に呼び出される。特定の例外がメソッドへ受け渡される。例外をスローするか、コンソールやログ ファイルへ出力するかどうかはプログラマーが選択できる。

FileVisitorインターフェイスの4つのメソッドをすべて実装する必要がない場合は、SimpleFileVisitorクラスを拡張して、必要なメソッドのみをオーバーライドすればよい。

## Considerations When Creating a FileVisitor

デフォルトでは、walkFileTreeメソッドはシンボリック リンクを除外する。
