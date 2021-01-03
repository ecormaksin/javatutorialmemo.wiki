# The try-with-resources Statement

`リソース（resource）`とは、プログラムが終了した時にクローズされなければならないオブジェクト。`java.io.Closeable`インターフェイスを実装したすべてのオブジェクトを含む、`java.lang.AutoCloseable`インターフェイスを実装したオブジェクトであれば、リソースとして使える。

## Suppressed Exceptions

tryブロックとtry-with-resourcesステートメント内で複数の例外がスローされる可能性がある場合、ある例外が発生した時点で他の例外が抑制されている場合がある。`Throwable.getSuppressed`メソッドを呼び出すことによって、抑制された例外を取得できる。
