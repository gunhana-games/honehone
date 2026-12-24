# ホネホネ

骨を落として、つなげる。頭・胴・手・足がそろえば、どの動物の骨でも完成。
完成すると、骨が立ち上がって箱から出ていく。あふれたら終わり。
最後に「あなたが組み立てた生き物」が、博物館の台の上に立つ。ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/honehone/**

## 遊び方

- 指（マウス）を左右に動かして、はなすと骨が落ちる。持っている間、骨はゆっくり回る（パソコンは ← → とスペースでも）。
- 持っている骨と箱の中で、**つながる端どうしが金色に光る**。光る所へ落として、ふれるとカチッと正しい角度ではまる（ヒントがあるぶん、はまる得点は0.8倍）。
- 落としたばかりの骨は、端と端がぶつかると、ちがう相手にもはまる（ばんそうこうが付く）。
- **頭1・胴1・手2・足2がそろうと完成**（6本）。どの動物の骨でもよい。ただし頭を手の所につなぐなど、部位がちがうつなぎ目は「まちがい」（ばんそうこう）で、完成に数えられない。
- **同じ動物でそろえると、完成の点が3倍**。混ぜて完成しても、点は等倍（×1）。骨は1本ごとのくじ引き（動物は完全にランダム）。組や順番はないが、出すぎた部位は出にくく、頭か胴が6本続けて出ないと出やすくなる。頭・胴は3連続しない（`CFG.luck`）。
- **色分け（あり／なし）**：動物ごとに骨の色が変わる（ヒト＝象牙、イヌ＝だいだい、トリ＝水色、ティラノ＝黄緑）。「なし」だと全部同じ色で、どの骨がどの動物か分からなくなるので、難しくなる。最初の画面と、遊んでいる間の下の帯で切り替えられる（`localStorage` に保存）。
- **見本**：色分け「あり」の時、左上のカードに、その動物の全身の骨格が出る。持っている骨の所だけ色がつき、動物の名前と部位も出る。「なし」の時は見本も名前も出ない（形だけで見分ける）。
- 骨の形の印（`scenes.js` の `shapes`）：`d`＝黒い穴、`v`＝見た目だけ（当たりなし）、`h`＝当たりだけ、`u`＝下にかさねる（羽根）、`o`＝上にかさねる（耳）、`w`＝白い物（牙・爪）。
- **飾る化石を選ぶ**：結果画面で、完成した物ぜんぶと、箱に残ったかたまり（3つまで）から1体を押して選べる。絵・名前・シェア文・保存する画像が、選んだ物に変わる。最初は、いちばんおかしい物が選ばれている。数が増えると小さくなり、横に送らなくても全部見える。
- **化石の名前**：図鑑の生き物のように続けて書くカタカナ（例：「トリアタマイヌモドキ」「トリアシアタマイヌモドキ」）。すぐ下の行に意味（「頭がトリの足になったイヌ」）、その下に足りない部分か手足の内わけ、上に標本番号（できた順）を出す。混ざった物は「モドキ」、ぜんぶ同じ動物の時だけ「ほんものの〜」。言葉は `scenes.js` の `WORDS`・`PARTS`・`KANA`、組み立ては `index.html` の `describe()`。
- **化石を流す**：終わると、完成した生き物（最大10体、おかしさの大きい順に選んで、できた順に並べる）が台に並んで横にすべり、約2〜4秒で結果の絵に変わる。タップでとばせる。
- **点**：骨がはまるたびに「10 × かたまりの骨の数 × 続けてはまった数 × 0.8」。完成は「1,000 ＋ 600 ×（何体目か）」で、全部同じ動物なら3倍（`CFG.score`）。
- 完成するたびに、骨が回る速さ・落ちるまでの時間が厳しくなり、あふれ線が少しずつ下がる（上限まで）。
- 「ピンセット」を押して骨をタップすると、そのかたまりのまちがいを全部はずして、さわった側を手にもどせる。落とした回数と完成でもどる。
- 骨が線をこえたまま約3秒たつと終わり。

## ファイル

- `index.html` … ゲーム本体（骨の絵は、`scenes.js` の形のデータからコードで描いている）
- `scenes.js` … 数値（はまる距離・回る速さ・点数など）と、生き物・骨の形、ことば
- `audio.js` … 効果音を埋めこんだもの（手では直さない）
- `font.js` … 使う文字だけを書体から取り出して埋めこんだもの（手では直さない）
- `assets/bgm.mp3` … BGM　／　`assets/*OFL.txt` … 書体のライセンス文（書体といっしょに置く決まり）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン（`tools/build_ogp.py` で、ゲームの絵から作る）
- `tools/` … 音・書体・画像を作り直す道具（**公開しない**）
- `素材_音/` … 効果音とBGMの元のファイル（**公開しない**）

## 着せかえと、月額メンバーのおまけ

- 入口は、最初の画面と結果画面の「着せかえ」。選んだ物は `localStorage` の `hh-wear`。合言葉の段は共通の `gunhana-support.js`（`window.ghMember.level()`）。期限が切れたら無料の物で表示し、選んだ物は覚えておく。
- **無料**：骨の色「いつもの・木・化石」、台「いつもの・森の切り株・発掘現場」、動物4種類（ヒト・イヌ・トリ・ティラノ）
- **おやつ（月550円）**：骨の色 6つ、台 5つ、結果の画像に「★ サポーター」の印
- **ごはん（月1,100円）**：動物 6種類（トリケラ・ゾウ・ウサギ・ワニ・キリン・カメ）。10種類から、箱に入れる4つを選ぶ。いつも4種類なので、そろいやすさは変わらない。
- 色は `scenes.js` の `SKINS`、台は `STANDS`（絵は `index.html` の `STAGE`）、模様は `TEX`。どの色でも、動物ごとの色のちがいを残す（色分けは遊びの手がかりなので）。

## 素材（すべて商用利用OK・作者名の表示は不要）

| 素材 | 作者 | ライセンス | 出どころ |
|---|---|---|---|
| 書体 Kaisei Decol（題・名札） | The Kaisei Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/kaiseidecol |
| 書体 Zen Maru Gothic（ふつうの文字） | The Zen Maru Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/zenmarugothic |
| 書体 Dela Gothic One（点数） | The Dela Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/delagothicone |
| BGM「A Wonderful Nightmare」（音量を下げ、96kbps の mp3 に変換） | SpiderDave | CC0 | https://opengameart.org/content/a-wonderful-nightmare |
| 正しくはまる音 ClipLoad2.wav | BMacZero | CC0 | https://freesound.org/s/94119/ |
| 木琴の1音 Xylophone - F#6 | sgossner | CC0 | https://freesound.org/s/374706/ |
| まちがってはまる音 BoneSnaping.mp3 | samueleunimancer | CC0 | https://freesound.org/s/578874/ |
| ピンセットでぬく音 Plop! | Breviceps | CC0 | https://freesound.org/s/447910/ |
| 完成で骨が鳴る音 Rattling Bones.wav | spookymodem | CC0 | https://freesound.org/s/202102/ |
| あふれてくずれる音 Falling Bones.wav | spookymodem | CC0 | https://freesound.org/s/202091/ |
| 骨が当たる音 wooden rods single strike.ogg | adharca | CC0 | https://freesound.org/s/275679/ |
| 骨が当たる音・あふれそうな時の音 wood block.wav | calaudio | CC0 | https://freesound.org/s/53403/ |
| 骨が当たる音 Woodblock-soft.wav | hollandm | CC0 | https://freesound.org/s/692828/ |

- ライセンスは 2026-12-15 に各ページで確認した（Freesound は試聴用 mp3 を使用。OpenGameArt はページの「CC0」の表示）。
- **作者名の表示が必要な素材（CC-BY など）は使っていない。** 書体だけ、ライセンス文（`assets/*OFL.txt`）をいっしょに置く決まりがある。作りかえた書体なので、名前は `HhDecol` / `HhMaru` / `HhDela` にしてある。
- `素材_音/` には、使わなかった候補（どれも CC0）も残っている。

## 作り直し方

- 画面に出る文字を足した時：`PYTHONIOENCODING=utf-8 python tools/build_font.py <3つの書体を置いたフォルダ> .` → `index.html` の `font.js?v=` を1つ増やす。
- 効果音を入れかえる時：`tools/build_audio.py` の表を直して `PYTHONIOENCODING=utf-8 python -I tools/build_audio.py .` → `audio.js?v=` を1つ増やす。
- `scenes.js` を直した時：`index.html` の `scenes.js?v=` を1つ増やす（スマホに古い数値が残らないように）。
- カード画像：`PYTHONIOENCODING=utf-8 python tools/build_ogp.py .`

## 確認用

- `?seed=123` を付けると、毎回同じ順で骨が出る。
- コンソールの `DBG`：`DBG.S`（状態）、`DBG.dropAt(x, 角度)`、`DBG.run(秒)`、`DBG.sim(回数, うまさ0〜1, ピンセットを使うか)`（ボットに通しで遊ばせて、手数・完成数を返す）。

## 気をつけていること

- X で流行った「都道府県を箱に落としてくっつける」ゲームの面白さ（知識が腕になる・物理で毎回ちがう・たまって苦しい → 片づく・完成が絵になる）を分解して、題材と決まりを変えたもの。名前・絵・音・決まりはどれも使っていない。ちがいは「まちがった相手にもはまる」「まちがいの姿が結果の絵になる」。
- 2026-12-15 に調べた時点で、「骨を落として詰めて、くっつく」形のゲームは見つからなかった。
