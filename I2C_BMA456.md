<img width="400" src="https://github.com/user-attachments/assets/ea534ee0-6d3c-4c81-9c85-818ecbf5e876" />

https://www.seeedstudio.com/Grove-Step-Counter-BMA456.html

## 設定

シンボル | 測定範囲 | 分解能 (感度) | 用途の目安
-- | -- | -- | --
:g2 | $\pm 2g$ | $16384 \text{ LSB/g}$ | 高精度な傾き検知、微細な振動
:g4 | $\pm 4g$ | $8192 \text{ LSB/g}$ | 標準的（歩数計など）
:g8 | $\pm 8g$ | $4096 \text{ LSB/g}$ | 激しいスポーツ、衝撃検知
:g16 | $\pm 16g$ | $2048 \text{ LSB/g}$ | 衝突検知、非常に強い衝撃

+ 注: オーバーサンプリングレート (OSR) や出力データレート (ODR) は決め打ちにしている．

## サンプル

```ruby
i2c = I2C.new()
bma = BMA456.new(i2c, range: :g4)

loop do
  if bma.read
    puts "傾き: #{bma.tilt}"                                                             #デバイスの向き（Face Up, Landscape Leftなど）
    puts "歩数: #{bma.sw_steps} steps (SW)"                                              #プログラム起動時からの累計歩数
    puts "Accel: #{bma.accel[:x]}, #{bma.accel[:y]}, #{bma.accel[:z]}"                   # g 単位の加速度. 重力を含む
    puts "Accel_raw: #{bma.accel_raw[:x]}, #{bma.accel_raw[:y]}, #{bma.accel_raw[:z]}"   #生データ
    puts "Temp:  #{bma.temperature}"                                                     #センサーのチップ温度. 整数
  else
    puts "Measure failed"
  end
  sleep 0.1
end
```