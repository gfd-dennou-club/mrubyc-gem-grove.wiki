<img width="400" src="https://github.com/user-attachments/assets/eb1873c1-883a-4ad0-9b54-fe8ef373e427" />

https://www.seeedstudio.com/Grove-Gas-Sensor-BME688-p-5478.html

## 設定

シンボル | 倍率 | 設定値 | 効果
-- | -- | -- | --
:none | 0回 | 0x00 | 測定をスキップ（出力は 0 または前回の値）
:x1 | 1回 | 0x01 | 標準設定。ノイズはあるが高速・低消費電力
:x2 | 2回 | 0x02 | 精度と速度のバランスが良い
:x4 | 4回 | 0x03 | 安定した測定に向く
:x8 | 8回 | 0x04 | 高精度。ノイズの影響をかなり抑えられる
:x16 | 16回 | 0x05 | 最高精度。気圧の微細な変化（高度変化など）に最適

## 用途

用途 | 温度(osr_t) | 気圧(osr_p) | 湿度(osr_h) | 特徴
-- | -- | -- | -- | --
室内空気質監視 | :x1 | :x1 | :x1 | ガス測定がメインの場合。標準的な設定。
ポータブル・電池駆動 | :x1 | :x1 | :x1 | 消費電力を最小限に抑え、電池持ちを優先。
気象観測・百葉箱 | :x2 | :x16 | :x1 | 気圧の精度を最大化し、天候の変化を捉える。
高精度IAQ/実験室 | :x2 | :x4 | :x1 | 測定値のフラつきを抑えたい場合。

## サンプル

```ruby
i2c = I2C.new
bme = BME688.new(i2c)

loop do
  if bme.read
    puts "--------------------------"
    puts "Temp: #{bme.temperature} C"
    puts "Humi: #{bme.humidity} %"
    puts "Pres: #{bme.pressure} hPa"
    puts "Gas : #{bme.gas_resistance} Ohm"
    puts "IAQ : #{bme.gas_score}"
  else
    puts "Measurement failed"
  end
  sleep 5
end
```