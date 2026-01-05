![image](https://github.com/user-attachments/assets/d5186132-2654-4d3e-b9de-a37dbae8ef30)

https://www.seeedstudio.com/Grove-Sound-Sensor-Based-on-LM358-amplifier-Arduino-Compatible.html

## 特徴

+ ADC 機能で音量に対応する電圧 (0~3.3V) を出力

## サンプル

以下のプログラムを実行しながら大きな声を出すと電圧が変化するようすが観測できる．

```ruby
sensor = ADC.new(34)
loop do
  puts( sensor.read )        #電圧
  sleep 1
end
```