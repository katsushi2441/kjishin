# Kurage 地震ハザードマップ（名古屋版） (kjishin)

住所または**地番**を入れると、南海トラフ地震（最大クラス）で想定される
**震度**と**液状化の危険度**を返す。名古屋市の公開データ（CC BY 4.0）にもとづく。

- 公開: https://kurage.exbridge.jp/kjishin.php/
- バックエンド: `127.0.0.1:18353`（user unit `kjishin.service`）
- 収録: **126,385メッシュ（約50m）** ＋ **982,180筆**（地番参考図）
- 対象は**名古屋市内のみ**。市外は「範囲外」と返す

## 活断層マップ(kfault)との違い

| | |
|---|---|
| kfault | 活断層の線の**直上か、何メートル離れているか**。**震源**の話 |
| **kjishin** | その場所が**何震度になり、液状化するか**。**揺れの結果**の話 |

市内のほぼ全域が震度6弱以上（6弱 51.5%・6強 46.4%・震度7 1.3%）。

## 地番で判定精度を上げている

Kurageの防災GISはどれも「住所は町丁目の代表点だから地番で確認してください」と断ってきた。
名古屋市は**地番参考図をCC BY 4.0で公開している**ので、市内に限っては**筆の形**で判定できる。

- 地番を入れれば、その筆にかかるメッシュを全部見て、**計測震度の幅**（例: 6.06〜6.18）で返す
- 住所を入れた場合も、代表点が筆に乗っていればその筆で判定する
- 液状化は**いちばん危険な側**を代表にする（敷地の一部でも危険が高いなら伝えないと意味がない）

**座標系の罠**: 地番参考図は `.prj` が入っておらず、座標は**平面直角座標系（メートル）**。
愛知県は**第VII系（EPSG:6675）**。実測で確認した（栄三丁目の筆が 35.16192N/136.90463E＝名古屋中心部。
第6系だと京都、第8系だと静岡に飛ぶ）。取り込み時に EPSG:6668 へ変換している。

## 液状化の「判定対象外」（推測で埋めていない）

PL値に **-1.0（4,930）と -6.6（30,665）** の2種類の負の値がある。どちらもPL値と沈下量が
同じ値＝計算結果ではなく欠測コード。**この2つの定義は配布元にも市の公開資料にも無い。**

分布を実測した: -6.6の94.2%・-1.0の87.9%が市の**東側**（熱田台地・東部丘陵）、
有効値の69.9%は**西側**（沖積低地）。→ 液状化の判定対象になっていない地盤として扱う。

**-1.0 と -6.6 の違いは分からないので区別せず「判定対象外」とまとめる。**
「判定対象外」と「危険度なし（PL=0）」は画面で必ず分ける。市に確認が取れたら直す。

## MCP同梱

`kjishin_mcp.py`（3ツール）。Claude Code / Codex / Claude Desktop から住所判定を呼べる。

```
claude mcp add kjishin -- /path/to/kjishin/.venv/bin/python /path/to/kjishin/kjishin_mcp.py
```

- `kjishin_check` 住所・地番・座標から震度と液状化
- `kjishin_parcel` 地番から筆の位置と範囲
- `kjishin_status` 収録件数・データ時点・出典

読むだけで書き込む口は無い。**判定は製品本体の関数をそのまま呼ぶ**ので画面と食い違わない。
notes（予測であって確定ではない等）を必ず一緒に返し、AIが数字だけ抜いて断言しないようにしている。

## 動かす（自分の環境に構築する）

2026-12-19 に、GitHub から新しく取得したコピーで次の手順を最後まで実行して確かめました。

### 動作条件

- Linux（Ubuntu 22.04 で確認）
- **Python 3.10 以上**（3.10.12 で全工程を確認）。3.8・3.9 でも pip が古い版のライブラリを選んで動きましたが、
  保守が終わった版なので勧めません。
- ディスク 約1.6GB（取得した ZIP 約0.9GB・地番の DB 約0.55GB・震度の DB 約24MB）。取り込み後は ZIP を消せます。
- インターネット接続（取り込み時のデータ取得と、住所から位置を引く国土地理院のAPI）
- PostGIS・Docker・GDAL は要りません。

### 取得と依存

```bash
git clone https://github.com/katsushi2441/kjishin.git
cd kjishin
python3 -m venv .venv
.venv/bin/pip install fastapi "uvicorn[standard]" jinja2 requests shapely pyproj pyshp
```

### 震度・液状化の取り込み（約5秒）

取得した ZIP の置き場所を `KJISHIN_RAW_DIR` で指定します。指定しないとコード内の固定の場所に書こうとし、
その場所が無い・書けない環境では止まります。

```bash
KJISHIN_RAW_DIR=$PWD/raw .venv/bin/python scripts/load_nagoya.py
# 合計 126,385 メッシュ／計測震度 4.65〜6.77／液状化の判定対象外 35,595
```

### 地番参考図の取り込み（約3〜4分）

**注意**: `scripts/load_chiban.py` は ZIP の置き場所（`RAW`）と DB の実体（`DB_REAL`）がファイル冒頭で
固定の場所になっていて、環境変数では変えられません。実行前に、この2行を自分の環境の場所
（例: `ROOT / "raw_chiban"` と `ROOT / "dbreal" / "chiban.sqlite"`）に書き換えてください。
また `RAW` のフォルダを先に作っておかないと、最初の町丁コードの保存で `FileNotFoundError` になります。

```bash
mkdir -p raw_chiban          # RAW に指定したフォルダ
.venv/bin/python scripts/load_chiban.py
# 合計 982,180 筆／DB …/chiban.sqlite （0.55 GB）
# data/chiban.sqlite は DB_REAL へのシンボリックリンクになる
```

### 起動と確認

```bash
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
```

ポート番号は例です。別の端末から:

```bash
curl http://127.0.0.1:8000/healthz
# {"ok":true,"mesh":126385,"parcels":982180,"vintage":"令和7年8月時点（…）"}
curl -G http://127.0.0.1:8000/api/check --data-urlencode 'q=中川区富田町大字春田字上野田1444-3'
# "status":"inside","parcel":"1444-3","shindo":"震度6強","liquefaction":"液状化の危険度が極めて高い"
curl -G http://127.0.0.1:8000/api/check --data-urlencode 'q=中区栄3丁目1-1'
# 筆にかかる5メッシュの幅で "shindo_i_min":5.893,"shindo_i_max":5.924
curl -G http://127.0.0.1:8000/api/check --data-urlencode 'q=名古屋市千種区東山元町'
# "liquefaction":"液状化の判定対象外"
curl -G http://127.0.0.1:8000/api/check --data-urlencode 'q=愛知県豊田市一色町'
# "status":"outside"（名古屋市外）
```

地番は「区名＋町丁名＋地番」で入れます（「名古屋市」は省略可、「3丁目」は「三丁目」に読み替えます）。
`lat`・`lon` を渡すこともできます。

常駐させる場合は `systemd/kjishin.service` の `WorkingDirectory`・`ExecStart` のパスとポートを書き換えて使います。
`scripts/deploy_proxy.sh` は当社の公開用で、自分の環境では使いません。

PostGISもDockerも要らない。メッシュは矩形なので SQLite の R*Tree だけで 0.2ms。

## 正直に書いていること

- **予測**であって、実際にこの震度になると決まっているわけではない
- 地番参考図は名古屋市が「**求積および権利関係等の確認の根拠となるものではない**」と明記
- 令和8年1月1日時点。以降の分合筆は法務局へ
- 建築や地盤改良の判断には現地の地盤調査が要る

MIT License / EXBRIDGE, Inc.
