# Bounded Type Parameters

パラメーター化された型において、型引数として使われる型を制限したい場合に`境界づけられた型パラメーター（bounded type parameter）`を使える。


```java
  <[型パラメーター] extends [スーパークラスやインターフェイス]>
```

## Multiple Bounds

型パラメーターには、複数の境界を持たせられる。

```java
  <T extends B1 & B2 & B3>
```

複数の境界を持った型変数は、境界として列挙されたすべての型のサブタイプ。その境界の中にクラスがある場合、最初に規定されなければならない。

```java
Class A { /* ... */ }
interface B { /* ... */ }
interface C { /* ... */ }

class D <T extends A & B & C> { /* ... */ }
```

境界となるクラスAが最初に規定されていない場合、コンパイルエラーになる。

```java
class D <T extends B & A & C> { /* ... */ } // コンパイル エラー
```
