# BH1750FVI 照度センサー

M5Stack DLightに搭載されているBH1750FVIを使用し、周囲の明るさを測定します。

## 測定量

- 照度

照度の単位は `lx`（ルクス）です。

## サンプル

```ruby
i2c = I2C.new

light = BH1750FVI.new(i2c)

loop do
  if light.read
    puts "----"
    puts "lux: #{light.lux}"
  else
    puts "read failed"
  end

  sleep 1
end
```

## 測定値の取得

測定前に `read` メソッドを呼び出します。

```ruby
light.read
```

測定に成功した場合は `true`、失敗した場合は `false` が返ります。

```ruby
if light.read
  puts light.lux
else
  puts "read failed"
end
```

### lux

測定した照度を `lx`（ルクス）で返します。

```ruby
value = light.lux

puts "lux: #{value}"
```

出力例：

```text
lux: 587.5
```

`light` メソッドでも同じ値を取得できます。

```ruby
puts light.light
```

基本的には、物理量の単位が明確な `lux` メソッドの使用を推奨します。

## 設定

初期化時に、測定モードと測定時間を指定できます。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high,
  mtreg: 69
)
```

指定しなかった場合は、次のデフォルト値が使用されます。

| キー | デフォルト値 |
|---|---:|
| `mode:` | `:continuous_high` |
| `mtreg:` | `69` |
| `address:` | `0x23` |

## 測定モード

`mode:` で、分解能と測定方法を指定できます。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high
)
```

| 指定可能な値（Symbol） | 公称分解能 | 測定方法 | 説明 |
|---|---:|---|---|
| `:continuous_high` | 1 lx | 連続測定 | 標準的な高分解能モード |
| `:continuous_high2` | 0.5 lx | 連続測定 | より細かな照度変化を測定 |
| `:continuous_low` | 4 lx | 連続測定 | 測定速度と低消費電力を優先 |
| `:one_time_high` | 1 lx | 1回測定 | 測定後にPower Downへ移行 |
| `:one_time_high2` | 0.5 lx | 1回測定 | 高分解能で1回だけ測定 |
| `:one_time_low` | 4 lx | 1回測定 | 低分解能で1回だけ測定 |

### continuous_high

通常の照度測定に適した標準設定です。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high
)
```

測定を連続して行うため、定期的に `read` を呼び出すだけで照度を取得できます。

### continuous_high2

より細かな照度変化を測定する場合に使用します。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high2
)
```

公称分解能は0.5 lxです。通常の室内照度測定では、`:continuous_high` で十分です。

### continuous_low

測定速度を優先する場合に使用します。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_low
)
```

公称分解能は4 lxです。細かな変化は取得しにくくなりますが、高分解能モードより短い時間で測定できます。

### One Timeモード

One Timeモードでは、測定ごとに測定コマンドを送信し、測定完了後に自動的にPower Downへ移行します。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :one_time_high
)

loop do
  if light.read
    puts "lux: #{light.lux}"
  end

  sleep 1
end
```

低消費電力で、必要なときだけ測定する用途に適しています。

## Measurement Time

`mtreg:` で測定時の積分時間を指定できます。

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high,
  mtreg: 69
)
```

| 項目 | 値 |
|---|---:|
| 指定可能範囲 | `31`～`254` |
| デフォルト値 | `69` |

範囲外の値を指定した場合は、クラス内部で次のように補正されます。

- `31`未満の場合：`31`
- `254`を超える場合：`254`

### 標準設定

```ruby
mtreg: 69
```

一般的な室内照度の測定では、デフォルト値の`69`を推奨します。

### 暗い場所を測定する場合

```ruby
mtreg: 138
```

`mtreg`を大きくすると積分時間が長くなり、暗い場所での分解能が向上します。一方、次のような制約があります。

- 測定に時間がかかる
- 明るい場所で飽和しやすくなる
- 素早い明るさの変化への応答が遅くなる

### 明るい場所を測定する場合

```ruby
mtreg: 31
```

`mtreg`を小さくすると積分時間が短くなり、より明るい環境を測定しやすくなります。一方、暗い場所での分解能は低下します。

## I2Cアドレス

M5Stack DLightの通常のI2Cアドレスは`0x23`です。

通常は、アドレスを指定する必要はありません。

```ruby
light = BH1750FVI.new(i2c)
```

アドレスを明示する場合は、`address:`を指定します。

```ruby
light = BH1750FVI.new(
  i2c,
  address: 0x23
)
```

BH1750FVIは、ADDR端子の状態によって`0x5C`を使用する場合があります。

```ruby
light = BH1750FVI.new(
  i2c,
  address: 0x5C
)
```

## 推奨設定

### 通常の室内照度測定

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high,
  mtreg: 69
)
```

