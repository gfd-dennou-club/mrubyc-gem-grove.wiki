## 測定量
+ 気圧
+ 気温

## サンプル

```ruby
i2c = I2C.new
bmp = BMP581.new(i2c, osr_t: :x1, osr_p: :x4)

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

## 注意

+ FIFO, IIR フィルター, Power Mode などの実装は未対応．