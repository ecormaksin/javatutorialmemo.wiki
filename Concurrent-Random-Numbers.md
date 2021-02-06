# Concurrent Random Numbers

JDK7で、java.util.concurrentパッケージに便利なThreadLocalRandomクラスが追加された。このクラスはマルチスレッドやForkJoinTasksから乱数を使うアプリケーションのためのもの。

並列アクセスではMath.random()よりThreadLocalRandomを使う方が、衝突が少なく、何よりパフォーマンスが良い。

例）

```java
  int r = ThreadLocalRandom.current().nextInt(4, 77);
```
