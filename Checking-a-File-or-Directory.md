# Checking a File or Directory

## Verifying the Existence of a File or Directory

Pathの存在チェック: exists(Path, LinkOption...)
Pathの【非】存在チェック: notExists(Path, LinkOption...)

※!Files.exists(path)はFiles.notExists(path)と等価ではない。

ファイルの存在をチェックした時の結果:

- ファイルは存在すると検証される。
- ファイルは存在しないと検証される。
- ファイルのステータスが不明。プログラムにアクセス権がない時に発生する。

existsとnotExistsが両方ともfalseを返す場合、ファイルの存在は検証されない。

## Checking File Accessibility

isReadable(Path)
isWritable(Path)
isExecutable(Path)

TOCTTOUの問題により、チェック メソッドがOKでも実際にファイルへアクセスする時にはファイルの状態が変わっているかもしれない。

## Checking Whether Two Paths Locate the Same File

シンボリック リンクを使うファイル システムの場合、同じファイルに違うパスを持たせられる。isSameFile(Path, Path)は2つのパスが同じファイルを指し示しているかを比較する。
