# GroveIMU9DOF 9軸IMUセンサー

Grove - IMU 9DOFに搭載されているICM20600とAK09918を使用し、加速度、角速度、地磁気およびセンサー内部温度を測定します。

- ICM20600：3軸加速度、3軸角速度、温度
- AK09918：3軸地磁気

このクラスはセンサーの生データを読み取り、物理単位へ換算します。

オフセット補正、姿勢角計算、クォータニオン計算、センサーフュージョンは行いません。

## 測定量

- 3軸加速度
- 3軸角速度
- 3軸地磁気
- センサー内部温度

## 対応センサー

このクラスは、次のセンサーICを搭載したGrove - IMU 9DOFを対象としています。

| 機能 | センサーIC |
|---|---|
| 3軸加速度・3軸角速度・温度 | ICM20600 |
| 3軸地磁気 | AK09918 |

同じ9軸IMUでも、MPU6886、BMI270、BMM150、BMM350など、異なるセンサーICを搭載した製品には使用できません。

## サンプル

```ruby
i2c = I2C.new

imu = GroveIMU9DOF.new(i2c)

loop do
  if imu.read
    puts "----"

    puts "Accel:"
    puts "X=#{imu.accel_x} g"
    puts "Y=#{imu.accel_y} g"
    puts "Z=#{imu.accel_z} g"

    puts "Gyro:"
    puts "X=#{imu.gyro_x} dps"
    puts "Y=#{imu.gyro_y} dps"
    puts "Z=#{imu.gyro_z} dps"

    puts "Magnet:"
    puts "X=#{imu.magnet_x} uT"
    puts "Y=#{imu.magnet_y} uT"
    puts "Z=#{imu.magnet_z} uT"

    puts "Temperature:"
    puts "#{imu.temperature} C"
  else
    puts "IMU read failed"
  end

  sleep 0.1
end
```

## 測定値の更新

測定値を更新する前に、`read`メソッドを呼び出します。

```ruby
imu.read
```

ICM20600から加速度、角速度および温度を正常に読み出した場合は、`true`を返します。

読み出しに失敗した場合は、`false`を返します。

```ruby
if imu.read
  puts imu.accel_x
  puts imu.gyro_x
  puts imu.magnet_x
  puts imu.temperature
else
  puts "IMU read failed"
end
```

## 加速度

加速度は`g`単位で取得できます。

| メソッド | 説明 |
|---|---|
| `accel_x` | X軸方向の加速度 |
| `accel_y` | Y軸方向の加速度 |
| `accel_z` | Z軸方向の加速度 |

```ruby
if imu.read
  puts "X: #{imu.accel_x} g"
  puts "Y: #{imu.accel_y} g"
  puts "Z: #{imu.accel_z} g"
end
```

センサーを静止させた場合、重力方向の軸には、おおむね`1 g`または`-1 g`が現れます。

例えば、Z軸を上向きにして水平に置いた場合は、センサー基板の軸方向によって次のような値になります。

```text
X: 0.01 g
Y: -0.02 g
Z: 1.00 g
```

または、

```text
X: 0.01 g
Y: -0.02 g
Z: -1.00 g
```

軸の正負はセンサー基板の取り付け方向によって変わります。

## 角速度

角速度は`dps`、つまり度毎秒で取得できます。

| メソッド | 説明 |
|---|---|
| `gyro_x` | X軸回りの角速度 |
| `gyro_y` | Y軸回りの角速度 |
| `gyro_z` | Z軸回りの角速度 |

```ruby
if imu.read
  puts "X: #{imu.gyro_x} dps"
  puts "Y: #{imu.gyro_y} dps"
  puts "Z: #{imu.gyro_z} dps"
end
```

センサーを静止させた状態では、各軸はおおむね`0 dps`付近になります。

ただし、ジャイロセンサーにはゼロ点の個体差や温度ドリフトがあります。そのため、静止状態でも完全な`0.0`にはならないことがあります。

## 地磁気

地磁気は`uT`、つまりマイクロテスラ単位で取得できます。

| メソッド | 説明 |
|---|---|
| `magnet_x` | X軸方向の磁束密度 |
| `magnet_y` | Y軸方向の磁束密度 |
| `magnet_z` | Z軸方向の磁束密度 |

