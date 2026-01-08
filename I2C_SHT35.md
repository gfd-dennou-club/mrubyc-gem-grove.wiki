https://www.seeedstudio.com/Grove-I2C-High-Accuracy-Temp-Humi-Sensor-SHT35.html

## 測定量
+ 気温
+ 湿度

## サンプル

```ruby 
i2c = I2C.new
sht = SHT35.new(i2c, repeatability: :high) #デフォルトは :high

loop do
  if sht.read
    puts "----"
    puts "temp: #{sht.temperature}"
    puts "humi: #{sht.humidity}"
  end
  sleep 1
end
```

## 設定

初期化では，repeatability: を設定可能．設定しない場合は，デフォルトの :high が使われる．

再現性設定 (Repeatability) | 計測時間 (typ) | 消費電流 (計測時)
-- | -- | --
High | 12.5 ms | 600 µA
Medium | 4.5 ms | 600 µA
Low | 2.5 ms | 600 µA

## 参考：BMP との比較

特徴 | SHTシリーズ (SHT3x/4x) | BMP280
-- | -- | --
設定用語 | Repeatability (再現性) | Oversampling (オーバーサンプリング)
設定値 | Low, Medium, High | x1, x2, x4, x8, x16
仕組み | 1回の計測時間を長くし、内部で平均化を行う。 | 指定した回数分だけ連続計測し、ノイズを除去する。
メリット | Highにするほど湿度の微振動（ノイズ）が減る。 | 倍率を上げるほど気圧（高度）のふらつきが減る。
トレードオフ | 精度を上げると消費電力が増え、応答が遅くなる。 | 倍率を上げると計測時間が長くなり、消費電力が増える。


