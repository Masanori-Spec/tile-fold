# TileFold｜絵と衝突の両方を守るタイル共通化

[配布ZIPをダウンロード](./TileFold-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実検証比較PDF（配布ZIP内: `examples/proof.pdf`） · 候補レビュー（配布ZIP内: `examples/harbor/result/review.html`） · Godotプロジェクト（配布ZIP内: `examples/harbor/result/project.godot`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

タイルマップで同じ絵を回転・反転して共有しようとすると、実は見た目が同じでも衝突マスクが異なる場合があります。TileFoldは正方形の絵と単位セル衝突マスクを同時に8方向変換し、両者が元と一致する承認済み候補だけを選択。実際に必要なアトラス素片の種類数を最小化し、次に入力した変更費用を最小化します。

主例は11→3素片、費用9。回転絵が完全一致しても衝突が1セル違うGhostは別の原本のまま。SymFlipでも対称な絵だけで間違った衝突向きを選ばないことを確認。固定例は11→4、保留例は変換後シーンなし。

## 試す

1. ZIPを展開し、examples/proof.pdfとexamples/harbor/result/review.htmlを開く。
2. Godot 4.8でexamples/harbor/result/project.godotをインポート。planned.tscnは実TileSet/TileMapLayer、before.tscnは元、wrong-flags.tscnは検証専用の誤り対照（本番には使わない）。メインはplannedです。
3. 自分の小規模タイルをJSONから作るにはPython 3.10+（標準ライブラリ）とGodotを使います。

```sh
python tilefold.py examples/harbor/input.json my-tiles
godot --headless --path my-tiles --script "$PWD/build.gd" --audio-driver Dummy --quit-after 400 -- "$PWD/my-tiles/manifest.json" "$PWD/my-tiles/plan.json" "$PWD/my-tiles"
```

新規/空の出力先。計画はplan/manifest/review/project.godot。二段目で実TSCN生成。保留時はbefore.tscnだけ（plannedなし）。終了0=成立、3=保留、2=無効/規模対象外。

## 入力

- version:1、size 4〜16（正方形ピクセル/衝突マス共通）。
- paletteは大文字A-Zまたは"."から#RRGGBBAAへの辞書。同じ色の別記号なし。不透明または透明黒のみ。
- tilesは1〜16種、idとart行文字列、solid行文字列（0/1）。いずれもsize×size。
- cellsは1〜16配置、id、target、cell:[マップ座標x,y]、options（1〜8候補 {source,flag,cost}）。フラグ0〜7（bit0=横反転、bit1=縦反転、bit2=転置）、転置のあと反転。GodotのAlternative Tile IDはflag×4096。
- 固定するには元タイルのflag0の候補のみ。費用0〜1000整数。候補積が200万を超える場合は対象外。

既存TileSetの自動書換えではなく、入力から新しいシンプルなアトラスとマップを生成。単一の四角タイルサイズ、1物理レイヤー・全マスの矩形衝突のみ。斜め衝突、one-way、terrain、navigation、カスタム情報、アニメーション、様々な透過色、六角格子等は対象外。GUI描画は未検証ですが、Godotから読み戻したアトラス画素/フラグと実物理点問い合わせを照合しています。物理中心一致は境界衝突や移動挙動全般の保証ではありません。
