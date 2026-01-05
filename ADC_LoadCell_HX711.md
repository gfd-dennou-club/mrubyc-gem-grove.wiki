<img width="400" src="https://github.com/user-attachments/assets/0168622c-0fbf-41a9-969c-4bc33a5a94d4" />

https://www.seeedstudio.com/Grove-ADC-for-Load-Cell-HX711-p-4361.html

## 特徴

+ ロードセルを使う場合，HX711 のようなアンプが必要

## 接続方法

<img width="500" src="https://github.com/user-attachments/assets/3b3444d3-8509-4d90-b379-232d21b3a14d" />


## クラス定義

## サンプル

GROVE ケーブルの黄色線が DATA，白い路線が Clock となっている．

```ruby
hx711 = HX711.new(dat_pin: 21, clk_pin: 22)

# 1. ゼロ点調整
puts "Step 1: Taring... Keep the scale empty."
hx711.tare
puts "Offset: #{hx711.offset}"

# 2. キャリブレーション実行 (iPhpne16 (170g) で調整する場合)
puts "Step 2: Place 170g object and wait..."
sleep 5 # 載せるための時間
new_scale = hx711.calibrate(170.0)
puts "Step 3: Calibration Done. New Scale: #{new_scale}"

# 以降、計測
loop do
  puts "Weight: #{hx711.read.to_i} g"
  sleep 0.5
end
```

## サンプル 2

サンプル 1 で得た offset, scale をそのまま使う場合

```ruby
hx711 = HX711.new(dat_pin: 21, clk_pin: 22, offset: -141153, scale: 420.5)

loop do
  puts "Weight: #{hx711.read.to_i} g"
  sleep 0.5
end
```
