## Overview
ペットのヘルスをサポートするスマートペットデバイス<br>
ペットと一緒に元気に仲良くくらそう

## アーキテクチャ図

## Raspberry Pi
Raspberry Pi4 Computer Model B 4GB RAM
- SoC：Broadcom BCM2711
- CPU：1.5GHz クアッドコア Cortex-A72（ARMv8、64bit L1=32KB、L2=1M）
- メモリー：4GB LPDDR4 RAM
- メモリーカードスロット：micro SDメモリーカード
- ビデオ出力：micro HDMI×2 (4Kデュアル)
- USB：USB2.0×2、USB3.0×2
- Ethernet：10/100/1000 Base-T
- WiFi：IEEE 802.11 b/g/n/ac 2.4/5GHz デュアルバンド
- Bluetooth：Bluetooth5.0
- 電源：USB type Cソケット 5V 3.0A / 2.54mm ピンヘッダー / PoE（要オプションPoE HAT）
- サイズ：85×56×18mm

### 購入済み
- Raspberry Pi4 Computer Model B 4GB RAM
- SDカード Sandisk 32GB
- HDMIケーブルmini
- ACアダプタ電源

### 動画の撮影と転送
[Amazon Kinesis Video Streams](https://aws.amazon.com/jp/kinesis/video-streams/)を使う<br>S3への動画保存も可能

どのようなカメラを買えばよいか？
カメラモジュールV2?<br>カメラモジュールV3?<br>
https://sozorablog.com/camera_shooting/

### 室温湿度の測定と転送
- 温湿度センサー（AM2320）
- ブレッドボード（ミニ）
- リード線（オスーメス）

[電子工作　ラズベリーパイで部屋の温度・湿度を測ってみよう！](https://www.fabshop.jp/denshikousaku-onshitudosensa/)

### 体重の測定と転送
これを使えば簡単にできそう。<br>
[デジタルロードセル 電子スケール ロードセル計量センサ](https://www.amazon.co.jp/HX711%E3%83%AD%E3%83%BC%E3%83%89%E3%82%BB%E3%83%AB%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB-24%E4%BD%8D%E7%B2%BE%E5%BA%A6AD%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB-%E5%9C%A7%E5%8A%9B%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB-Arduino-%E9%87%8D%E9%87%8F%E3%82%BB%E3%83%B3%E3%82%B55KG/dp/B07JL7NP3F/ref=sr_1_2?__mk_ja_JP=%E3%82%AB%E3%82%BF%E3%82%AB%E3%83%8A&dchild=1&keywords=%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%AD%E3%83%BC%E3%83%89%E3%82%BB%E3%83%AB+%E9%9B%BB%E5%AD%90%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB+%E3%83%AD%E3%83%BC%E3%83%89%E3%82%BB%E3%83%AB%E8%A8%88%E9%87%8F%E3%82%BB%E3%83%B3%E3%82%B5+%E9%87%8D%E9%87%8F%E3%82%BB%E3%83%B3%E3%82%B55KG&qid=1622935050&s=industrial&sr=1-2)

## 画面一覧
|画面|機能詳細|
|----|----|
|ログイン|アカウント登録ができる|
|エサチェック|あげたエサの確認ができる|
|室温チェック|部屋の室温、湿度が確認できる|
|動画チェック|動画のチェックができる、サムネイル形式で表示できる|
|体重チェック|体重のチェックができる、週、月単位での確認ができる|
|カレンダー機能|カレンダー機能|

## 画面遷移図
![](https://github.com/knysi3/momochi-z/blob/main/.pic/ScreenTrnDiagram.drawio.png)


## ER図
![](https://github.com/knysi3/momochi-z/blob/main/.pic/ER.drawio.png)



## 機能一覧