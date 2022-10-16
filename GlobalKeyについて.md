GlobalKeyとは：
任意の画面 (ページ) や Widget ツリーの全く別の階層から特定の Widget にアクセスするために利用します。
基本的に親 Widget クラス内のメンバ変数などに定義し、StatefulWidgetの Widget に対して利用します。

GlobalKeyの利用シーンとしては、下記のとおり。
- 2つの異なる画面で同じ状態のWidgetを表示したい場合
- 他のWidgetから特定のWidgetを参照したい場合

参考：
[Keyについて](https://qiita.com/kurun_pan/items/f91228cf5c793ec3f3cc)
