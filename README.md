# tystudio-jp.github.io

TYStudio's product list. Published at https://tystudio-jp.github.io/ (Japanese) and https://tystudio-jp.github.io/en/ (English).

TYStudio の製品一覧のページです。日本語版は https://tystudio-jp.github.io/ 、英語版は https://tystudio-jp.github.io/en/ で公開しています。

## 載せている製品

| 製品 | 何をするものか | 無料版 | 紹介ページ |
|---|---|---|---|
| 営業日カレンダー（Eigyo Calendar） | 定休日・日本の祝日・臨時休業を月のカレンダーで見せる WordPress プラグイン | [WordPress.org](https://ja.wordpress.org/plugins/eigyo-calendar/) | [eigyo-calendar](https://tystudio-jp.github.io/eigyo-calendar/) |
| 営業メールガード（TYStudio Eigyo Guard） | Contact Form 7 に届く営業メールを見分けて振り分ける WordPress プラグイン | [WordPress.org](https://ja.wordpress.org/plugins/tystudio-eigyo-guard/) | [eigyo-guard](https://tystudio-jp.github.io/eigyo-guard/) |
| Kessai Guard | WooCommerce のカードテスト攻撃を、注文と決済の照会の前に止める WordPress プラグイン | [WordPress.org](https://ja.wordpress.org/plugins/tystudio-kessai-guard/) | [kessai-guard](https://tystudio-jp.github.io/kessai-guard/) |
| TY 消費税ナビ（TYStudio Japan Invoice & Consumption Tax for WooCommerce） | WooCommerce の明細ごとの消費税区分と税額を記録し、適格請求書など5種類の帳票、月次集計・監査、日本向けの購入手続きを加える WordPress プラグイン | [WordPress.org](https://ja.wordpress.org/plugins/tystudio-japanese-tax-and-store-records/) | [shohizei-navi](https://tystudio-jp.github.io/shohizei-navi/) |
| HospitaliTY Form | 確認画面、ふりがなの候補、問い合わせの保存がある、日本語サイト向けのお問い合わせフォームの WordPress プラグイン。Pro は返信の期限、見積書の PDF、受注の集計を加える | [WordPress.org](https://ja.wordpress.org/plugins/hospitality-form/) | [hospitality-form-pro](https://tystudio-jp.github.io/hospitality-form-pro/) |
| FoliTY | Microsoft Publisher の .pub ファイルを Publisher なしで開く Windows アプリ（すべて無料） | [ダウンロード](https://github.com/TYStudio-JP/FoliTY/releases/latest) | [FoliTY](https://tystudio-jp.github.io/FoliTY/ja/) |

## 中身

- `index.html` 日本語の入口ページ
- `en/index.html` 英語の入口ページ
- `404.html` 見つからないページ（入口へ戻るリンク）
- `robots.txt` `sitemap.xml` 検索エンジンへの案内（`sitemap.xml` には各製品の紹介ページも載せています）
- `llms.txt` AI 検索向けの要約（製品・価格の幅・条件・リンク）
- `google*.html` Google Search Console でサイトの持ち主を確かめるためのファイル（消すと確認が外れます）
- `img/` ページで使う画像。製品の画面写真は各紹介ページ（FoliTY は FoliTY の紹介ページ）のものを切り抜き・縮小して使っています
  - `hero-calendar.webp` `hero-calendar-m.webp` `hero-kessai.webp` `hero-mail.webp` ページ上部に重ねて見せる画面写真（`-m` はスマホ用の切り抜き）
  - `calendar-free.webp` `calendar-pro.webp` 営業日カレンダーの無料版と Pro の表示
  - `guard-mail.webp` `guard-mail-m.webp` 営業メールガードの印が付いて届いたメール（`-m` はスマホ用の切り抜き）
  - `kessai-attack.webp` `kessai-log-wide.webp` `kessai-log-reasons.webp` Kessai Guard のダッシュボードと活動ログ（`kessai-log-reasons.webp` はスマホ用の切り抜き）
  - `hero-kessai-en.webp` `kessai-attack-en.webp` `kessai-log-wide-en.webp` `kessai-log-reasons-en.webp` 上と同じ画面の英語版（英語のページで使う）
  - `tax-invoice.webp` `tax-invoice-m.webp` `tax-shipping.webp` `tax-shipping-m.webp` TY 消費税ナビの適格請求書（無料版）と送り状 CSV・ピッキング一覧（Pro）（`-m` はスマホ用の切り抜き）
  - `form-entries.webp` `form-entries-m.webp` `form-today.webp` `form-today-m.webp` HospitaliTY Form の受付内容（無料版）と「今日やること」（Pro）（`-m` はスマホ用の切り抜き）
  - `folity-app.webp` `folity-app-en.webp` FoliTY の画面（日本語版・英語版）
  - `icon-*.png` 製品のアイコン、`tystudio-mark.png` TYStudio のマーク、`og.png` SNS で共有したときの画像
- `.nojekyll` GitHub Pages で Jekyll を使わないための空のファイル

静的な HTML と CSS だけで、外部のフォント・スクリプト・解析は読み込みません。JavaScript は使っていません。`<head>` にある `application/ld+json` は、検索エンジンに製品とよくある質問を伝えるためのデータ（構造化データ）で、動くスクリプトではありません。

画面写真のお店・サイト・送信元・データはすべて架空のものです。

WordPress は WordPress Foundation の、WooCommerce は Automattic の商標です。Microsoft と Microsoft Publisher は Microsoft グループの商標です。弥生会計、freee 会計、マネーフォワード クラウド会計、B2 クラウド、e飛伝、ゆうプリR、クリックポストは、それぞれの会社の商標または登録商標です。
