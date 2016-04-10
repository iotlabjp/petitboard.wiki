このチュートリアルでは、Petito Board での開発に必要な初期設定を行い、テストコードを実行するところまで取り組んでもらいます。

# 1. 開発をはじめる前に

## 1.1 同梱物の確認
まず、同梱物に下記が入っているかどうか確認します。

* Petit Board 本体
* 取付用ナット  
* 給電用USB基板

<img src="http://iotlabjp.github.io/petitboard/images/tutorial1-1.jpg" width="320">

## 1.2 準備するもの
Petit Board で開発をするためには、加えて下記が必要となります。

### PC
初期設定や開発に必要となります。Windows/Mac/Linux が利用可能です。詳しくは、下記のページを参照ください。  
[Intel Edisonを手に入れたらやること](http://trac.switch-science.com/wiki/IntelEdisonStart)

### Intel Edison 本体と USB接続可能な拡張基盤
Petit Board は PC との USB 接続（デバイスモード）をサポートしていないため、Edison の初期設定に必要となります。  
製品例：  
[Intel® Edison Kit for Arduino](https://www.switch-science.com/catalog/1958/)
[Intel® Edison Breakout Board Kit](https://www.switch-science.com/catalog/1957/)

### USBケーブル （USB A－micro-B）
初期設定の PC と Edison の接続や、Petito Board の給電に使います。

## リード線
給電用基板と Petit Board を接続するために使います。電子工作で使われる一般的なものであれば問題ありません。

## はんだごて
給電用USB基板と Petit Board を接続するために必要となります。

## リチウムイオン電池（オプション）
電源として、USB からの給電の他に、電圧3.7V のリチウムイオンポリマー電池があると便利です。  
製品例：
[リチウムイオンポリマー電池400mAh](https://www.switch-science.com/catalog/821/)

# 2. 開発環境の準備

## 2.1 Edison の設定
Petit Board で開発を行うためには、Wifi 経由で ssh 接続ができる必要がありますので、下記のガイドを参考に Edison の初期設定を行ってください。  
[Getting Started ガイド](http://edison-lab.jp/gettingstarted/)

ただし、ファームウェア 2.1 Yocto 以降は、チュートリアルに従うと Edison へファイルの書き込みができないため、下記のページを参考にして、Phone Flash Tool Lite を使ってファームウェアの書き込みを行ってください。  
[Intel Edisonのファームウェアアップデートが出来ないときの対策](http://qiita.com/Cheap-Engineer/items/174b5a0de34db96943da)

正しく設定ができたら、同一ネットワーク内の PC から問題なく SSH 接続ができることを確認します。

```sh
ssh root@[設定した名前].local
```

# 2.2 Petit Board の取り付け

## USB 給電ボードの接続
Petit Board を使うためには、USBからの給電が必要となります。そのため、付属の給電用基板と Petit Board を下記の図のように、半田付けをしてつなげます。
<img src="http://iotlabjp.github.io/petitboard/images/tutorial2-1.jpg" width="320">

完成例  
<img src="http://iotlabjp.github.io/petitboard/images/tutorial2-2.jpg" width="320">

## 取り付け
付属のスペーサーとナットを使って、下記の写真の通り Edison を Petit Board へ固定します。
<img src="http://iotlabjp.github.io/petitboard/images/tutorial2-3.jpg" width="320">

取り付けができたら、PC と USBコードと接続し、LEDが点灯することを確認します。
<img src="http://iotlabjp.github.io/petitboard/images/tutorial2-4.jpg" width="320">


# 3. Petit Board を使った開発

## 3.1 SSH 接続の確認

Edison は電源に接続すると起動しますので、電源を入れて2〜3分程度経ったら、2.1 と同じ要領で、Petit Bard へ接続した Edison へも SSH 接続を行い、問題なく接続ができることを確認します。

```sh
ssh root@[設定した名前].local
```

## 3.2 mraa の設定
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

## 3.3 テストコードの実行
テスト用のコードを実行し、9軸センサーが問題なくことを確認します。テスト用のディレクトリを作成し、テストコードをダウンロードします。
```sh
mkdir test
cd test
wget https://raw.githubusercontent.com/iotlabjp/petitboard/gh-pages/test/Makefile
wget https://raw.githubusercontent.com/iotlabjp/petitboard/gh-pages/test/test.c
```



```sh
make
./test
```



```c
int main(void)
{
  init();
  init_acc(ACCEL_SCALE_2G);
  init_mag(MAG_SCALE_2GS);
  init_gyro(GYRO_SCALE_245DPS);

  for(int i = 0; i < 1000; i++) {
    FTriplet ftriplet;
    //read_acc(ACCEL_SCALE_2G, &ftriplet);
    //read_mag(MAG_SCALE_2GS, &ftriplet);
    read_gyro(GYRO_SCALE_245DPS, &ftriplet);
    float norm = sqrt(ftriplet.x * ftriplet.x + ftriplet.y * ftriplet.y + ftriplet.z * ftriplet.z);
    printf("%+9.4f %+9.4f %+9.4f %+9.4f\n", ftriplet.x, ftriplet.y, ftriplet.z, norm);
    usleep(1000 * 100);
  }

  return 0;
}
```