![image](https://github.com/user-attachments/assets/fba47617-2614-4c7f-b951-befb91631b5d)

https://www.seeedstudio.com/Grove-Mini-Fan-v1-1.html

## 特徴

+ GPIO 機能を出力モードで利用
+ PWM 機能で回転速度を制御可能


## サンプル (GPIO)

ファンの回転．以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．
sleep が短いとうまく回転しないことがあることに注意．

```ruby
fan = GPIO.new(14, GPIO::OUT)
loop do
  fan.write(1)
  sleep 5
  fan.write(0)
  sleep 5
end
```

## サンプル (PWM)

デューティー比を段階的に変更することで LED の明るさを段階的に変える．以下の例では LED の SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
fan = PWM.new(14, timer: 0)
num = 0
loop do
  fan.duty(num)           #デューティー比の設定．単位はパーセント．
  num = (num + 10) % 101
  sleep 5
  fan.duty(0)             #いったん止める
  sleep 2
end
```
