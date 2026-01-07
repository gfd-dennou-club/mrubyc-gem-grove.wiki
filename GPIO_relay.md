https://www.seeedstudio.com/Grove-Relay.html

## 特徴

+ GPIO 機能を出力モードで利用

## サンプル (GPIO)

以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
led = GPIO.new(14, GPIO::OUT)
loop do
  led.write(1)
  sleep 1
  led.write(0)
  sleep 1
end
```
