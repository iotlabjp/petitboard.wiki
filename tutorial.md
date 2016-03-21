# 1. 開発をはじめる前に

## 同梱物の確認
同梱物に下記が入っているかどうか確認します。

* Petit Board
* 電源用USB基板  
* ジャンパーピン ２本
* ピンヘッダー
* 取付用ナット  

## 準備するもの
Petit Board で開発をするためには、加えて下記が必要となります。

**Intel Edison 本体**  
これがなければ始まらない。Intel Edison モジュール本体です。
<img src="http://edison-lab.jp/assets/v/edison/images/module_hero.jpg" width="320">

**USB接続可能な Edison 用拡張基盤**  
Petit Board は USB 接続をサポートしていないため、Edison の初期設定の際に必要となります。  
製品例：  
[Intel® Edison Kit for Arduino](https://www.switch-science.com/catalog/1958/) ※ Edison 本体同梱  
[Intel® Edison Breakout Board Kit](https://www.switch-science.com/catalog/1957/) ※ Edison 本体同梱  
[SparkFun Intel® Edison Block - Base](https://www.switch-science.com/catalog/1991/)  

**リチウムイオン電池**  
電源として、電圧3.7V のリチウムイオンポリマー電池が必要です。  
製品例：  
[リチウムイオンポリマー電池400mAh](https://www.switch-science.com/catalog/821/)

**リチウムイオン電池充電器**  
上記のリチウムイオン電池の充電器です。  
製品例：  
[小型のリチウムイオン電池充電器(マイクロUSBタイプ)](https://www.switch-science.com/catalog/550/)

# 2. 開発環境の準備

## 2.1 Edison の設定
Petit Board で開発を行うためには、Wifi 経由で ssh 接続ができる事が必要になりますので、下記のガイドを参考に Edison の初期設定を行ってください。  
[Getting Started ガイド](http://edison-lab.jp/gettingstarted/)

ただし、ファームウェア 2.1 Yocto 以降は、チュートリアルに従うと Edison へファイルの書き込みができないため、下記のページを参考にして、Phone Flash Tool Lite を使ってファームウェアの書き込みを行ってください。  
[Intel Edisonのファームウェアアップデートが出来ないときの対策](http://qiita.com/Cheap-Engineer/items/174b5a0de34db96943da)

正しく設定ができたら、同一ネットワーク内の PC から問題なく SSH 接続ができることを確認します。

```sh
ssh root@[設定した名前].local
```

## 2.2 mraa の設定
Petit Board を使って各種センサーの値を取得するには、mraa という Intel の提供しているライブラリを使います。SSH 接続で root 権限で Edison 本体へ接続できていれば、下記のコマンドを実行するだけでインストールが可能です。  
```sh
echo "src mraa-upm http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586" > /etc/opkg/mraa-upm.conf
opkg update
opkg install mraa
```

また、node.js の mraa ライブラリもインストールします。  
```sh
npm install mraa
```

参考URL：  
https://github.com/intel-iot-devkit/mraa