一般的な室内、教室、廊下などの照度測定に適しています。

### 細かな照度変化の測定

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high2,
  mtreg: 69
)
```

照度の小さな変化を取得したい場合に使用します。

### 暗い場所の測定

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :continuous_high2,
  mtreg: 138
)
```

暗所での分解能を高めたい場合に使用します。測定時間は標準設定より長くなります。

### 省電力測定

```ruby
light = BH1750FVI.new(
  i2c,
  mode: :one_time_high,
  mtreg: 69
)
```

定期的に1回だけ測定し、測定後にセンサーをPower Downへ移行させたい場合に使用します。

## 電源制御

### power_down

センサーをPower Down状態にします。

```ruby
if light.power_down
  puts "power down"
end
```

Power Down後は、`read`が`false`を返します。

### power_on

Power Down状態から測定を再開します。

```ruby
if light.power_on
  puts "power on"
end
```

`power_on`を呼び出すと、初期化時に指定した`mode:`と`mtreg:`が再設定されます。

```ruby
light.power_down

sleep 5

if light.power_on
  if light.read
    puts "lux: #{light.lux}"
  end
end
```

## API一覧

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `read` | `true` / `false` | 照度を読み込む |
| `lux` | Float | 照度をlx単位で返す |
| `light` | Float | `lux`と同じ値を返す |
| `power_down` | `true` / `false` | センサーをPower Down状態にする |
| `power_on` | `true` / `false` | センサーを起動して測定を再開する |
| `address` | Integer | 使用中のI2Cアドレスを返す |
| `mode` | Symbol | 使用中の測定モードを返す |
| `mtreg` | Integer | 使用中のMeasurement Time設定を返す |

## 照度の目安

測定値は、光源からの距離、受光面の向き、影、壁や机からの反射によって大きく変化します。

| 環境 | 照度の目安 |
|---|---:|
| 月明かり | 0.1～1 lx程度 |
| 暗い室内・足元灯 | 1～50 lx程度 |
| 廊下・間接照明 | 50～200 lx程度 |
| 一般的な室内 | 100～500 lx程度 |
| 教室・事務作業環境 | 300～750 lx程度 |
| 明るい作業机 | 500～1,000 lx程度 |
| 曇天の屋外 | 数千～数万lx程度 |
| 晴天の直射日光 | 数万～10万lx程度 |

例えば、夜間の蛍光灯下でセンサーを照明へ向けた場合、設置位置や角度によって数百lx程度になることがあります。

受光部を手で覆った場合、ほぼ0 lxまで低下します。

## 注意

- 照度の単位は`lx`です。
- センサーの受光面の向きによって測定値が大きく変化します。
- 同じ部屋でも、照明の直下、机上、部屋の隅では異なる値になります。
- 手、ケーブル、M5Stack本体などが受光部を遮ると、測定値が大きく低下します。
- `read`が`false`を返した場合は、`lux`の値を使用せず、次の測定を待ってください。
- One Timeモードでは、`read`を呼び出すたびに測定を開始するため、連続測定モードより結果の取得に時間がかかります。
- `mtreg`を大きくすると暗所での分解能が向上しますが、測定時間が長くなり、明るい環境で飽和しやすくなります。
- `mtreg`を小さくすると明るい環境を測定しやすくなりますが、暗所での分解能が低下します。
- センサーを透明なケースに入れる場合、ケースの透過率によって測定値が低下することがあります。
- 高精度な照度測定が必要な場合は、校正済みの照度計と比較して補正してください。