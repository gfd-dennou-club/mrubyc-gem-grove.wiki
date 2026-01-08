## GPIO 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで GPIO 信号を扱うように作られている． GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい． 

| 外観(リンク) | 機器名 | 動作方法 | ライブラリ |
| :---: | :--- | :--- | :--- |
| <a href="https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html"><img src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/g/r/grove-led-pack-all-2.jpg" width=200></a>  | **LED** | [GPIO (OUT), PWM](GPIO_LED) | <a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Mini-Fan-v1-1.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06fplau7uf59lnoad5nqpjwxor.jpg"></a>| **miniファン** | [GPIO (OUT), PWM](GPIO_miniFan) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Relay.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881127_3.jpg"></a> | **リレー** | [GPIO (OUT)](GPIO_relay) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Button.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/p/e/perspectiive.jpg"></a>  | **タクトスイッチ** | [GPIO (IN)](GPIO_button)|<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-PIR-Motion-Sensor.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881121_3.jpg"></a>  | **モーションセンサ** | [GPIO (IN)](GPIO_pirMotion) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Touch-Sensor.html"> <img width="200" alt="image" src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881144_3.jpg" /> </a> | **タッチセンサー** | [GPIO (IN)](GPIO_TouchSensorV1.2)|<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |

## PWM

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで PWM 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 外観(リンク) | 機器名 | 動作方法 | ライブラリ |
| :---: | :--- | :--- | :--- |
| <a href="https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html"><img src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/g/r/grove-led-pack-all-2.jpg" width=200></a>  | **LED** | [GPIO (OUT), PWM](GPIO_LED) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Mini-Fan-v1-1.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06fplau7uf59lnoad5nqpjwxor.jpg"></a>| **miniファン** | [GPIO (OUT), PWM](GPIO_miniFan) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Buzzer.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-08bazaar897328_1.jpg"></a>  | **ブザー** | [PWM](PWM_buzzer) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Servo.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06rjmxymiq9lqxkkxxwg6udxfm.jpg"></a>  | **サーボモータ** | [PWM](PWM_servoMotor)|<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |


## ADC 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで ADC 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 外観(リンク) | 機器名 | 動作方法 | ライブラリ |
| :---: | :--- | :--- | :--- |
| <a href="https://www.seeedstudio.com/Grove-Rotary-Angle-Sensor.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881159_2.jpg"></a> | **回転角速度センサ** | [ADC](ADC_rotaryAngleSensor) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2017-02fhpnt4qmmyzrtwvb40liimrw.jpg"></a> | **サウンドセンサ** | [ADC](ADC_soundSensor)|<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-Light-Sensor-v1-2-LS06-S-phototransistor.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-10po8b7qd0xnlnchgogziq9g3d.jpg"></a>| **ライトセンサ** | [ADC](GPIO_lightSensor) |<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://wiki.seeedstudio.com/ja/Grove-Temperature_Sensor_V1.2/"><img width=200 src="https://files.seeedstudio.com/wiki/Grove-Temperature_Sensor_V1.2/img/Grove_Temperature_Sensor_View.jpg"></a>| **温度センサ** | [ADC](ADC_TemperatureSensorV1.2)|<a href="https://github.com/mruby/microcontroller-peripheral-interface-guide">共通 I/O API ガイドライン</a> |
| <a href="https://www.seeedstudio.com/Grove-ADC-for-Load-Cell-HX711-p-4361.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/g/r/grove-adc-for-load-cell-hx711-preveiw.jpg"></a>  | **ロードセル(重量センサ)用ADC** | [HX711](ADC_LoadCell_HX711) |<a href="https://github.com/gfd-dennou-club/mrubyc-gem-grove/blob/main/src/hx711.rb">hx711.rb</a>|


## I2C

センサー系は基本的に以下のプログラム構造となるようメソッドを統一している
```ruby
i2c = I2C.new
sensor = SENSOR.new( i2c, options )
loop do
  sensor.read              #値の読み込み
  puts sensor.temperature  #温度の出力
end
```

| 外観(リンク) | 機器名 | 動作方法 | ライブラリ |
| :---: | :--- | :--- | :--- |
|<a href="https://docs.m5stack.com/ja/unit/envII"><img width=200 src="https://static-cdn.m5stack.com/resource/docs/products/unit/envII/envII_02.webp"></a>| **UNIT ENV-II (温度・湿度・気圧)** | 温度・湿度 → [SHT30](I2C_SHT30) <br> 気圧 → [BMP280](I2C_BMP280) |
|<a href="https://docs.m5stack.com/ja/unit/Unit_ENV-IV"><img width=200 src="https://static-cdn.m5stack.com/resource/docs/products/unit/ENV%E2%85%A3%20Unit/img-949651d3-241e-46c6-a355-833e97cecdb2.webp"></a>| **UNIT ENV-IV (温度・湿度・気圧)** |   温度・湿度 →[SHT40](I2C_SHT40) <br> 気圧 → [BMP280](I2C_BMP280) |
|<a href=""><img width=200 src=""></a>| **温度・湿度・気圧・ガス** |  [BME688](I2C_BME688)|
|<a href=""><img width=200 src=""></a>| **温度・湿度・CO2** | [SCD41](I2C_SCD41)|
|<a href=""><img width=200 src=""></a>| **温度・湿度・CO2** | [SCD30](I2C_SCD30)|
|<a href=""><img width=200 src=""></a>| **温度・湿度** |  [SHT35](I2C_SHT35) |
|<a href=""><img width=200 src=""></a>| **温度** |  [MCP9808](I2C_MCP9808) |
|<a href=""><img width=200 src=""></a>| **気圧** |  [DPS310](I2C_DPS310)|
|<a href=""><img width=200 src=""></a>| **紫外線** |  [VEML6070](I2C_VEML6070)|
|<a href=""><img width=200 src=""></a>| **照度・カラー** |  [TMG39931](I2C_TMG39931)|
|<a href=""><img width=200 src=""></a>| **磁気** | [AS5600](I2C_AS5600)|
|<a href=""><img width=200 src=""></a>| **距離 (ToF)** |  [VL53L0X](I2C_VL53L0X)|
|<a href=""><img width=200 src=""></a>| **3軸加速度** | [ADXL345](I2C_ADXL345)|
|<a href=""><img width=200 src=""></a>| **タッチセンサ** |  [MPR121](I2C_MPR121)|
|<a href=""><img width=200 src=""></a>| **ステップカウンター** |  [BMA456](I2C_BMA456)|
|<a href=""><img width=200 src=""></a>| **高精度リアルタイムクロック** | [PCF85063](I2C_PCF85063)|
|<a href=""><img width=200 src=""></a>| **16x2 LCD (White on Blue)** | [AQM0802A](I2C_AQM0802A)|
|<a href=""><img width=200 src=""></a>| **RFID** | [AQM0802A](I2C_AQM0802A)|

## その他

| 外観(リンク) | 機器名 | 動作方法 | ライブラリ |
| :---: | :--- | :--- | :--- |
| <a href=""><img width=200 src=""></a>| **LED_strip** | [WS2813](LED_WS2813) |
| <a href=""><img width=200 src=""></a>| **円形 LED** | [MY9221](circularLED)|
