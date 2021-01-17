# Reading, Writing, and Creating Files

ファイルI/Oの複雑度による並び

||||
|---|---|---|
|複雑度: 低|readAllBytes<br>readAllLines<br>write|Commonly used, small files|
||newBufferedReader,<br>newBufferedWriter|Text files|
||newInputStream,<br>newOutputStream|streams, unbuffered, use with existing APIs|
||newByteChannel|channels and ByteBuffers|
|複雑度: 高|FileChannel|advanced features,<br> file-locking,<br>memory-mapped I/O|

## Methods for Channels and ByteBuffers

### Reading and Writing Files by Using Channel I/O

ストリームI/Oが1度に1文字を読み込むのに対して、チャンネルI/Oは1度に1バッファーを読み込む。

ByteChannelインターフェイスが基本的なreadとwriteの機能を提供する。

ByteChannel
└SeekableByteChannel

- チャンネルにおける位置の保持とその位置の変更
- チャンネルに紐付けられたファイルの削除
- ファイル サイズの問い合わせ

チャンネルI/Oの読み込み／書き込みのためのメソッド

- newByteChannel(Path, OpenOption...)
- newByteChannel(Path, Set<? extends OpenOption>, FileAttribute<?>...)

---

**注釈**: newByteChannelメソッドはSeekableByteChannelのインスタンスを返す。デフォルトのファイル システムでは、このシーク可能なバイト チャンネルをFileChannelにキャストできる。FileChannelは以下のような、より高度な機能を提供する。

- より高速なアクセスのために、ファイルのリージョンを直接メモリーへマッピングする
- 他のプロセスがアクセスできないようにファイルのリージョンをロックする
- チャンネルの現在位置に影響を与えることなく、絶対位置からバイトを読み書きする

---

newByteChannelメソッドはどちらもOpenOptionsオプションのリストを指定できる。newOutputStreamメソッドでサポートされているOpenOptionsと同じものがサポートされている。加えて、SeekableByteChannelは読み書きの両方をサポートしているので、READが必要。

READを指定するとチャンネルは読み込み用として開かれる。WRITEまたはAPPENDを指定するとチャンネルは書き込み用として開かれる。オプションが指定されなかった場合は読み込み用として開かれる。

バイトを対象プラットフォームに適したエンコーディングで読み込むためには、`System.getProperty("file.encoding")`で取得したファイル エンコーディングの指定が必要。指定しないと文字化けする。
