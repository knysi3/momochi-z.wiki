## Overview
ペットのヘルスをサポートするスマートペットデバイス<br>
ペットと一緒に元気に仲良くくらそう！

## アーキテクチャ図
検討中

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
- [ブレッドボード・ジャンパーワイヤー、オス-メス・オス-オス・メス-メスピッチ2.54mm * 40Pin](https://www.amazon.co.jp/gp/product/B07LG6R78R/ref=ppx_yo_dt_b_asin_title_o00_s00)
- [AM2320デジタル温度湿度センサー](https://www.amazon.co.jp/gp/product/B07FQPKQ7B/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
- [サンハヤト SAD-101 ニューブレッドボード](https://www.amazon.co.jp/gp/product/B00DSKCS68/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)
- [5MP 1080P Camera for raspberry pi 4 Model b カメラモジュールraspberryカメラモ赤外線ケース付き夜間LED](https://www.amazon.co.jp/gp/product/B07T5DZY73/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)
- [デジタルロードセル 電子スケール ロードセル計量センサ 重量センサ5KG](https://www.amazon.co.jp/gp/product/B07JL7NP3F/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)


### 動画の撮影と転送
[Amazon Kinesis Video Streams](https://aws.amazon.com/jp/kinesis/video-streams/)を使う<br>S3への動画保存も可能

どのようなカメラを買えばよいか？
カメラモジュールV2?<br>カメラモジュールV3?<br>
https://sozorablog.com/camera_shooting/

### 室温湿度の測定と転送
[電子工作　ラズベリーパイで部屋の温度・湿度を測ってみよう！](https://www.fabshop.jp/denshikousaku-onshitudosensa/)
- [温湿度センサー（AM2320）](https://www.amazon.co.jp/JINGLUYAO-AM2320デジタル温度湿度センサーAM2320B、SHT10、SHT11および他のシリーズに代わる/dp/B07FQPKQ7B)
- [ブレッドボード（ミニ）](https://www.amazon.co.jp/Rasbee-SYB-170-ミニブレッドボード-ホワイト1個-並行輸入品/dp/B01KRAS4NC/)
- [リード線（オスーメス）](https://www.amazon.co.jp/DiyStudio-20CM-ジャンパー線多色デュポンワイヤー120pcs、28AWGケーブル-ブレッドボード・ジャンパーワイヤー、オス-メス・オス-オス・メス-メスピッチ2-54mm-40Pin【2021人気限定】/dp/B07LG6R78R)

### 体重の測定と転送
[ラズパイを使って、重さをはかるよ](https://zenn.dev/kotaproj/articles/f0e0337c68a0057ec21c)
これを使えば簡単にできそう。<br>
[デジタルロードセル 電子スケール ロードセル計量センサ](https://www.amazon.co.jp/HX711ロードセルモジュール-24位精度ADモジュール-圧力センサーモジュール-Arduino-重量センサ5KG/dp/B07JL7NP3F)

## 画面一覧
|画面|機能詳細|
|----|----|
|ログイン|アカウント登録ができる|
|メイン画面|ペットの状態ダッシュボードをみれる|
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