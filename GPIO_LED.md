
![image](https://github.com/user-attachments/assets/b842f4ef-4a15-42ee-a415-66cf092298cd)


https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html

## 特徴

+ GPIO 機能を出力モードで利用
+ PWM 機能で明るさを調整可能
+ 基板上の可変抵抗を調整することで (精密ドライバで回すことで)，LED の明るさを変化させられる 

## サンプル (GPIO)

LED の点灯・消灯を繰り返す．以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
led = GPIO.new(14, GPIO::OUT)
loop do
  led.write(1)
  sleep 1
  led.write(0)
  sleep 1
end
```

## サンプル (PWM)

デューティー比を段階的に変更することで LED の明るさを段階的に変える．以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
led = PWM.new(14, timer: 0)
num = 0
loop do
  led.duty(num)           #デューティー比の設定．単位はパーセント．
  num = (num + 10) % 101
  sleep 0.1
end
```