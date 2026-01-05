<img width="200" src="https://github.com/user-attachments/assets/808eadde-5862-462f-ad0c-3032cb2a27e2" />

https://www.seeedstudio.com/Grove-I2C-High-Accuracy-Temp-Humi-Sensor-SHT35.html

## 設定

再現性設定 (Repeatability) | 計測時間 (typ) | 消費電流 (計測時)
-- | -- | --
High | 12.5 ms | 600 µA
Medium | 4.5 ms | 600 µA
Low | 2.5 ms | 600 µA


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