https://www.seeedstudio.com/Grove-Gas-Sensor-BME688-p-5478.html

## 測定量
+ IAQインデックス (Indoor Air Quality, 室内空気質)
  + ガスの抵抗値
+ 気温
+ 湿度
+ 気圧

### IAQインデックスと室内空気質対応表

| IAQ | Air Quolity |
| :---: | :--- | 
| 0-50 | good|
|51-100| average|
|101-150|little bad|
|151-200|bad|
|201-300| worse|
|301-500| very bad|

## サンプル

```ruby
i2c = I2C.new
bme = BME688.new(i2c)

loop do
  if bme.read
    puts "--------------------------"
    puts "Gas : #{bme.gas_resistance} Ohm"
    puts "IAQ : #{bme.gas_score}"
    puts "Temp: #{bme.temperature} C"
    puts "Humi: #{bme.humidity} %"
    puts "Pres: #{bme.pressure} hPa"
  else
    puts "Measurement failed"
  end
  sleep 5
end
```

## 設定

オーバーサンプリングレート osr_t: (温度)，osr_h: (湿度)，osr_p: (圧力) を指定可能．指定しない場合はデフォルト値 (全て :x1) が使われる

シンボル | 倍率 | 設定値 | 効果
-- | -- | -- | --
:none | 0回 | 0x00 | 測定をスキップ（出力は 0 または前回の値）
:x1 | 1回 | 0x01 | 標準設定。ノイズはあるが高速・低消費電力
:x2 | 2回 | 0x02 | 精度と速度のバランスが良い
:x4 | 4回 | 0x03 | 安定した測定に向く
:x8 | 8回 | 0x04 | 高精度。ノイズの影響をかなり抑えられる
:x16 | 16回 | 0x05 | 最高精度。気圧の微細な変化（高度変化など）に最適

## 用途

用途 | 温度(osr_t:) | 気圧(osr_p:) | 湿度(osr_h:) | 特徴
-- | -- | -- | -- | --
室内空気質監視 | :x1 | :x1 | :x1 | ガス測定がメインの場合。標準的な設定。
ポータブル・電池駆動 | :x1 | :x1 | :x1 | 消費電力を最小限に抑え、電池持ちを優先。
気象観測・百葉箱 | :x2 | :x16 | :x1 | 気圧の精度を最大化し、天候の変化を捉える。
高精度IAQ/実験室 | :x2 | :x4 | :x1 | 測定値のフラつきを抑えたい場合。

