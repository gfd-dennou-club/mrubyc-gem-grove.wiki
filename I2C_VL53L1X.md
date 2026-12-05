# Grove ToF 4M（VL53L1X）

## 概要

Grove ToF 4Mは、STMicroelectronics製のToF距離センサー `VL53L1X` を使用した距離測定モジュールです。

赤外線が対象物で反射して戻るまでの時間を利用して、対象物までの距離をミリメートル単位で測定します。

## 測定量

- 距離
- 単位：mm

## I2C情報

項目 | 値
-- | --
センサー | VL53L1X
I2Cアドレス | `0x29`
I2Cアドレス（2進数） | `0b0101001`
モデルID | `0xEACC`
距離レジスタ | `0x0096`
レジスタアドレス長 | 16ビット

VL53L0Xも同じI2Cアドレス`0x29`を使用しますが、レジスタ構成は異なります。そのため、VL53L0X用のクラスをVL53L1Xでそのまま使用することはできません。

---

# 基本的な使い方

```ruby
i2c = I2C.new
tof = VL53L1X.new(i2c)

loop do
  if tof.read
    puts "Distance: #{tof.distance} mm"
  else
    puts "Measurement failed: #{tof.range_status}"
  end

  sleep 0.1
end
```

`read`は測定に成功したときに`true`、失敗したときに`false`を返します。

測定に成功した場合は、`distance`から距離を取得できます。

```ruby
tof.distance
```

距離の単位はmmです。

---

# 初期化

```ruby
tof = VL53L1X.new(
  i2c,
  timeout_ms: 500,
  continuous: nil,
  distance_mode: :long,
  timing_budget_ms: 50
)
```

すべてのキーワード引数を省略できます。

```ruby
tof = VL53L1X.new(i2c)
```

省略時は、次の設定が使用されます。

引数 | デフォルト値
-- | --
`timeout_ms:` | `500`
`continuous:` | `nil`
`distance_mode:` | `:long`
`timing_budget_ms:` | `50`

---

# キーワード引数

## timeout_ms:

測定結果が準備されるまで待機する最大時間を、ミリ秒単位で指定します。

```ruby
tof = VL53L1X.new(
  i2c,
  timeout_ms: 500
)
```

値 | 意味
-- | --
`0` | タイムアウトを無効にする
正の整数 | 指定したミリ秒でタイムアウトする
省略時 | `500`

### 注意

現在のクラスでは、`millis`が次のように定義されています。

```ruby
def millis
  0
end
```

この状態では経過時間を取得できないため、`timeout_ms:`を指定しても実際のタイムアウト処理は行われません。

タイムアウトを有効にするには、使用するマイコン環境に合わせて`millis`を実装する必要があります。

```ruby
def millis
  # 起動後の経過時間をミリ秒単位で返す
end
```

推奨値は次のとおりです。

用途 | 推奨値
-- | --
通常の測定 | `500`
長いタイミングバジェットを使用 | `1000`
タイムアウトを使用しない | `0`

---

## continuous:

測定モードと連続測定の間隔を指定します。

値 | 動作
-- | --
`nil` | 単発測定
`0` | Back-to-back連続測定
正の整数 | 指定した間隔で連続測定
省略時 | `nil`

単位はミリ秒です。

### 単発測定

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: nil
)
```

単発測定では、`read`を呼び出すたびに新しい測定を開始します。

```ruby
loop do
  if tof.read
    puts tof.distance
  end

  sleep 1
end
```

測定回数が少ない場合や、省電力を重視する場合に適しています。

### 一定間隔の連続測定

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: 100
)
```

この例では、100ms間隔で測定を開始します。

```ruby
loop do
  if tof.read
    puts tof.distance
  end

  sleep 0.1
end
```

### Back-to-back連続測定

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: 0
)
```

1回の測定が完了すると、直ちに次の測定を開始します。

最大速度で測定したい場合に使用しますが、マイコンとセンサーの消費電力は増加します。

### 連続測定間隔の制約

正の値を指定する場合、`continuous:`は`timing_budget_ms:`以上にする必要があります。

使用可能な例：

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: 100,
  timing_budget_ms: 50
)
```

