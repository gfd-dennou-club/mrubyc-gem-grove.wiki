
<img width="400" src="https://github.com/user-attachments/assets/1d11d5ea-bcd9-4aea-a01e-cbebb6464ed2" />

https://www.seeedstudio.com/Grove-I2C-UV-Sensor-VEML6070.html

## 設定

設定 | 待ち時間 (目安) | 推奨ケース | 特徴
-- | -- | -- | --
:T1_2 (1/2T) | 約 62.5ms | 真夏の直射日光、高山 | 紫外線が極めて強い環境で、数値が最大値(65535)に達して「飽和」してしまうのを防ぎたい時に使う。
:T1 (1T) | 約 125ms | 一般的な屋外利用（標準） | データシート上の基準となる設定です。まず迷ったらこの設定から始めるのがよい。
:T2 (2T) | 約 250ms | 曇天、木陰、窓際 | 紫外線が少し弱い環境で、より精度の高い数値を得たい場合に向いている。
:T4 (4T) | 約 500ms | 屋内、夕方、UVカットガラス越し | 非常に微弱な紫外線を検出したい時に使います。感度が最大になる。

## サンプル

```ruby
i2c = I2C.new

# 室内など暗い場所なので感度を上げて計測
veml = VEML6070.new(i2c, it: :T4)

loop do
  if veml.read
    # uv は 4倍された大きな値が出るが、
    # uv_status はそれを 1/4 に補正して正しく判定する
    puts "RAW Count:  #{veml.uv_raw}"    # 生の数値
    puts "UV Index:   #{veml.uv_index}"  # 物理量 (uv メソッドでも可)
    puts "Status:     #{veml.uv_status}" # 判定結果
  end
  sleep 10
end
```