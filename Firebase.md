# フィンガープリントの登録方法
## Android
Google認証を使用するには，端末のフィンガープリントを登録する必要がある
1. Java Runtime Environmentをインストールする  
[Windows で Keytool コマンドを使う](https://knkomko.hatenablog.com/entry/2019/11/14/015738)の1. ～3. を実行する
1. SHA1フィンガープリントを確認する
    ```
    keytool -list -v -keystore 'debug.keystoreをフルパス' -alias androiddebugkey -storepass android -keypass android
    ```
    例）：
    ```
    '/c/Program Files/Java/jdk1.8.0_341/bin/keytool' -list -v -keystore 'c:\Users\user\.android\debug.keystore' -alias androiddebugkey -storepass android -keypass android
    ```
    ![image](https://user-images.githubusercontent.com/58753948/192071244-cfa82e3b-f572-47cd-ab2f-d8702bc9044a.png)
1. Firebase にフィンガープリントを追加する  
プロジェクトの概要の横の歯車アイコン > プロジェクトの設定 > マイアプリ  
![image](https://user-images.githubusercontent.com/58753948/192071303-620037cd-b775-4719-b830-de240aebec71.png)
1. google-service.json をダウンロードし，新たに設定する

# iOS
## GoogleService-Info.plistの配置  
1. firebase→プロジェクトの設定→AppleアプリからGoogleService-Info.plistをダウンロード  
1. Xcodeで該当プロジェクトのiOSディレクトリ配下Runner.xcodeprojを開く。Runnerディレクトリ配下にGoogleService-Info.plistを配置  
  
## 認証(firebase Authentication)の設定
[FlutterへFirebase AuthenticationとGoogle Sign-Inで簡単にログイン機能を実装](https://zenn.dev/welchi/articles/firebase-auth)  
上記参照。vscodeで該当プロジェクト配下ios/Runner/Info.plistにコードを追加  
reversed client IDはGoogleService-Info.plistに記載されている。  
