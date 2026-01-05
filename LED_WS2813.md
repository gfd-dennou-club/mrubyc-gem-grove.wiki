<img width="400" src="https://github.com/user-attachments/assets/d47eb6c0-8764-4032-8e57-5e537bc5bfa5" />

https://www.seeedstudio.com/Grove-RGB-LED-WS2813-Mini-p-4269.html

## 特徴

+ WS2813 は「NZR (Non-Return-to-Zero)」という方式で通信する．

## クラス定義



## 注意

+ タイミングにシビアな部分は C 言語で拡張を書いている．
+ ファームウェアのビルドの際は，以下のように led_strip を使う宣言が必要．

```bash
$ idf.py add-dependency "espressif/led_strip^3.0.0"
$ make clean
$ make
```

## サンプル
```ruby
# 単体LED（1個）の場合
led = WS2813.new(gpio_pin: 18, led_count: 1)

led.write_all(r: 255, g: 255, b: 255)  #白色
sleep 3

# 1つ目のLEDの色を指定
loop do
  led.write(r: 255, g: 0, b: 0)
  sleep 1
  led.write(r: 0, g: 255, b: 0)
  sleep 1
  led.write(r: 0, g: 0, b: 255)
  sleep 1
  led.clear
end

## テープライト（例: 30個）の場合
#strip = WS2813.new(gpio_pin: 18, led_count: 30)

## 10番目のLEDだけ青くする
#strip.write(index: 10, r: 0, g: 0, b: 255)
#sleep 1

## 全てのLEDを一括でキーワード引数指定
#strip.write_all(r: 100, g: 255, b: 50)
```

