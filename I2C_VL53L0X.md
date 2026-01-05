<img width="400" src="https://github.com/user-attachments/assets/f5a92abb-3533-4468-81cf-1997e05677f4" />

https://docs.m5stack.com/ja/unit/TOF

## サンプル

```ruby
i2c = I2C.new()
# タイムアウト500ms、100ms間隔の連続計測モードで初期化
#vl53l0x = VL53L0X.new(i2c, timeout_ms: 500, continuous: 100)
vl53l0x = VL53L0X.new(i2c)

loop do
  if vl53l0x.read
    # 計測成功時
    puts "Distance: #{vl53l0x.distance} mm"
  else
    # タイムアウト等の失敗時
    puts "Measurement failed"
  end
  # 必要に応じてスリープ
  sleep 1
end
```