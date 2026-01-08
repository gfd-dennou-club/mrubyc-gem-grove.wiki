https://www.seeedstudio.com/Grove-3-Axis-Digital-Accelerometer-16g.html

## 測定量

+ Roll（ロール）
  + 回転軸: X軸 を中心とした回転
  + 動きのイメージ: 飛行機が羽を左右に振る動きや、スマホを横に傾ける動き
  + 値の変化:
    + 平置き（水平）で $0^\circ$ 
    + 右に $90^\circ$ 倒すと $90^\circ$
    + 左に $90^\circ$ 倒すと $-90^\circ$

+ Pitch（ピッチ）
  + 回転軸: Y軸 を中心とした回転
  + 動きのイメージ: 飛行機が機首を上げ下げする動きや、スマホを手前や奥に倒す動き
  + 値の変化
    + 平置き（水平）で $0^\circ$
    + 前（奥）に $90^\circ$ 倒すと $90^\circ$
    + 手前に $90^\circ$ 倒すと $-90^\circ$

## サンプル

```ruby
i2c = I2C.new()
accel = ADXL345.new(i2c, range: :G2)

loop do
  if accel.read
    puts "X: #{accel.x}, Y: #{accel.y}, Z: #{accel.z}"
    puts "Roll: #{accel.roll}°, Pitch: #{accel.pitch}°"

    # 強い衝撃を検知 (1.5gを超えたら)
    if accel.magnitude > 1.5
      puts "<F0><9F><92><A5> 衝撃を検知しました！"
    end
  end
  sleep 0.5
end
```

## 設定

測定範囲 (range:) を設定可能．

設定値 | 測定範囲 | 主な用途
-- | -- | --
:G2 | $\pm 2g$ | 静止状態の傾き検知、歩行などのゆっくりした動きに最適 (デフォルト)。
:G4 | $\pm 4g$ | 少し激しい動き、乗り物の振動など。
:G8 | $\pm 8g$ | スポーツの動作分析など。
:G16 | $\pm 16g$ | 強い衝撃、落下、衝突などを計測する場合。

