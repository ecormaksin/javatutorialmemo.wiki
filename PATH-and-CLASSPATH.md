# PATH and CLASSPATH

## Checking the CLASSPATH variable (All platforms)

CLASSPATH変数は、JDKツールも含め、アプリケーションが検索するユーザー クラスの場所を指定する1つの方法。（JREやJDKプラットフォームや拡張機能の構成要素であるクラスについては、ブートストラップ クラス パスや拡張機能のディレクトリーのような、他の手段を通じて定義されるべき。）

クラスパスを指定する好ましい方法は、コマンドライン スイッチの-cpを使うこと。このことにより、それぞれのアプリケーションが他のアプリケーションに影響を与えることなく個別にCLASSPATHを指定できる。CLASSPATHの設定は扱いにくいので、注意が必要。

クラスパスのデフォルト値は"."。カレント ディレクトリーのみが検索される。CLASSPATH変数か、コマンドラインの-cpスイッチによって、この値を上書きできる。

クラスパスにはワイルドカードを使える。クラスパスのワイルドカードの説明も含め、CLASSPATH環境変数をクリーンアップする方法に関する詳細な説明は[Setting the Class Path](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/classpath.html) の技術メモを参照のこと。
