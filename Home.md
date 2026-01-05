Welcome to the mrubyc-gem-grove wiki!

## GPIO 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで GPIO 信号を扱うように作られている． GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい． 

| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| ![image](https://github.com/user-attachments/assets/b842f4ef-4a15-42ee-a415-66cf092298cd)  | **LED** | GPIO (OUT), PWM, [利用方法](GPIO_LED) |
| ![image](https://github.com/user-attachments/assets/fba47617-2614-4c7f-b951-befb91631b5d)  | **ミニファン** | GPIO (OUT), PWM,  [利用方法](GPIO_miniFan)|
| ![image](https://github.com/user-attachments/assets/062371f6-3850-47cb-b95b-4b33b5f21287)  | **リレー** | GPIO (OUT), [利用方法](GPIO_relay) |
| ![image](https://github.com/user-attachments/assets/0e26b7cf-1eef-465d-8a98-5dc64557e7fc)  | **タクトスイッチ** | GPIO (IN), [利用方法](GPIO_button)|
| ![image](https://github.com/user-attachments/assets/526f8d2f-38fc-4159-9ec4-5b7316fb56d3)  | **モーションセンサ** | GPIO (IN), [利用方法](GPIO_pirMotion) |
| <img width="200" alt="image" src="https://github.com/user-attachments/assets/520811d4-d9b6-4e84-904c-9ef0094970aa" /> | **タッチセンサー** | GPIO (IN), [利用方法](GPIO_TouchSensorV1.2)|

## PWM

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで PWM 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| ![image](https://github.com/user-attachments/assets/b842f4ef-4a15-42ee-a415-66cf092298cd)  | **LED** | GPIO (OUT), PWM, [利用方法](GPIO_LED) |
| ![image](https://github.com/user-attachments/assets/fba47617-2614-4c7f-b951-befb91631b5d)  | **ミニファン** | GPIO (OUT), PWM, [利用方法](GPIO_miniFan)|
| ![image](https://github.com/user-attachments/assets/eacc01d2-d0b0-4f50-871e-8dad70ce39f7)  | **ブザー** | PWM, [利用方法](PWM_buzzer) |
| ![image](https://github.com/user-attachments/assets/fea72aff-fcbe-4ee1-b911-fa357bc3e607)  | **サーボモータ** | PWM, [利用方法](PWM_servoMotor)|


## ADC 

GROVE コネクタには端子が 4 つあるが，回路としては SIG ピンで ADC 信号を扱うように作られている．
GROVE コネクタをジャンパケーブルへ変換するケーブルを用いて，黒ケーブル (GND) を GND 端子に，赤ケーブル (VCC) を 3.3 V 端子に， 黄色ケーブル (SIG) を適当な空いている GPIO 端子に接続すればよい．


| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| ![image](https://github.com/user-attachments/assets/7a37896a-3626-4851-bbd1-d7e9866f3329)  | **回転角速度センサ** | ADC, [利用方法](ADC_rotaryAngleSensor) |
| ![image](https://github.com/user-attachments/assets/d5186132-2654-4d3e-b9de-a37dbae8ef30)  | **サウンドセンサ** | ADC, [利用方法](ADC_soundSensor)|
| ![image](https://github.com/user-attachments/assets/7298a9af-f396-4730-820a-7822b0be7290)  | **ライトセンサ** | ADC, [利用方法](GPIO_lightSensor) |
| <img width="200" alt="image" src="https://github.com/user-attachments/assets/058697ae-6bd6-4859-8e3c-4d1fbcdbf46c" /> | **温度センサ** | ADC, [利用方法](ADC_TemperatureSensorV1.2)|

## その他

| 写真 | 機器名 | 特徴・詳細リンク |
| :---: | :--- | :--- |
| <img width="200" src="https://github.com/user-attachments/assets/d47eb6c0-8764-4032-8e57-5e537bc5bfa5" />  | **LED (WS2813)** | WS2813  [利用方法](LED_WS2813) |
| ![image](https://github.com/user-attachments/assets/d5186132-2654-4d3e-b9de-a37dbae8ef30)  | **サウンドセンサ** | ADC, [利用方法](ADC_soundSensor)|
| ![image](https://github.com/user-attachments/assets/7298a9af-f396-4730-820a-7822b0be7290)  | **ライトセンサ** | ADC, [利用方法](GPIO_lightSensor) |
| <img width="200" alt="image" src="https://github.com/user-attachments/assets/058697ae-6bd6-4859-8e3c-4d1fbcdbf46c" /> | **温度センサ** | ADC, [利用方法](ADC_TemperatureSensorV1.2)|


## I2C

キットに含まれる LCD は，[[ライブラリ mrubyc-gem-aqm0802a|https://github.com/gfd-dennou-club/mrubyc-gem-aqm0802a/]]を利用すればよい．
この LCD  は松江高専の実習ボードに搭載されている LCD と中身は同じである．

![image](https://github.com/user-attachments/assets/7d6d0a5f-4341-47ac-9ee1-4ed1322f2378)



## 接続例

<img src="https://github.com/user-attachments/assets/0033a373-4227-44de-acb6-00ece83b260c" width=400>

![image](https://github.com/user-attachments/assets/f6427062-92c9-460e-accd-5160fe3f2588)


## 備考
- RGB LED (WS2813 mini) → 対応中
- Temperature & Humidity Sensor → 今のところ mruby/c での対応予定なし

![image](https://github.com/user-attachments/assets/3b66c224-0253-4510-a777-ecb00ce39fd4) (ミニモーションセンサー, 動作が安定しないので使わない)



# I2C


# Others
