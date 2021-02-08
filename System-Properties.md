# System Properties

## Writing System Properties

システム プロパティーの既存セットを変更するためには、System.setPropertiesを使う。このメソッドはプロパティーを格納するために初期化されたPropertiesオブジェクトを引数として受け取る。このメソッドは、Propertiesオブジェクトによって提供される新しいセットでシステム プロパティー全体のセットを置き換える。

---

**警告**: システム プロパティーの変更は潜在的に危険であり慎重に行うべき。多くのシステム プロパティーは起動後に再読み込みされず、情報提供の目的のみに存在する。変更すると、予期しない副作用が発生するプロパティがある。

---

適切な例:

```java
  FileInputStream propFile = new FileInputStream("myProperties.txt");
  Properties p = new Properties(System.getProperties());
  p.load(propFile);
  System.setProperties(p);
```

不適切な例(部分的な記述):

```java
  Properties p = new Properties();  // 既存のシステム プロパティを読み込んでいない
```

setPropertiesメソッドは、現在実行中のアプリケーションのシステム プロパティのセットを変更する。つまり、あるアプリケーションでのシステム プロパティの変更は、Javaインタープリターや他のアプリケーションの呼び出しには影響しない。ランタイム システムは起動の度にシステム プロパティを再初期化する。システム プロパティへの変更を永続化させるのであれば、アプリケーションが終了する前にファイルへ値を書き出し、再起動の際に読み込まなければならない。
