![image](https://github.com/user-attachments/assets/fea72aff-fcbe-4ee1-b911-fa357bc3e607)

https://www.seeedstudio.com/Grove-Servo.html

## 特徴

+ サーボモーターからは3本の端子が出ており，赤は電源のプラス，黒あるいは茶色はグランド（電源のマイナス）に接続する．オレンジあるいは黄色には制御信号を接続する．

+ サーボモータを制御するためには周期を 20 ms (周波数 50 Hz) にするのが基本だが，50 ~ 100 Hz 程度は許容される．

+ パルス幅を変えることによって，サーボモーターの軸の角度を変えることができる．パルス幅は 1 ms から2 ms の間で変化させる． 
  + パルス幅が 1 ms の時にサーボモーターの軸の角度が 0 度となる．
  + パルス幅が 2 ms の時にサーボモーターの軸の角度は 90 度となる．

+ 電圧は 5 V ピンにつなぐとよい．

![servo](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/95121a70-b6b7-4d6b-8266-81a8d706ef26)

## サンプル

以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 27 ピンに接続．

```
servo = PWM.new(27, timer:1, frequency:50)  # 周波数は 50 に
loop do
  servo.pulse_width_us( 1000 )
  sleep 1
  servo.pulse_width_us( 1500 )
  sleep 1
  servo.pulse_width_us( 2000 )
  sleep 1
end
```
