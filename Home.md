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

### 動画の撮影と転送
Amazon Kinesis Video Streamsを使う<br>
https://aws.amazon.com/jp/kinesis/video-streams/

どのようなカメラを買えばよいか？
カメラモジュールV2?<br>カメラモジュールV3?<br>
https://sozorablog.com/camera_shooting/

### 室温湿度の測定と転送

### 体重の測定と転送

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