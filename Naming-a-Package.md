# Naming a Package

## Naming Conventions

クラスやインターフェイスの名前との衝突を防ぐため、パッケージ名はすべて小文字。

会社はインターネット ドメイン名を逆転させたものをパッケージ名の始めにつける。
例）com.example.mypackage

1つの会社内でパッケージ名が衝突する場合は、その会社内の慣習によって衝突を解決する必要がある。おそらく、会社名の後に部門名やプロジェクト名をつける。
例）com.example.region.mypackage

インターネット ドメイン名がパッケージ名としては妥当ではない場合がある。

- ドメイン名にハイフンや特殊文字を含む
- ドメイン名が数字やJavaの名前としては先頭に指定できない文字で始まっている
- "int"のようなJavaの予約語を含んでいる

上記のような場合には、アンダースコアを付加することが提唱されている。

| ドメイン名 | パッケージ名の先頭 |
| --- | --- |
| hyphenated-name.example.org | org.example.hyphenated_name |
| example.int | int_.example |
| 123name.example.com | com.example._123name |
