https://www.seeedstudio.com/Grove-16x2-LCD-White-on-Blue.html

## 特徴

+ 16 文字 x 2 行の液晶ディスプレイ

## サンプル

```ruby
#I2C 初期化
i2c = I2C.new()

# LCD 初期化
lcd = AQM0802A.new(i2c)

# LCD に "Hello World" 表示
lcd.clear          #初期化
str = "ESP"        #変数に値を代入
lcd.cursor(line:1)   #1行目にカーソル移動
lcd.print("Hello?!")
lcd.cursor(line:2)   #2行目にカーソル移動
lcd.print("from #{str}") #変数の埋め込み
```

## 注意

+ 現在は ASCII 文字のみサポート