使用できない例：

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: 20,
  timing_budget_ms: 50
)
```

この場合、測定に最大50ms使用する設定に対して、20ms間隔で次の測定を開始しようとするため、初期化時に次のエラーが発生します。

```text
invalid continuous period
```

### 推奨値

用途 | `continuous:` | `timing_budget_ms:`
-- | --: | --:
画面表示・教材 | `100` | `50`
人や物体の検出 | `50` | `33`または`50`
比較的安定した距離測定 | `120` | `100`
遠距離を重視 | `250` | `200`
最大速度 | `0` | `15`から`50`

通常は次の設定を推奨します。

```ruby
continuous: 100,
timing_budget_ms: 50
```

---

## distance_mode:

測定距離と外光耐性のバランスを指定します。

```ruby
tof = VL53L1X.new(
  i2c,
  distance_mode: :long
)
```

指定可能な値は次のとおりです。

値 | 特徴 | 最大距離の目安
-- | -- | --
`:short` | 近距離向け。外光の影響を受けにくい | 約1.3m
`:medium` | 距離と外光耐性の中間 | 約3m
`:long` | 遠距離向け | 最大約4m
省略時 | `:long` | 最大約4m

最大距離は、対象物の反射率、周囲光、対象面の角度、タイミングバジェットなどによって変わります。

実際の室内環境では、Longモードであっても安定して測定できる距離が2m程度になる場合があります。

### Shortモード

```ruby
tof = VL53L1X.new(
  i2c,
  distance_mode: :short,
  timing_budget_ms: 50
)
```

次のような用途に適しています。

- 1m程度までの距離測定
- 明るい室内
- 窓の近く
- 近距離の物体検出
- 応答速度を重視する場合

### Mediumモード

```ruby
tof = VL53L1X.new(
  i2c,
  distance_mode: :medium,
  timing_budget_ms: 50
)
```

次のような用途に適しています。

- Shortより遠くまで測定したい
- Longほどの最大距離を必要としない
- 距離と安定性のバランスを取りたい

### Longモード

```ruby
tof = VL53L1X.new(
  i2c,
  distance_mode: :long,
  timing_budget_ms: 50
)
```

次のような用途に適しています。

- 遠距離の壁や大きな対象物を測定する
- 周囲光が比較的少ない
- 白色など反射率の高い対象物を測定する
- 測定速度より最大距離を重視する

### 距離モードに関する注意

`4m`は常に測定できることを保証する値ではありません。

測定可能距離は、次の条件に大きく影響されます。

- 対象物の色
- 対象物の反射率
- 対象物の大きさ
- 対象面の角度
- 周囲光
- 窓から入る太陽光
- センサー前面の汚れ
- 保護フィルム
- 透明カバー
- タイミングバジェット

白い壁をセンサーに正対させ、周囲光を少なくすると、比較的遠くまで測定できます。

黒色の布、黒い樹脂、細い棒、斜めの面などは、測定可能距離が短くなります。

---

## timing_budget_ms:

1回の距離測定に使用できる時間を、ミリ秒単位で指定します。

```ruby
tof = VL53L1X.new(
  i2c,
  timing_budget_ms: 50
)
```

タイミングバジェットを長くすると、一般に次の効果があります。

- 測定値が安定しやすくなる
- 遠距離の対象物を検出しやすくなる
- 反射率の低い対象物を検出しやすくなる
- 測定速度が低下する
- 消費電力が増える

### 指定可能な値

```text
15, 20, 33, 50, 100, 200, 500
```

単位はミリ秒です。

### 距離モードごとの指定可能値

距離モード | 指定可能な値
-- | --
`:short` | `15`, `20`, `33`, `50`, `100`, `200`, `500`
`:medium` | `33`, `50`, `100`, `200`, `500`
`:long` | `33`, `50`, `100`, `200`, `500`

MediumまたはLongモードで、15msや20msを指定することはできません。

次の設定は使用できません。

```ruby
tof = VL53L1X.new(
  i2c,
  distance_mode: :long,
  timing_budget_ms: 20
)
```

この場合は、初期化時に次のエラーが発生します。

```text
invalid timing_budget_ms
```

### 推奨値

値 | 特徴 | 主な用途
--: | -- | --
`15` | 最速、Shortモード専用 | 高速な物体検出
`20` | 高速、Shortモード専用 | 近距離測定
`33` | 比較的高速 | 人や物体の検出
`50` | 速度と安定性のバランスがよい | 通常用途
`100` | 測定値が安定しやすい | 距離表示、教材
`200` | 遠距離や低反射率対象に向く | 遠距離測定
`500` | 最も長い測定時間 | 速度を重視しない測定

通常は`50`を推奨します。

```ruby
timing_budget_ms: 50
```

測定値が不安定な場合は、`100`または`200`を試してください。

---

# 推奨設定

## 通常用途

```ruby
tof = VL53L1X.new(
  i2c,
  continuous: 100,
  distance_mode: :long,
  timing_budget_ms: 50
)
```

速度と測定距離