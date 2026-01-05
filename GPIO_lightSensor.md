![image](https://github.com/user-attachments/assets/7298a9af-f396-4730-820a-7822b0be7290)

https://www.seeedstudio.com/Grove-Light-Sensor-v1-2-LS06-S-phototransistor.html

## 特徴

+ ADC 機能で明るさに対応する電圧 (0~3.3V) を出力

## サンプル

以下のプログラムを実行しながらセンサーを手で覆うなどすると電圧が変化するようすが観測できる．

```ruby
sensor = ADC.new(34)
loop do
  puts( sensor.read )        #電圧
  sleep 1
end
```