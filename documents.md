

[<img src="http://iotlabjp.github.io/petitboard/images/base_block.png" width="320"><br>外形及びコネクタ配置図（PDF）](https://github.com/iotlabjp/petitboard/blob/gh-pages/docs/drawing.pdf)



TA1 ピン配置

|#|Edison上の信号名|#|Edison上の信号名|
|:-----------|:------------|:-----------|:------------|
|1 |GP15		|2 |DC 5V in|
|3 |GP14		|4 |+5V out|
|5 |GP134 / UART_2_RX	|6 |+3.3V|
|7 |GP135 / UART_2_TX	|8 |+1.8V|
|9 |GND			|10|GND|
|11|GP19 / I2C_1_SCL	|12|PWRBTN#|
|13|GP20 / I2C_1_SDA	|14|GP12 / PWM_0|
|15|GP27 / I2C_6_SCL	|16|GP13 / PWM_1|
|17|GP28 / I2C_6_SDA	|18|GP182 / PWM_2|
|19|GP111 / SPI_2_FS1	|20|GP183 / PWM_3|
|21|GP110 / SPI_2_FS0	|22|GP131 / UART_1_TX|
|23|GP109 / SPI_2_CLK	|24|GP130 / UART_1_RX|
|25|GP115 / SPI_2_TXD	|26|GP129 / UART_1_RTS|
|27|GP114 / SPI_2_RXD	|28|GP128 / UART_1_CTS|

CN3 ピン配置

|||||
|:-----------|:------------|:-----------|:------------|
|1 |VBAT|2 |GND|

|||||
|:-----------|:------------|:-----------|:------------|
|TP5 |DC 5V in|TP6 |GND|
|TP7 |VBUS out|TP8 |GND|

[<img src="http://iotlabjp.github.io/petitboard/images/schematic.png" width="320"><br>回路図（PDF）](https://github.com/iotlabjp/petitboard/blob/gh-pages/docs/schematic.pdf)

###外部リンク

[9軸センサIC, LSM9DS0](http://www.st.com/web/jp/jp/catalog/sense_power/FM89/SC1448/PF258556)

[充電IC, BQ24074](http://www.tij.co.jp/product/jp/BQ24074)

[残量計IC, MAX17043](https://www.maximintegrated.com/jp/products/power/battery-management/MAX17043.html)
