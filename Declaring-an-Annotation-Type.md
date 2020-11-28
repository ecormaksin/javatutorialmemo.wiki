# Declaring an Annotation Type

多くのアノテーションがコード中のコメントを置き換える。

ソフトウェア グループが伝統的に、すべてのクラスの本体を重要情報のコメントから始めているとする。

```java
public class Generation3List extends Generation2List {

  // Author: John Doe
  // Date: 3/17/2002
  // Current revision: 6
  // Last modified: 4/12/2004
  // By: Jane Doe
  // Reviewers: Allice, Bill, Cindy

  // クラスのコードはここから
}
```

同じメタデータをアノテーションで追加するためには、まず`アノテーション型（annotation type）`を定義しなければならない。文法は次の通り。

```java
@interface ClassPreamble {
  String author();
  String date();
  int currentRevision() default 1;
  String lastModified() default "N/A";
  String lastModifiedBy() default "N/A";
  // 配列を使っていることに注意
  String[] reviewers();
}
```