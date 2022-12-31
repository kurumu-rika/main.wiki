# GlobalKeyについて
**GlobalKeyとは**  
任意の画面 (ページ) や Widget ツリーの全く別の階層から特定の Widget にアクセスするために利用します。  
基本的に親 Widget クラス内のメンバ変数などに定義し、StatefulWidgetの Widget に対して利用します。

GlobalKeyの利用シーンとしては、下記のとおり。
- 2つの異なる画面で同じ状態のWidgetを表示したい場合
- 他のWidgetから特定のWidgetを参照したい場合

参考：
[Keyについて](https://qiita.com/kurun_pan/items/f91228cf5c793ec3f3cc)

# コンストラクタの記述まとめ
flutterでプログラム書いているときに、コンストラクタでつまずくことが多いのでまとめていきたい。  
※打合せで決めたようにnullは許容しない方針とする
```
class クラス名 {
  String A;
  Timestamp B;
  double C;
  List<String> D;

  // コンストラクタ
  クラス名({
    required this.A, //必須パラメータ利用
    required this.B,
    required this.C,
    required this.D,
  });
}
```
```
// クラスを利用するとき
final _変数 = クラス名(
  A: '',
  B: Timestamp.now(),
  C: 0.0,
  D: const [],
);
```

# 位置情報の許可
## iOS
geolocatorを利用することで位置情報を取得できる。ユーザに位置情報取得の許可を表示する設定は下記の通り。  
[スマホの位置情報を取得するやり方](https://zenn.dev/namioto/articles/3abb0ccf8d8fb6)

# Iconについて
Flutterで使いたいアイコンを検索するときは↓から検索することができます。

[Material Icons](https://fonts.google.com/icons?selected=Material+Icons)

例えばダイアログにErrorアイコンを使いたいときはこんな感じで検索

<img src="https://user-images.githubusercontent.com/97825480/210129380-1b1d47b0-8b13-4505-8e35-6abb98087e7a.png" width="320px">

実装例をそのまま使って実装できます↓
```
icon: const Icon(Icons.error),
```

<img src="https://user-images.githubusercontent.com/97825480/210129471-81bf910b-32d8-4115-9e7b-7999be7e9e11.png" width="320px">

元ネタ：
[【Flutter】Flutterで使いたいアイコンを探す方法](https://zenn.dev/tama8021/articles/dbc931e23120bb)
