# 問診QR（試験用）

スマホで問診に答えると QR コードが出る、サーバーを使わないページの試験用です。
**実際の受診には使わないでください。本物の個人情報は入れないでください。** 医療機関・通訳による確認前の内容です。

- `patient.html` … 問診票。答えはこのページの中だけで扱い、送信しません。
- `poster.html` … 問診票を開く QR コードを作るページ。

## 出典・ライセンス
- 質問と一部の訳：厚生労働省「外国人向け多言語説明資料」の問診票を加工して作成（公共データ利用規約 第1.0版）。国が作成したものではありません。
  https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/iryou/kokusai/setsumei-ml.html
- それ以外の訳は AI によるもので、未確認です。
- qrcode-generator 2.0.4 (c) 2009 Kazuhiko Arase, MIT License。"QR Code" は株式会社デンソーウェーブの登録商標です。
- 人の形の輪郭：Mikael Häggström「Female shadow template.svg」（パブリックドメイン）をもとに作成。
- 痛む場所の区切り：ミシガン・ボディマップ（PhenX Toolkit 171701）をもとに作成。
- 医療機関の名簿（病院 7,448件）：厚生労働省「医療情報ネット」オープンデータ 病院 施設票（2026年6月1日時点）と各地方厚生局「コード内容別医療機関一覧表」（2026年11月1日現在）を照合し、名前と住所が一致した病院だけにして作成（公共データ利用規約 第1.0版）。国・厚生局が作成したものではありません。
  https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/iryou/newpage_43373.html
