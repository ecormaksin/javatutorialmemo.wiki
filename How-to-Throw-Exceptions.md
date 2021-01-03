# How to Throw Exceptions

## Throwable Class and Its Subclasses

```text
Object
└Throwable
 ├Error
 │└...
 └Exception
  ├...
  └RuntimeException
   └...
```

## Error Class

動的リンクやJVMにおける他のハードウェア的な故障が発生した時、JVMはErrorをスローする。シンプルなプログラムは典型的にErrorをキャッチしたりスローすることはない。

## Exception Class

ほとんどのプログラムはExceptionクラスから派生したオブジェクトをスローしたりキャッチしたりする。Exceptionは問題が発生したけれども、重大なシステムの問題ではないことを表す。
