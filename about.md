

## Edison を活用できる極小サイズ
Edison専用の超小型拡張基盤として 32.0 x 35.5 mm のサイズを実現しており、「小さく試作する」を突き詰めています。機能試作と外形の製品試作を同時に行うことができ、そのまま少量生産製品として活用することも可能です。

## 実用性の高い機能を集約

モーター等を制御する PWM を 4 つ、 I2C ・ SPI ・ UART などの通信線、 1.8V ・ 3.3V ・ そして 5V での電圧出力が可能です。 

電源は小型 LiPo バッテリーでの駆動に加え 5V での駆動および LiPo バッテリー の充電が可能。 さらに実使用においてニーズが高いバッテリー残量計と 9 軸モーションセンサー、 温度計を搭載し、 IoT ならではの使用ニーズにお応えしています。

Edison は内部に記憶領域があり、 Wifi 等の高速通信が可能なため、 SD カードについては今回の仕様から外し、PC 等からの通信に関しても、無線による SSH 接続、 他社拡張基盤を使った USB 接続が可能なため省略しています。

## 製品仕様

|  |  |
|:-----------|:------------|
| 型番  　 　| IOTLAB-001|
| サイズ  　　| 32.0 x 35.5 x 7.0 mm|
| 重量       |      3g|
| センサー    |LSM9DS0 9DOF IMU for full-range motion sensor
||  -Range scale|
||    ACCEL ± 2, 4, 6, 8 or 16g |
||    GYRO ± 245, 500 2000°/s |
||    MAG ±2,4,8,or12gauss |
||    TEMP -40 to +85°C |
||  -Interface|
||    I2C serial bus interface support standard and fast mode|
| GPIP        |          UART_2, I2C_6, PWMx4, SPI (level is 1.8V) |
||5v, 3.3v, VSYS, GND|
| 電源供給 |3.3v LiPo, 5V (battery charge and power supply)|
|その他| Battery gage,|