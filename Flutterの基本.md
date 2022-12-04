# 概要
クロスプラットフォーム開発の1つである．  

## ネイティブ開発とクロスプラットフォーム
ネイティブ開発とクロスプラットフォーム開発の違いは以下の通りである．
|  |  | ネイティブ開発 |  | クロスプラットフォーム開発 |
| --- | --- | --- | --- | --- |
| 言語 |  | Swift, Kotlin |  | ReactNative, Flutter, Xamarin |
| 開発効率 | △ | 各OSごとに異なるエンジニアが必要 | ◎ | 一つの言語で両OSの開発が可能 |
| 保守・運用 | △ | 各OSごとに異なるエンジニアが必要 | ◎ | 一つの言語で両OSの開発が可能 |
| パフォーマンス | ◎ | 非常に高い | ○ | プラットフォームにより異なるがネイティブに比較すると遅い |
| 端末固有機能 | ◎ | ネイティブのAPIを直接呼び出すので開発が容易 | ○ | 一般的な端末固有機能（カメラ/GPS/プッシュ通知等）に関しては基本的に対応されている |
| 最新機能 | ◎ | リリース前よりbeta版がリリースされたり開発がしやすい | △ | 最新機能への対応はリリース後にOSSが開発されるのを待つか自作する必要がある |
| 最新OS | ◎ | 最新OSのリリース前にbeta版の開発IDE等も随時リリースされるため早急に対応可能 | △ | 最新OSへの対応はリリース後に各プラットフォームでの対応を待つ必要がある |

## クロスプラットフォームの種類
各クロスプラットフォームの違いは以下の表の通りである．
|  | React   Native | Flutter | Xamarin |
| --- | --- | --- | --- |
| 開発元 | Facebook | Google | Microsoft |
| オープンソース | ○ | ○ | ○ |
| 言語 | JavaScript, TypeScript | Dart | C#, F# |
| 主な開発環境 | VS Code, Nuclide | Android Studio, VS Code, IntelliJ IDEA | Visual Studio |
| プラットフォーム | iOS, Android, Web | iOS, Android, Web | iOS, Android, (Web) |
| UI | ネイティブUI | 独自UI | ネイティブUI/独自UI |
| ホットリロード | ○ | ○ | ○ |

# Dart
Flutterを用いて開発する場合，開発言語はDartとなる．
Dartの特徴は以下の通りである．
- オブジェクト指向型言語
- 静的型付け・動的型付け両方に対応
- 学習コストが低い代替JavaScript言語を目指して開発されたため，JavaScript経験者にとって扱いやすい言語になっている．
- 優れたパフォーマンス大規模サービスの開発などの用途にも使用することができる
- Null-safever. 2.12～ (2021/3/3～)
- 日本語の情報が少ない
- 発展途上の段階

