# 概要
Google Mapの機能をAPIとして利用できるサービス．

# 導入手順
Google Maps PlatformのAPIとSDKを使用する際の基本的な導入手順は[Google Maps Platform スタートガイド](https://developers.google.com/maps/gmp-get-started#create-project)を参考にすることができる．

# SKD使用方法
GoogleMapSDKは[Google Maps for Flutter](https://pub.dev/packages/google_maps_flutter#google-maps-for-flutter)を参考にすることで使用することができる．  
下記のような機能を利用できる．
- 地図を表示する
- 地図のプロパティを変更する
- 地図にマーカーを表示する
- 地図に線を引く

詳細等は以下のサイトから確認できる．  
参考：[Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk?hl=ja)

# API使用方法
## distancematrixAPI
複数地点間をまとめてルート検索し，ルート距離と所要時間を取得することができるAPI．  
APIは以下のように実行する．
```
https://maps.googleapis.com/maps/api/distancematrix/json?parameters
```
- Required parameters
    - destinations：移動距離と時間を計算するための終点（Place ID，緯度経度等で指定する）
    - origins：現在地（Place ID，緯度経度等で指定する）
- Optional parameters（多数あるが一部を記載）
    - language
    - mode：移動モード（自動車や徒歩などを指定できる）
- Response
    - distance：距離
    - duration：時間

リクエストやレスポンスの詳細は，以下のサイトで確認できる．  
参考：[Distance Matrix](https://developers.google.com/maps/documentation/distance-matrix/distance-matrix)

## Place Details API
指定した`place_id`の詳細な情報を取得できるAPI．  
完全な住所，電話番号，ユーザの評価，レビューなどの情報を取得することができる．  
詳細表示機能においては，電話番号，営業時間，ウェブサイトURLの情報を取得するために使用している．  
APIは以下のように実行する．
```
https://maps.googleapis.com/maps/api/place/details/json?parameters
```
- Required parameters
    - place_id
- Optional parameters
    - fields：請求カテゴリ．指定しない場合，一番高価なAtmosphereでレスポンスが返ってくる．
    - language
    - region

レスポンスの情報の詳細などは以下のサイトから確認できる．  
参考：[Place Details](https://developers.google.com/maps/documentation/places/web-service/details)

## Nearby Search API
指定したエリア内の場所を検索できるAPI．  
キーワードを指定するか，検索する場所の種類を指定することで，検索リクエストを絞り込むことができる．
APIは以下のように実行する．
```
https://maps.googleapis.com/maps/api/place/nearbysearch/json?parameters
```
- Required parameters
    - location：緯度経度（カンマ区切り-latitude,longitude）
- Optional parameters（多数あるが一部を記載）
    - keyword
    - language
    - radius：場所の結果を返す半径（メートル単位）

リクエストやレスポンスの詳細は，以下のサイトから確認できる．  
参考：[Place Details](https://developers.google.com/maps/documentation/places/web-service/search-nearby)

## 画像取得方法
Nearby Seach APIなどで画像の情報が取得できるが，取得できるのは`photo_reference`と呼ばれる文字列である．  
画像の取得は以下のAPIを実行する．
```
https://maps.googleapis.com/maps/api/place/photo?parameters
```
- photo_reference：Nearby Seach APIなどで取得した文字列，必須パラメータ．
- maxheight：取得画像の最大高さ．元の画像が指定したサイズよりも小さいなら，元画像のサイズになる．オプションパラメータ．
- maxwidth：取得画像の最大幅．元の画像が指定したサイズよりも小さいなら，元画像のサイズになる．オプションパラメータ．

maxheightとmaxwidthを混在させた場合，maxwidthが優先されてそうだった．（公式には記述なし？）  
maxheightかmaxwidthはどちらかないと画像を取得できなかった．  
参考：[Place Photos](https://developers.google.com/maps/documentation/places/web-service/photos)