```ruby
if imu.read
  puts "X: #{imu.magnet_x} uT"
  puts "Y: #{imu.magnet_y} uT"
  puts "Z: #{imu.magnet_z} uT"
end
```

地球の地磁気は、場所や方向によって異なりますが、通常は数十`uT`程度です。

ただし、次のものをセンサーへ近づけると、測定値が大きく変化します。

- 磁石
- スピーカー
- モーター
- 鉄製の机や棚
- 電源ケーブル
- バッテリー
- M5Stack本体内部の磁石
- 大きな電流が流れる配線

方位の計算に利用する場合は、ハードアイアン補正およびソフトアイアン補正が必要です。このクラスでは、地磁気のオフセット補正や方位計算は行いません。

## 温度

ICM20600内部の温度を摂氏温度で取得できます。

```ruby
if imu.read
  puts "Temperature: #{imu.temperature} C"
end
```

`temperature`は周囲の気温ではなく、ICM20600内部の温度です。

M5Stack本体、マイコン、電源回路などの発熱の影響を受けるため、室温測定用の温度センサーとしては適していません。

## 生データ

換算前の符号付き16ビット整数も取得できます。

### 加速度の生データ

| メソッド | 説明 |
|---|---|
| `raw_accel_x` | X軸加速度の生データ |
| `raw_accel_y` | Y軸加速度の生データ |
| `raw_accel_z` | Z軸加速度の生データ |

```ruby
if imu.read
  puts imu.raw_accel_x
  puts imu.raw_accel_y
  puts imu.raw_accel_z
end
```

### 角速度の生データ

| メソッド | 説明 |
|---|---|
| `raw_gyro_x` | X軸角速度の生データ |
| `raw_gyro_y` | Y軸角速度の生データ |
| `raw_gyro_z` | Z軸角速度の生データ |

### 地磁気の生データ

| メソッド | 説明 |
|---|---|
| `raw_magnet_x` | X軸地磁気の生データ |
| `raw_magnet_y` | Y軸地磁気の生データ |
| `raw_magnet_z` | Z軸地磁気の生データ |

### 温度の生データ

```ruby
imu.raw_temperature
```

通常のプログラムでは、生データではなく、物理単位へ換算された次のメソッドを使用してください。

```ruby
imu.accel_x
imu.gyro_x
imu.magnet_x
imu.temperature
```

## 測定レンジ

現在のクラスでは、初期化時に次の測定レンジへ固定されます。

| 測定量 | レンジ | 換算係数 |
|---|---:|---:|
| 加速度 | ±2 g | 16384 LSB/g |
| 角速度 | ±250 dps | 131 LSB/dps |
| 地磁気 | ±4912 uT程度 | 0.15 uT/LSB |

加速度および角速度の測定レンジを指定する機能は、現在のクラスには実装されていません。

激しい動きを測定して値が上限または下限に張り付く場合は、加速度を±4 g、±8 gまたは±16 g、角速度を±500、±1000または±2000 dpsへ変更する実装が必要です。

## サンプリング設定

ICM20600は、次の設定で初期化されます。

| 項目 | 設定値 |
|---|---:|
| サンプルレート分周値 | `9` |
| ジャイロ用ローパスフィルター | `3` |
| 加速度用ローパスフィルター | `3` |
| 加速度レンジ | ±2 g |
| 角速度レンジ | ±250 dps |

AK09918は100 Hzの連続測定モードへ設定されます。

これらの設定を初期化時に変更する機能は、現在のクラスには実装されていません。

## 地磁気データの更新

`read`を呼び出すと、最初にICM20600から次の値を更新します。

- 加速度
- 角速度
- 温度

その後、AK09918のデータ準備状態を確認します。

新しい地磁気データが準備されている場合は、地磁気の値も更新します。新しい地磁気データがまだ準備されていない場合は、直前に取得した地磁気の値を保持します。

したがって、`read`が`true`を返しても、その回に地磁気データが更新されたとは限りません。

```ruby
if imu.read
  # 加速度・角速度・温度は今回の読み出しで更新されている
  #
  # 地磁気は新しいデータがなければ前回の値
  puts imu.magnet_x
end
```

