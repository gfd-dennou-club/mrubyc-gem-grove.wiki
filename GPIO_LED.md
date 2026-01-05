
![image](https://github.com/user-attachments/assets/b842f4ef-4a15-42ee-a415-66cf092298cd)


https://www.seeedstudio.com/Grove-LED-Pack-p-4364.html

## 特徴

+ GPIO 機能を入力モードで利用

## サンプル

LED の点灯・消灯を繰り返す．以下の例では LED の SIG (黄色) ケーブルを 14 ピンに接続．

```ruby
gpio = GPIO.new(14, GPIO::OUT)
loop do
  gpio.write(1)
  sleep 1
  gpio.write(0)
  sleep 1
end
```