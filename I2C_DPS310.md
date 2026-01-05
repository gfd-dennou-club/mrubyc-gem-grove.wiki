<img width="400" src="https://github.com/user-attachments/assets/11271559-6ee6-453b-9edb-7281d4278946" />

https://www.seeedstudio.com/Grove-High-Precision-Barometer-Sensor-DPS310-p-4397.html

## 設定

オプション名 | 指定値（シンボル） | デフォルト | 説明
-- | -- | -- | --
:mode | :command, :background | :command | 計測モード。詳細は後述。
:osr | :x1 〜 :x128 | :x64 | オーバーサンプリングレート（精度）。
:rate | :x1 〜 :x128 | :x1 | 1秒あたりの計測回数（Hz）。※:background時のみ有効。

### モードの違い (:mode)

+ :command (デフォルト) : read メソッドを呼んだ瞬間にセンサへ「計測開始」を指示し、完了を待ってから値を読み取ります。
  + メリット: 消費電力を最小限に抑えられます（計測時以外はスリープ）。
  + デメリット: measure 内で sleep が発生するため、実行に少し時間がかかります（OSR64の場合、約0.17秒）。
  + 用途: 数分おきの記録など、頻度の低い計測。

+ :background: センサが設定された :rate で自動的に計測を繰り返す。measure はセンサ内の最新データを拾うだけ。
  + メリット: measure 実行時に sleep 待ちが発生せず、メインループを高速に回せます。
  + デメリット: 常にセンサが動作するため、わずかに消費電力が増えます。
  + 用途: リアルタイムな高度監視、ドローン、ウェアラブル機器。

### 制約

バックグラウンドモードで使用する場合、「1回あたりの計測時間 × 回数（Rate）」が 1秒を超えてはいけない。

OSR設定 | 1項目(P or T)の計測時間 | 両方計測時の合計時間 | 設定可能な最大Rate
-- | -- | -- | --
:x8 | 約 12 ms | 約 24 ms | :x32 まで余裕あり
:x64 | 約 85 ms | 約 170 ms | :x4 まで推奨
:x128 | 約 165 ms | 約 330 ms | :x2 まで推奨


## サンプル 1 (コマンドモード)

```ruby
i2c = I2C.new()

dps310 = DPS310.new(i2c, osr: :x16 )

loop do
  if dps310.read
    puts "Temp: #{dps310.temperature} C"
    puts "Pres: #{dps310.pressure / 100.0} hPa"
  end
  sleep 5
end
```

## サンプル 2 (バックグラウンドモード)
```ruby
i2c = I2C.new()

dps310 = DPS310.new(i2c,
  mode: :background,
  osr:  :x64,
  rate: :x1
)

loop do
  if dps310.read
    puts "Temp: #{dps310.temperature} C"
    puts "Pres: #{dps310.pressure / 100.0} hPa"
  end
  sleep 5
end
```
