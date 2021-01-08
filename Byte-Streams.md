# Byte Streams

すべてのバイト ストリーム関連のクラスは`InputStream`と`OutputStream`から派生している。

ファイルのI/Oで使われるのは、`FileInputStream`と`FileOutputStream`。

## Always Close Streams

不要になったストリームをクローズするのはとても大切。そのため、エラーが起こってもストリームがクローズされるようにfinallyブロックにクローズ処理を記載することにより、重大なリソースの漏洩を回避できる。

## When Not to Use Byte Streams

サンプルではテキストファイルをバイト ストリームﾆより処理しているが、現実的に最も良いアプローチはキャラクター ストリームを使うこと。サンプルでバイト ストリームを使ったのは、他のストリームの基礎にあるため。
