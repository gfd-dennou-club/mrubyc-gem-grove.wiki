https://www.seeedstudio.com/Grove-CO2-Temperature-Humidity-Sensor-SCD30-p-2911.html

## 測定量
+ CO2 濃度
  + NDIR (非分散型赤外線方式): 赤外線がガスを通り抜ける際の減衰を測定
+ 気温
+ 湿度

## サンプル
```ruby
i2c = I2C.new()

puts "SCD30 Power-on wait..."
sleep 3                         #SCD30 の起動時間はマイコンよりはるかに遅いので待ちを入れる

scd = SCD30.new(i2c, altitude: 10, temp_offset: 2, asc: true)

loop do
  if scd.read
    puts "Temp: #{scd.temperature} C"
    puts "Humi: #{scd.humidity} %"
    puts "CO2: #{scd.co2} ppm"
  end
  sleep 10
end
```

## 設定

センサー高度補正 (altitude:)，温度オフセット (temp_offset:)，自動自己校正 (asc: Automatic Self-Calibration) を設定可能．

項目 | SCD30 推奨値 | SCD41 推奨値 | 備考
-- | -- | -- | --
高度 (altitude:) | 0 (設置場所による) | 0 (設置場所による) | 高い場所ほど設定が重要
温度補正 (temp_offset:) | 2.0 〜 5.0 | 2.0 〜 5.0 | ボードの熱に合わせて調整
自動校正 (asc:) | true | true | 定期的に外気に触れる環境で有効
計測間隔 (interval:) | 2s (最短) | 5s (固定) | SCD41 は 5秒固定

+ センサー高度補正 (altitude:)
  + CO2 濃度の測定は、周囲の気圧（空気の密度）に影響を受ける．気圧が低い（高度が高い）場所では空気が薄くなるため，補正を行わないと測定値が実際よりも低く出てしまう．
  ⁺ デフォルト値は 0 m
+ 温度オフセット (temp_offset:)
  + センサー内部の電子部品やマイコンボードからの伝熱により，センサー自体の温度が周囲の気温よりわずかに高く計測されることがある．これを差し引くための設定．
  + デフォルト値は 4 度
+ 自動自己校正 (asc: Automatic Self-Calibration)
  + センサーの経年劣化や物理的な衝撃によるズレを自動で直す機能
  + デフォルト値は true

