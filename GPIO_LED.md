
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
led = PWM.new(14, timer:0, frequency:1000, duty:0)
num = 0
loop do
  led.duty(num)           #デューティー比の設定．単位はパーセント．
  num = (num + 10) % 101
  sleep 0.1
end
```

## LED の明るさ調整

写真のように可変抵抗 (オレンジの部分) の平らな辺をコネクタに向けると，LED の明るさが最大となる．この写真のように可変抵抗を調整することを推奨する．

<img width=400 src="https://github.com/user-attachments/assets/b70c9644-74fe-4c1b-9822-5f26557e5ffa" />

## [確認中] 松江 Kosen Hack で利用している基板の癖(?)

CON1 (GPIO 27) と CON2 (GPIO 14) に接続した場合と，CON8 (GPIO2) に接続した場合では，LED の明るさが異なる．CON8 (GPIO 2) に接続した場合の方が LED は圧倒的に明るい．コネクタが繋がる抵抗値が異なると思われるが，基板製作者に確認中．


https://github.com/user-attachments/assets/b0d30940-34e6-4cbb-91ba-6eb07246b2eb

https://github.com/user-attachments/assets/070e94fb-e7a2-4d1d-a221-4c8552006290

なお，上記を確かめる際，プログラムは以下のように書いた．

```ruby
led1 = GPIO.new(27, GPIO::OUT)
led2 = GPIO.new(14, GPIO::OUT)
led3 = GPIO.new(2, GPIO::OUT)
loop do
  led1.write(1)
  led2.write(1)
  led3.write(1)
  sleep 1
  led1.write(0)
  led2.write(0)
  led3.write(0)
  sleep 1
end
```