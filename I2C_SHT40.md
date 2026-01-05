<img width="200" src="https://github.com/user-attachments/assets/7cd8e6cd-9c39-4d5a-ba93-4f0eedb51753" />


## 設定

再現性設定 (Repeatability) | 計測時間 (typ) | 消費電流 (計測時)
-- | -- | --
High | 6.9 ms | 315 µA
Medium | 3.7 ms | 315 µA
Low | 1.3 ms | 315 µA

## サンプル

```ruby 
i2c = I2C.new
sht = SHT40.new(i2c, repeatability: :high) #デフォルトは :high

loop do
  if sht.read
    puts "----"
    puts "temp: #{sht.temperature}"
    puts "humi: #{sht.humidity}"
  end
  sleep 1
end
```