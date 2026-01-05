![image](https://github.com/user-attachments/assets/7a37896a-3626-4851-bbd1-d7e9866f3329)

https://www.seeedstudio.com/Grove-Rotary-Angle-Sensor.html

## 特徴

+ ADC 機能で回転角度に対応する電圧 (0~3.3V) を出力

## サンプル

以下のプログラムを実行しながら角度を変えると電圧が変化するようすが観測できる．

```ruby
sensor = ADC.new(34)
loop do
  puts( sensor.read )        #電圧
  sleep 1
end
```