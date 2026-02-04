<img width="400" src="https://github.com/user-attachments/assets/1035c97d-bf14-4b31-9796-d6919acf997c" />

https://www.seeedstudio.com/Grove-Circular-LED.html

## 特徴

+ GROVE Circular LED（円形LED）は、24個のLEDが円状に並んだディスプレイモジュール
+ GPIO を 2 本使用した独自のシリアル通信で制御
  + LED ドライバ: MY9221

## クラス定義

## 注意

+ 現状では LED が 1 個欠けしている．クラスの不備だが原因解明まで至っていない．
+ タイミングにシビアな部分は C 言語で拡張を書いている．


## サンプル (松江 KOSEN HACK 用)

GROVE ケーブルの黄色線が DATA，白い路線が Clock となっている．以下の例では，GROVE の I2C コネクタに円形 LED を接続している．
ファームに書き込んだクラスにバグがあったので，クラス定義もメインプログラムに書いてください．

```ruby
class CircularLED
  def initialize(dat_pin: 21, clk_pin: 22)
    @d = dat_pin
    @c = clk_pin

    GPIO.new(@d, GPIO::OUT)
    GPIO.new(@c, GPIO::OUT)
    @leds = Array.new(24, 0)
  end

  def show
    my9221_transmit(@d, @c, @leds)
  end

  def on(id: 0, brightness: 40)
    if id >= 0 && id < 24
      @leds[id] = brightness
      show
    end
  end

  def clear
    i = 0
    while i < 24
      @leds[i] = 0
      i += 1
    end
  end

  def all_on(brightness: 40)
    i = 0
    while i < 24
      @leds[i] = brightness
      i += 1
    end
    show
  end
end


led = CircularLED.new(dat_pin: 21, clk_pin: 22)

led.all_on(brightness: 40)
sleep 2

loop do
  24.times do |i|
    led.clear
    led.on(id: i, brightness: 120)
    sleep 0.05
  end
end
```


## サンプル


GROVE ケーブルの黄色線が DATA，白い路線が Clock となっている．以下の例では，GROVE の I2C コネクタに円形 LED を接続している．

```ruby
led = MY9221.new(dat_pin: 21, clk_pin: 22)

led.all_on(brightness: 40)
sleep 2

loop do
  24.times do |i|
    led.clear
    led.on(id: i, brightness: 120)
    sleep 0.05
  end
end
```