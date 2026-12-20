# SketNyar（スケットニャー）

機器を並べて、「この信号が入ったら、こう動く」を矢印で描く配置図のブラウザアプリです。打ち合わせの場で描きながら説明したり、自分で動きのイメージをつくったりするための、細かい仕様を詰める前の道具です。

- 使う: https://sketnyar.endowz1975.workers.dev/
- インストール不要。PC・タブレットのブラウザで動き、ホーム画面に追加すればオフラインでも使えます。

![SketNyar の編集画面](https://oreslab.endowz1975.workers.dev/img/sketnyar.png)

![SketNyar の等角図](https://oreslab.endowz1975.workers.dev/img/sketnyar-iso.png)

## できること

- **30種類以上の部品**：ロボット・コンベア・センサ・架台など。グループ化や、自分の部品づくりもできます。
- **矢印に「条件」と「動作」を書き込み**、番号順に並べて流れを説明します。
- **平面と等角図**：斜め上から見る等角図で、2段コンベアのように浮かせた配置も表せます。
- **印刷・PDF、SVG・PNG** で書き出せます。用紙（A4・A3）と表題欄つき。

## 作り方（開発者向け）

- ビルドは不要です。アプリ本体は `app/index.html` の1ファイル。
- 手元で確認: `py -m http.server 8080 --directory app` → http://localhost:8080/
- 公開（Cloudflare）: `npx wrangler deploy`（`app/` を配信）
- 中身を変えたら、`app/sw.js` の `VERSION` を上げてください（オフライン用の保存が入れ替わります）。

## ライセンス・クレジット

- コード: MIT License（`LICENSE`）
- 猫の画像: 転用・再配布はご遠慮ください。
- プログラムを書くのは、Anthropic 社の Claude 君に丸ごとぶん投げました。
