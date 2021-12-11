## kasokudo.py
加速度をただひたすら吐き出すプログラム。
```sh
python ~/Seismograph/kasokudo.py >> ~/Seismograph/kasokudo.csv 
```
とすると、kasokudo.csvに出力がただひたすら書き込まれます。 python3だと想定通りに動かないので、今後改善しますしました。
## data_dump.sh
データを１日の終わりに日付付きのファイルに切り分けるプログラム。

１日あたりのファイルサイズは大体400MBなので、1日1回、23:59にCrontabで実行すると良い。

```sh
$crontab -e
```
crontab -rと間違える事案が結構あるので要注意。
## graphdraw.py
kasokudo.pyのところでも記載したkasokudo.csvをPythonでいい感じにグラフを作成してくれるものを作りました。こちらはリアルタイムではなく、あとから手動で作業して描画をする必要があります。
## kasokudo_graph.py
使い物にならない。今後修正予定