# Chained Exceptions

アプリケーションが別の例外をスローすることによって、ある例外に対応することがよくある。最初の例外が2番目の例外を引き起こす。1つの例外が別の例外をいつ引き起こすかを知ることは、非常に有益。`連鎖例外（Chained Exception）`はプログラマーがそのことをするのを支援する。

Throwableクラスにおける次のメソッドは、連鎖例外を支援する。

```java
  Throwable getCause()
  Throwable initCause(Throwable)
  Throwable(String, Throwable)
  Throwable(Throwable)
```

## Accessing Stack Trace Information

より上位の例外ハンドラーが、スタック トレースを独自フォーマットで出力したいとする。

---

**定義**: `スタック トレース（stack trace）`は現在のスレッドに実行履歴を提供し、例外が発生した箇所で呼び出されたクラスやメソッドの名前をリスト化する。

---

次のコードは例外オブジェクトのgetStackTraceメソッドの呼び出し方を例示している。

```java
  catch (Exception cause) {
    StackTraceElement[] elements = cause.getStackTrace();
    for (int i = 0, n = elements.length; i < n; i++ ) {
      System.err.println(elements[i].getFileName()
        + ":" + elements[i].getLineNumber()
        + ">> "
        + elements[i].getMethodName() + "()");
    }
  }
```

## Logging API

次のコード スニペットは、例外の発生箇所をcatchブロック内でログ出力している。スタック トレースを手動で解析してSystem.err()へ出力内容を送っているのではなく、java.util.loggingパッケージのログ出力の仕組みを使ってファイルへ出力内容を送る。

```java
  try {
    Handler handler = new FileHandler("OutFile.log");
    Logger.getLogger("").addHandler(handler);

  } catch (IOException e) {
    Logger logger = Logger.getLogger("package.name");
    StackTraceElement[] elements = e.getStackTrace();
    for (int i = 0, n = elements.length; i < n; i++) {
      logger.log(Level.WARNING, elements[i].getMethodName());
    }
  }
```
