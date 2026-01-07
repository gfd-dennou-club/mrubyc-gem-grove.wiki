<img width="400" src="https://github.com/user-attachments/assets/5fdc256f-7c6f-45b9-b718-0be4a8103642" />

https://www.seeedstudio.com/Grove-CO2-Temperature-Humidity-Sensor-SCD41-p-5025.html

## 設定

項目 | SCD30 推奨値 | SCD40 推奨値 | 備考
-- | -- | -- | --
高度 (altitude) | 0 (設置場所による) | 0 (設置場所による) | 高い場所ほど設定が重要
温度補正 (temp_offset) | 2.0 〜 5.0 | 2.0 〜 5.0 | ボードの熱に合わせて調整
自動校正 (asc) | true | true | 定期的に外気に触れる環境で有効
計測間隔 (interval) | 2s (最短) | 5s (固定) | SCD40 は 5秒固定

## サンプル
```ruby
i2c = I2C.new()

options = {
  altitude: 0,        # 海抜100m
  temp_offset: 3.5,   # 温度オフセット 3.5度
  asc: false          # 自動校正オフ
}

scd = SCD41.new(i2c, options)

loop do
  if scd.read
    puts "Temp: #{scd.temperature} C"
    puts "Humi: #{scd.humidity} %"
    puts "CO2: #{scd.co2} ppm"
  end
  sleep 1
end
```