# Copying a File or Directory

ファイルやディレクトリーをコピーするにはcopy(Path, Path, CopyOption...)メソッドを使う。REPLACE_EXISTINGオプションを指定していない場合、コピー先ファイルが存在する場合は失敗する。

ディレクトリーもコピーできるが、中のファイルはコピーされない。

シンボリック リンクをコピーする時は、リンク対象がコピーされる。リンクそのものをコピーしたい時は、NOFOLLOW_LINKSかREPLACE_EXISTINGオプションを指定する。

copyメソッドは可変引数を受け取る。以下のStandardCopyOptionとLinkOptionの列挙型がサポートされている。

- REPLACE_EXISTING コピー先ファイルが存在する場合でもコピーを実行する。コピー対象がシンボリック リンクの場合、リンクそのものがコピーされる。コピー先が空ではないディレクトリーの場合、FileAlreadyExistsExceptionがスローされて失敗する。
- COPY_ATTRIBUTES ファイル属性をコピー先へコピーする。厳密なファイル属性がサポートされているかどうかは、ファイル システムとプラットフォームに依存する。しかし、最終更新日時はすべてのプラットフォームでサポートされている。
- NOFOLLOW_LINKS コピー対象がシンボリック リンクの場合、リンクそのものがコピーされる。

ファイルとストリーム間のコピー メソッド

Files.copy(InputStream, Path, CopyOptions...) 入力ストリームからすべてのバイトをファイルへコピーする。
Files.copy(Path, OutputStream) ファイルからすべてのバイトを出力ストリームへコピーする。
