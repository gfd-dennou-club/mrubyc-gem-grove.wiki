サーボモーターからは3本の端子が出ており，赤は電源のプラス，黒あるいは茶色はグランド（電源のマイナス）に接続する．オレンジあるいは黄色には制御信号を接続する．

サーボモータを制御するためには周期を 20 ms (周波数 50 Hz) にするのが基本だが，50 ~ 100 Hz 程度は許容される．またパルス幅は 1 ms から2 ms の間で変化させ，パルス幅が 1 ms の時にサーボモーターの軸の角度が 0 度となる．また 2 ms の時にサーボモーターの軸の角度は 180 度となる．半分の 1.5 ms の時は 90 度となる．この様にパルス幅を微妙に変えることによって，サーボモーターの軸の角度を 0 度から 180 度の間で制御することができる．

電圧は 5 V ピンにつなぐとよい．

![servo](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/95121a70-b6b7-4d6b-8266-81a8d706ef26)


```
servo = PWM.new(27, timer:2, channel:3, frequency:50)  # 周波数は 50 に．timer と channel はオプション
loop do
  servo.pulse_width_us( 1000 )
  sleep 1
  servo.pulse_width_us( 1500 )
  sleep 1
  servo.pulse_width_us( 2000 )
end
```
