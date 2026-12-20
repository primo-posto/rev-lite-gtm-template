# REV Lite — Google Tag Manager template

Google タグマネージャー（GTM）から、REV Lite（リアルタイム・メールアドレスチェックの無料版）を設置するためのタグテンプレートです。提供：株式会社プリモポスト（メールクリーニングの窓口）。

English follows Japanese.

## できること

フォームのメールアドレス欄を、入力中・送信前にその場でチェックします。

- 形式の誤り（「@」の抜けや余分、使えない文字。全角は自動で半角に直します）
- ドメインの打ち間違い（例：gmial.com →「gmail.com ですか？」と候補を表示、1クリックで修正）
- 使い捨てメールアドレスのブロック
- メールを受け取れないドメイン（MX レコードなし、パーキングドメイン）

## 必要なもの

REV Lite の利用キー（`rl_` で始まる27文字）。1年間無料・カード登録不要で、こちらから申し込めます：
https://primoposto.co.jp/service/realtime-email-cleaning/

## 設置の手順

1. GTM の「テンプレート」→「タグテンプレート」→「ギャラリーを検索」で「REV Lite」を探して追加します。
2. 「タグ」→「新規」→ タグの種類に「REV Lite - Real-time Email Validation」を選びます。
3. 「利用キー」に発行メールの利用キーを入れます。
4. トリガーは「All Pages（すべてのページ）」、またはフォームのあるページだけにします。
5. プレビューでフォームのページを開き、メールアドレス欄に `taro@gmial.com` と入れて、候補が出ることを確かめてから公開します。

| 項目 | 内容 |
|---|---|
| 利用キー | 必須。発行メールに書かれた `rl_` で始まるキー |
| 誤りがあるとき | 「送信を止める」（既定）か「注意だけ表示する」 |
| 表示言語 | ページの言語に合わせる（既定）／日本語／英語 |
| チェックする入力欄 | 任意。空欄なら `type="email"` の欄と、name に「mail」「メール」を含む欄 |

注：WordPress プラグイン「REV Lite」と、このテンプレートは同じサイトで同時に使わないでください。どちらか一方で十分です。

## 送る情報

ブラウザから REV Lite のサービス（rev.primoposto.jp）に送るのは、メールアドレスの「@」より後ろ（ドメイン）、利用キー、フォームのあるページのパスだけです。メールアドレス全体は送りません。

このテンプレートが GTM で使う権限：

- スクリプトの読み込み：`https://rev.primoposto.jp/v1/rev-lite.js` のみ
- グローバル変数：`REV_LITE_CONFIG`（設定を渡すため）
- コンソールへの記録：デバッグ時のみ

## お問い合わせ

不具合はこのリポジトリの Issues へ。サービスについては https://primoposto.co.jp/contact/ へ。

---

## English

A Google Tag Manager tag template that installs REV Lite, the free edition of REV (Real-time Email Validation) by Primo Posto Co., Ltd. (Mail Cleaning Window, Japan).

**What it does** — checks the email fields of your forms while visitors type, before the form is sent: syntax errors, domain typos (e.g. "gmial.com" → suggests "gmail.com"), disposable addresses, and domains that cannot receive email.

**You need** a REV Lite usage key (27 characters starting with `rl_`), free for one year: https://primoposto.co.jp/service/realtime-email-cleaning/

**Setup** — add the template from the Community Template Gallery, create a new tag of type "REV Lite - Real-time Email Validation", enter your usage key, and fire it on All Pages (or only on pages with forms). Test in Preview by typing `taro@gmial.com` into an email field.

**Data sent** — only the domain part of the address (after "@"), your usage key and the path of the page are sent to rev.primoposto.jp. The full email address is never sent.

**Permissions** — injects only `https://rev.primoposto.jp/v1/rev-lite.js`; reads and writes the global `REV_LITE_CONFIG`; logs to the console in debug mode only.

Do not use this template together with the REV Lite WordPress plugin on the same site.

Report issues in this repository's Issues.

## License

Apache License 2.0. See [LICENSE](LICENSE).
