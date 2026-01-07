## GPIO 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで GPIO 信号を扱うように作られている． GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい． 

| 写真 | 機器名 | 動作方法 |
| :---: | :--- | :--- |
| <a href="https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html"><img src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/g/r/grove-led-pack-all-2.jpg" width=200></a>  | **LED** | [GPIO (OUT), PWM](GPIO_LED) |
| <a href="https://www.seeedstudio.com/Grove-Mini-Fan-v1-1.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06fplau7uf59lnoad5nqpjwxor.jpg"></a>| **miniファン** | [GPIO (OUT), PWM](GPIO_miniFan) |
| <a href="https://www.seeedstudio.com/Grove-Relay.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881127_3.jpg"></a> | **リレー** | [GPIO (OUT)](GPIO_relay) |
| <a href="https://www.seeedstudio.com/Grove-Button.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/p/e/perspectiive.jpg"></a>  | **タクトスイッチ** | [GPIO (IN)](GPIO_button)|
| <a href="https://www.seeedstudio.com/Grove-PIR-Motion-Sensor.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881121_3.jpg"></a>  | **モーションセンサ** | [GPIO (IN)](GPIO_pirMotion) |
| <a href="https://www.seeedstudio.com/Grove-Touch-Sensor.html"> <img width="200" alt="image" src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-07bazaar881144_3.jpg" /> </a> | **タッチセンサー** | [GPIO (IN)](GPIO_TouchSensorV1.2)|

## PWM

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで PWM 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| <a href="https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html"><img src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/g/r/grove-led-pack-all-2.jpg" width=200></a>  | **LED** | [GPIO (OUT), PWM](GPIO_LED) |
| <a href="https://www.seeedstudio.com/Grove-Mini-Fan-v1-1.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06fplau7uf59lnoad5nqpjwxor.jpg"></a>| **miniファン** | [GPIO (OUT), PWM](GPIO_miniFan) |
| <a href="https://www.seeedstudio.com/Grove-Buzzer.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedfile2018-08bazaar897328_1.jpg"></a>  | **ブザー** | [PWM](PWM_buzzer) |
| <a href="https://www.seeedstudio.com/Grove-Servo.html"><img width=200 src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/h/t/httpsstatics3.seeedstudio.comseeedimg2016-06rjmxymiq9lqxkkxxwg6udxfm.jpg"></a>  | **サーボモータ** | [PWM](PWM_servoMotor)|


## ADC 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで ADC 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| ![image](https://github.com/user-attachments/assets/7a37896a-3626-4851-bbd1-d7e9866f3329)  | **回転角速度センサ** | ADC, [利用方法](ADC_rotaryAngleSensor) |
| ![image](https://github.com/user-attachments/assets/d5186132-2654-4d3e-b9de-a37dbae8ef30)  | **サウンドセンサ** | ADC, [利用方法](ADC_soundSensor)|
| ![image](https://github.com/user-attachments/assets/7298a9af-f396-4730-820a-7822b0be7290)  | **ライトセンサ** | ADC, [利用方法](GPIO_lightSensor) |
| <img width="200" alt="image" src="https://github.com/user-attachments/assets/058697ae-6bd6-4859-8e3c-4d1fbcdbf46c" /> | **温度センサ** | ADC, [利用方法](ADC_TemperatureSensorV1.2)|
| <img width="200" src="https://github.com/user-attachments/assets/0168622c-0fbf-41a9-969c-4bc33a5a94d4" />  | **ロードセル** | HX711 とロードセルを組み合わせて利用, [利用方法](ADC_LoadCell_HX711) |

## その他

| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| <img width="200" src="https://github.com/user-attachments/assets/d47eb6c0-8764-4032-8e57-5e537bc5bfa5" />  | **LED_strip** | [WS2813](LED_WS2813) |
| <img width="200" src="https://github.com/user-attachments/assets/1035c97d-bf14-4b31-9796-d6919acf997c" />  | **円形 LED** | [MY9221](circularLED)|

## I2C

| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| <img width="200" src="https://github.com/user-attachments/assets/808eadde-5862-462f-ad0c-3032cb2a27e2" /> | **温度** |  [MCP9808](I2C_MCP9808) |
| <img width="200" src="https://github.com/user-attachments/assets/808eadde-5862-462f-ad0c-3032cb2a27e2" /> | **温度** |  [SHT35](I2C_SHT35) |
| <img width="200" src="https://github.com/user-attachments/assets/b8bfd76b-9bf1-427c-88a1-34d1fcbc6ab2" />| **UNIT ENV-II** |  [SHT30](I2C_SHT30), BMP280 [利用方法](I2C_BMP280) |
| <img width="200" src="https://github.com/user-attachments/assets/7cd8e6cd-9c39-4d5a-ba93-4f0eedb51753" /> | **UNIT ENV-IV** |  [SHT40](I2C_SHT40), BMP280 [利用方法](I2C_BMP280) |
| <img width="200" src="https://github.com/user-attachments/assets/eb1873c1-883a-4ad0-9b54-fe8ef373e427" />| **温度・湿度・気圧・ガス** |  [BME688](I2C_BME688)|
| <img width="200" src="https://github.com/user-attachments/assets/11271559-6ee6-453b-9edb-7281d4278946" />| **気圧** |  [DPS310](I2C_DPS310)|
| <img width="200" src="https://github.com/user-attachments/assets/6de62d4d-26bf-4061-8f33-130bcef5ceb4" />| **紫外線** |  [VEML6070](I2C_VEML6070)|
| <img width="200" src="https://github.com/user-attachments/assets/ea534ee0-6d3c-4c81-9c85-818ecbf5e876" />| **ステップカウンター** |  [BMA456](I2C_BMA456)|
| <img width="200" src="https://github.com/user-attachments/assets/286db367-5a04-4770-84a1-cbf69df918f9" />| **照度・カラー** |  [TMG39931](I2C_TMG39931)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **距離 (ToF)** |  [VL53L0X](I2C_VL53L0X)|
| <img width="200" src="https://github.com/user-attachments/assets/5fdc256f-7c6f-45b9-b718-0be4a8103642" />| **CO2・温度・湿度** |  [SCD41](I2C_SCD41)|
| <img width="200" src="https://github.com/user-attachments/assets/5fdc256f-7c6f-45b9-b718-0be4a8103642" />| **CO2** | [SCD30](I2C_SCD30)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **タッチ** |  [MPR121](I2C_MPR121)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **磁気** | [AS5600](I2C_AS5600)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **3軸加速度** | [ADXL345](I2C_ADXL345)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **High precision RTC (リアルタイムクロック)** | [PCF85063](I2C_PCF85063)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **16x2 LCD (White on Blue)* | [AQM0802A](I2C_AQM0802A)|
| <img width="200" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />| **LCD RGB backlight* | [AQM0802A](I2C_AQM0802A)|