## measureメソッド

`measure`メソッドは`read`と同じ測定処理を行います。

```ruby
imu.measure
```

以前のプログラムとの互換性のため、使用されない`sample_period`引数を渡すこともできます。

```ruby
imu.measure(0.1)
```

ただし、新しいプログラムでは、他のセンサークラスとAPIを統一するため、`read`の使用を推奨します。

```ruby
if imu.read
  puts imu.accel_x
end
```

## I2Cアドレス

このクラスでは、次のI2Cアドレスを使用します。

| センサーIC | I2Cアドレス |
|---|---:|
| ICM20600 | `0x69` |
| AK09918 | `0x0C` |

クラス内部でアドレスが固定されているため、初期化時の`address:`指定には対応していません。

ICM20600のアドレスを基板上で`0x68`へ変更した場合は、クラス内の定数も変更してください。

```ruby
ICM20600_ADDR = 0x68
```

## API一覧

### 測定操作

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `read` | `true` / `false` | センサーの測定値を更新する |
| `measure` | `true` / `false` | `read`と同じ測定を行う互換メソッド |

### 換算済み測定値

| メソッド | 戻り値 | 単位 | 説明 |
|---|---|---:|---|
| `accel_x` | Float | g | X軸加速度 |
| `accel_y` | Float | g | Y軸加速度 |
| `accel_z` | Float | g | Z軸加速度 |
| `gyro_x` | Float | dps | X軸角速度 |
| `gyro_y` | Float | dps | Y軸角速度 |
| `gyro_z` | Float | dps | Z軸角速度 |
| `magnet_x` | Float | uT | X軸地磁気 |
| `magnet_y` | Float | uT | Y軸地磁気 |
| `magnet_z` | Float | uT | Z軸地磁気 |
| `temperature` | Float | ℃ | ICM20600内部温度 |

### 生データ

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `raw_accel_x` | Integer | X軸加速度の生データ |
| `raw_accel_y` | Integer | Y軸加速度の生データ |
| `raw_accel_z` | Integer | Z軸加速度の生データ |
| `raw_gyro_x` | Integer | X軸角速度の生データ |
| `raw_gyro_y` | Integer | Y軸角速度の生データ |
| `raw_gyro_z` | Integer | Z軸角速度の生データ |
| `raw_magnet_x` | Integer | X軸地磁気の生データ |
| `raw_magnet_y` | Integer | Y軸地磁気の生データ |
| `raw_magnet_z` | Integer | Z軸地磁気の生データ |
| `raw_temperature` | Integer | 温度の生データ |

## クラス名とメソッド名の変更

元のクラスから、次の名称を変更しています。

| 変更前 | 変更後 |
|---|---|
| `IMU9DOF` | `GroveIMU9DOF` |
| `temperature_c` | `temperature` |

使用例も次のように変更してください。

```ruby
imu = GroveIMU9DOF.new(i2c)

if imu.read
  puts imu.temperature
end
```

## 注意

- `read`が`false`を返した場合は、その回の測定結果を使用しないでください。
- `read`の成功判定は、ICM20600の加速度、角速度および温度の読み出し結果に基づきます。
- 地磁気の新しいデータが準備されていない場合、前回の地磁気値が保持されます。
- 起動直後は、地磁気の初期値として`0.0`が返る場合があります。
- 地磁気センサーのオーバーフローが検出された場合、その回の地磁気データは使用されません。
- 加速度、角速度および地磁気のオフセット補正は行いません。
- 加速度から傾斜角を計算する機能はありません。
- ジャイロの積分による角度計算は行いません。
- 地磁気から方位を計算する機能はありません。
- クォータニオン、相補フィルター、Kalmanフィルター、Madgwickフィルターなどのセンサーフュージョンは実装していません。
- 高精度な角速度測定には、静止状態でのジャイロゼロ点補正が必要です。
- 高精度な方位測定には、地磁気のハードアイアン補正とソフトアイアン補正が必要です。
- M5Stack本体やケースに磁石が使われている場合、AK09918の測定値へ大きな影響を与える可能性があります。
- センサーの軸方向は、Grove - IMU 9DOF基板上の軸表示を確認してください。