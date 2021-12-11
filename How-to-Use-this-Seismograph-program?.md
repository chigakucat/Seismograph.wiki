# files
## kasokudo_py3.py
加速度をただひたすら吐き出すプログラム。
```sh
$python2 ~/Seismograph/kasokudo.py >> ~/Seismograph/kasokudo.csv 
```
とすると、kasokudo.csvに出力がただひたすら書き込まれます。

ターミナルでそのまま実行すると、ターミナルにずらずらと
```時間, x加速度, y加速度, z加速度, frame: , frame```
が表示されます。frameは0から20刻みで増えていき、上限は10000です。加速度は約30Hz(1秒間に30回)で出力されます。

## data_dump.sh
データを１日の終わりに日付付きのファイルに切り分けるプログラム。

１日あたりのファイルサイズは大体400MBなので、1日1回、23:59にCrontabで実行すると良い。

```sh
$crontab -e
```
でcrontabの設定を行う。crontab -rと間違える事案が結構あるので要注意（-rは削除）。
基本的なcrontabの書き方については説明しない。ここでは以下のように書く。
``` sh
59 23 * * * sh ~/Seismograph/data_dump.sh
```
## graphdraw_py3.py
kasokudo_py3.pyで出てきたcsvファイルを整形作業した後、グラフ出力をするときに使うプログラムです。
作業詳細は後述

# old
oldフォルダー内のプログラムは使用非推奨です。
## kasokudo_py2.py
加速度をただひたすら吐き出すプログラム。
```sh
$python2 ~/Seismograph/kasokudo.py >> ~/Seismograph/kasokudo.csv 
```
とすると、kasokudo.csvに出力がただひたすら書き込まれます。 Python3だと想定通りに動かないので、Python3ではkasokudo_py3.pyを使用してください。

## graphdraw_py2.py
kasokudo.pyのところでも記載したkasokudo.csvをPythonでいい感じにグラフを作成してくれるものを作りました。こちらはリアルタイムではなく、あとから手動で作業して描画をする必要があります。
kasokudo_py3.pyを使用する際はフォーマットが違うので、graphdraw_py3.pyを使用してください。

## kasokudo_graph.py
使い物にならない。今後修正予定