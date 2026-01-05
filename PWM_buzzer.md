
![image](https://github.com/user-attachments/assets/eacc01d2-d0b0-4f50-871e-8dad70ce39f7)

https://www.seeedstudio.com/Grove-Buzzer.html

## 特徴

+ PWM 機能で音階を作成

## サンプル (GPIO)

ブザーで 440 Hz の音を鳴らす．以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
pwm0 = PWM.new( 14 )
pwm0.freq(440) # 周波数の設定．440Hz に
pwm0.duty(50)  # デューティー比を 50% に
sleep 5        # 5 秒鳴らし続ける
pwm0.duty(0)   # デューティー比を 0% に = 消音
```