# 環境構築
## Android
[やるぜ！Flutter！　VSCodeで環境構築編](https://qiita.com/apricotcomic/items/7ff53950e10fcff212d2)を参考にして環境構築をする．
躓いた点は以下のとおりである．
- 手順通りにやると，`Android toolchain`が`[!]`になる．（記事にも書いてある）
  - `flutter --andloid-licenses`コマンドを入力して解決みたいなことを書いているが，そのコマンドを入力するとエラーが出る．
  - コマンド入力後のエラーをGoogle検索すると，対処法が出てきた．[cmdline-tools component is missing](https://qiita.com/kenbu/items/f27663234717952ca9a4)
- パスを指定するところがあるが，一度再起動しないと反映されない．（パスがないみたいなエラーが出た）
- VScodeから`Create Android Emurator`をすることができなかった．
  - Android Studioから新規作成したらうまくできた．

## iOS
下記サイトの通りiOS環境構築を進めていく。  
[VS CodeとXcodeでFlutterの開発環境を構築してみた](https://dev.classmethod.jp/articles/vscode-xcode-flutter/)  
VS code：開発環境、windows同様flutter runなど利用可能  
Xcode：Android Studioのイメージ、導入するとiOSのsimulatorが利用可能となる  

1. パスを通す
macOS Catalina(2019年)以降のmacOSではデフォルトのターミナルがbashからzshとなっている。(echo $SHELLで確認可能)  
zshのターミナルではflutterのパスを下記のように通す。※各自、flutterを配置した場所にパスを通す。  
echo 'export PATH="/XXXX/flutter/bin:$PATH"' >> ~/.zprofile  
which flutterで上記のパスが出てくることを確認。  

1. CocoaPodsをインストール
xcodeインストール時点ではCocoaPodsがインストールされていない  
$ sudo gem install cocoapods  
$ pod setup  

# エミュレータ操作方法
## 現在地の変更方法
### Android
1. エミュレータのスマホ画面の隣にあるメニューの「・・・」をクリックする．  
![image](https://user-images.githubusercontent.com/58753948/173221673-8c0c7634-3d1d-41a9-a106-3597f48b7745.png)
1. 「Enable GPS signal」をONにする．（ONになっているならそのまま）  
![image](https://user-images.githubusercontent.com/58753948/174339394-f5e00f4b-f874-41bb-81ca-6739fcb0c258.png)
1. 現在地として指定したい場所にピンを刺す．  
![image](https://user-images.githubusercontent.com/58753948/173221756-be3b0b99-91a4-47a3-8dd1-a24c53888b57.png)
1. 「SAVE POINT」をクリックする．  
![image](https://user-images.githubusercontent.com/58753948/173221820-81360acb-043b-4948-a18f-8203e92eb731.png)
1. 場所名に適切な名前を入力して，「OK」をクリックする．  
![image](https://user-images.githubusercontent.com/58753948/173221885-ac4fa85d-d3f7-49be-8667-4d1050562420.png)
1. 変更したい場所を選択した状態で，「SET LOCATION」をクリックする．  
![image](https://user-images.githubusercontent.com/58753948/173221927-13919851-f48c-4ef7-952a-43a1a507c02a.png)
1. ピンのマークが現在地を示すマークに変わったら，現在地の変更が完了．  
![image](https://user-images.githubusercontent.com/58753948/173221958-4bfc7c07-dfb1-4726-b884-ca85062cdc66.png)
### iOS
[iOS Simulator での現在位置の設定をすると捗る](https://qiita.com/mattak/items/420039c674fe4392a647)  

# Android実機でのデバッグ/インストール方法
## デバッグ方法
### Android端末の設定
1. PCとAndroidをUSB接続する．
1. 設定 > デバイス情報 をタップする．  
![image](https://user-images.githubusercontent.com/58753948/176999290-f14db391-9c93-4706-a313-0fa94606a8db.png)
1. ビルド番号 を7回タップする．  
![image](https://user-images.githubusercontent.com/58753948/176999322-6f578121-8dea-4f97-ba30-ad233c78ef2b.png)
1. PIN を入力する．（開発者向けオプションが有効になりましたと表示される）  
![image](https://user-images.githubusercontent.com/58753948/176999364-99a78881-3652-490f-925a-89237bc9c674.png)
1. 設定 > システム をタップする．  
![image](https://user-images.githubusercontent.com/58753948/176999394-146fa3f1-1d20-444b-a191-95611daba5b7.png)
1. 設定 > 開発者向けオプション をタップする．  
![image](https://user-images.githubusercontent.com/58753948/176999416-7310439d-dd70-42e3-9534-1f96b00313ca.png)
1. USBデバッグ をONにする．  
![image](https://user-images.githubusercontent.com/58753948/176999430-85c1bf3f-05ac-4b1c-8dab-f3d0e6a7d315.png)

### VSCodeの設定
1. Androidで上記の手順を実施すると，デバイス選択画面で実機が表示されるので，それを選択する．  
![image](https://user-images.githubusercontent.com/58753948/176998915-6b812d43-557e-4d04-aac9-0386d24bed90.png)
1. 後はいつも通り，デバッグする．

## インストール方法
1. デバイスが認識されているか確認する．（されていない場合，デバッグ方法のAndroid端末の設定を実施する．）
```
flutter devices
```
![image](https://user-images.githubusercontent.com/58753948/176999178-7e48ca5b-3eae-44f5-90f3-6f43078dc3cf.png)
1. インストールする．
```
flutter install -d 端末識別番号
```
端末識別番号は，`flutter devices`での番号．  
![image](https://user-images.githubusercontent.com/58753948/176999219-dc5b25e3-f8c5-48e1-955e-dad6533c5382.png)

# iOS実機でのデバッグ/インストール方法 
iPhoneにアプリをインストールする方法については下記サイトを参考に実施した。  
[Mac(M1)で作ったFlutterアプリを実機iPhoneにインストールする](https://qiita.com/smiler5617/items/f7e89a5ed0405226eaa6)  
vscodeからインストールのコマンドを打っているため、windows PCからでもインストールできる可能性はある。  
その際、Xcodeで実施したRunner.xcodeprojへの設定を事前にマージしておく必要がある。  
 - 注意点  
デバッグのときに「codesignは、キーチェーンに含まれる….を使用して署名しようとしています」というメッセージが出て、パスワードを求められた。Mac PCのパスワードを入力すると解除された。  
[codesignは、キーチェーン](https://qiita.com/st43/items/65029dd6fcb316597b33)  
同じ方法でインストールできない場合は、Codemagicなどのツールを利用する必要がありそう。  
[【Mac不要】開発中のFlutter製アプリをiOSとAndroidに実機配備する手順 - Codemagic編](https://qiita.com/kami_teru/items/c7ed113d0ecdf7e48ff0)  
