![image](https://github.com/user-attachments/assets/0e26b7cf-1eef-465d-8a98-5dc64557e7fc) 

https://www.seeedstudio.com/Grove-Button.html

## 特徴

+ GPIO 機能を入力モードで利用


## サンプル 1 (SIG ピンを接続)

LED の点灯・消灯を繰り返す．以下の例では GROVE ケーブルの SIG (黄色) ケーブルを 14 ピンに接続．入力専用ピンでない限りはプルアップを付ける．

```ruby
button = GPIO.new(14, GPIO::IN|GPIO::PULL_UP)
loop do
  puts button.read   # --> ボタンを押したら 1 が返る
  sleep 0.1
end
```

## サンプル 2 (VCC ピンを接続)

LED の点灯・消灯を繰り返す．以下の例では GROVE ケーブルの VCC (赤色) ケーブルを 14 ピンに接続．入力専用ピンでない限りはプルアップを付ける．

```ruby
button = GPIO.new(14, GPIO::IN|GPIO::PULL_UP)
loop do
  puts button.read   # --> ボタンを押したら 0 が返る
  sleep 0.1
end
```
