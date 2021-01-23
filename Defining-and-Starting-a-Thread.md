# Defining and Starting a Thread

Threadクラスのインスタンスを作成するアプリケーションは、そのスレッド上で動作するコードを提供しなければならない。そのために2つの方法がある。

- `Runnable`オブジェクトを提供する。Runnableインターフェイスは単一のメソッドrunを定義する。これはスレッド上で実行されるコードを含むことを意味する。RunnableオブジェクトはThreadコンストラクターに受け渡される。

```java
public class HelloRunnable implements Runnable {

  public void run() {
    System.out.println("Hello from a thread!");
  }

  public static void main(String args[]) {
    (new Thread(new HelloRunnable())).start();
  }
}
```

- `Thread`クラスを継承する。Threadクラス自身がRunnableインターフェイスを実装しているが、そのrunメソッドは何もしない。アプリケーションはThreadクラスを継承してrunメソッドの独自実装を提供できる。

```java
public class HelloThread extends Thread {

  public void run() {
    System.out.println("Hello from a thread!");
  }

  public static void main(String args[]) {
    (new HelloThread()).start();
  }
}
```

2つのアプローチのうち、最初の方がより一般的。Runnableインターフェイスを実装したクラスはThreadクラス以外も継承できる。2つ目のアプローチは、シンプルなアプリケーションでは使うのは簡単だが、Threadクラスを継承しなければならないという制約がある。このレッスンでは最初のアプローチに焦点を当てる。このアプローチの方がより柔軟であるだけでなく、より高レベルのスレッド管理APIに適用可能であるため。

Threadクラスは、スレッド管理に役立つ多くのメソッドを定義している。この中には、メソッドを呼び出しているスレッドに関する情報を提供したり、そのスレッドの状態に影響を与えるstticメソッドが含まれている。
