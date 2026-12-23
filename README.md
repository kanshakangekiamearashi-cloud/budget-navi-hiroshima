# まるっと予算ナビ＠広島市

広島市の令和8年度一般会計当初予算（7,940.1億円）が「どこから入り、何に使われるか」を、お金の流れ（サンキー図）・前年度との違い・主要事業一覧・市民税シミュレーター・近隣／政令指定都市との決算比較・基金と財政指標で見られる**非公式**ページです。

- 運営: まつき（有志の公開。広島市の公式サイトではありません。原著作者や特定の政党・会派の公認プロジェクトでもありません）
- 数字は当初予算（年度はじめの計画）であり、補正予算や決算とは異なります。出典はサイト内の「説明と出典」と `site.config.json` の `sources` に記載しています。
- 主要事業一覧は、広島市「令和8年度当初予算主要事業」（資料3）の一般会計分175件の抜粋です（総額の約26%）。全事業の一覧ではありません。
- 補助金一覧・事業別決算比較・議会での言及は、現時点では掲載していません。

## 出典（主なもの）

- 広島市 令和8年度当初予算: https://www.city.hiroshima.lg.jp/shisei/zaisei/1003079/1043845/1047851.html
- 広島市 歳入歳出予算事項別明細書等: https://www.city.hiroshima.lg.jp/shisei/zaisei/1003079/1043845/1047932.html
- 総務省 市町村別決算状況調・類似団体別市町村財政指数表: https://www.soumu.go.jp/iken/jokyo_chousa_shiryo.html
- 比較先の選定理由: [docs/hikaku.md](docs/hikaku.md)

## 開発・更新

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install openpyxl pdfplumber
python3 tools/build_compare.py   # 総務省データから比較データを生成
python3 tools/build_choki.py     # 長期推移データを生成
python3 tools/build_site.py      # 設定とデータを index.html に反映
python3 tools/check.py           # 検算
python3 tools/check.py --release # 公開前検算
python3 -m http.server 8000      # ローカル表示確認
```

## ライセンス・帰属

- 本サイトは、山田ゆうじ氏の [まるっと予算ナビ@小諸（thunder-19900512/komoro-budget）](https://github.com/thunder-19900512/komoro-budget) を汎用化した [local-budget-navi](https://github.com/bakumon-mirai/local-budget-navi) を fork して作成しています。`index.html` と `tools/` は MIT License（Copyright (c) 2026 Yuji Yamada）です。詳細は `LICENSE` と `NOTICE` を参照してください。
- `data/` は広島市の公開資料と総務省の公開統計をもとに作成したもので、MIT License の対象ではありません。利用時は各出典元の利用条件に従ってください。
- 数字の誤りを見つけた場合は [Issues](https://github.com/kanshakangekiamearashi-cloud/budget-navi-hiroshima/issues) でお知らせください。
