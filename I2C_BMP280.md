https://docs.m5stack.com/ja/unit/envII

https://docs.m5stack.com/ja/unit/Unit_ENV-IV

## 測定量
+ 気圧
+ 気温

## サンプル

```ruby
i2c = I2C.new
bmp = BMP280.new(i2c, osr_t: :x1, osr_p: :x4)

loop do
  if bmp.read
    puts "----"
    puts "temp: #{bmp.temperature}"
    puts "pres: #{bmp.pressure}"
  end
  sleep 1
end
```

## 設定

オーバーサンプリングレート osr_t: と osr_p: を指定可能．指定しない場合はデフォルト値 (osr_t は :x1, osr_p は :x4) が使われる 

キー | 指定可能な値 (Symbol) | 説明
-- | -- | --
osr_t: | :none, :x1, :x2, :x4, :x8, :x16 | 温度のオーバーサンプリング倍率
osr_p: | :none, :x1, :x2, :x4, :x8, :x16 | 気圧のオーバーサンプリング倍率

+ x1: 最速・低電力。温度変化の傾向を見る程度なら十分。
+ x4: バランス型。標準的な気圧計測。
+ x16: 最高精度。高度数10cm単位の変化を追いかけたい場合に有効。

## 参考：SHT との比較

特徴 | SHTシリーズ (SHT3x/4x) | BMP280
-- | -- | --
設定用語 | Repeatability (再現性) | Oversampling (オーバーサンプリング)
設定値 | Low, Medium, High | x1, x2, x4, x8, x16
仕組み | 1回の計測時間を長くし、内部で平均化を行う。 | 指定した回数分だけ連続計測し、ノイズを除去する。
メリット | Highにするほど湿度の微振動（ノイズ）が減る。 | 倍率を上げるほど気圧（高度）のふらつきが減る。
トレードオフ | 精度を上げると消費電力が増え、応答が遅くなる。 | 倍率を上げると計測時間が長くなり、消費電力が増える。

## 注意

+ BMP280 の温度は「気圧補正用」という側面が強いため，気温としては SHT の値を優先するのが一般的

