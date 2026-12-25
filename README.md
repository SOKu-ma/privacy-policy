# Privacy Policy Pages

This repository hosts public policy documents for released applications.

GitHub Pages publishes files from the repository root, so existing public HTML paths should remain stable.

## Public Pages

- `motiontag/privacy.html`
- `motiontag/terms.html`
- `batting-log/privacy.html`
- `batting-log/terms.html`
- `soccer-lineup-board/index.html` (app homepage / アプリ紹介)
- `soccer-lineup-board/privacy.html`
- `soccer-lineup-board/terms.html`
- `soccer-lineup-board/delete-account.html` (team sharing account deletion / チーム共有のアカウントの削除)
- `futsal-lineup-board/privacy.html`
- `futsal-lineup-board/terms.html`
- `soccer-referee/privacy.html`
- `soccer-referee/terms.html`
- `baseball-order.html`
- `baseball-order-terms.html`
- `comic-merge.html`
- `dartlog/index.html` (app homepage / アプリ紹介)
- `dartlog/privacy.html`
- `dartlog/terms.html`
- `dartlog/support.html`
- `kansen-album/privacy.html`
- `kansen-album/terms.html`
- `kansen-album/support.html`
- `bowling-note/privacy.html`
- `bowling-note/terms.html`
- `bowling-note/support.html`
- `volley-scoreboard/privacy.html`
- `volley-scoreboard/terms.html`
- `volley-scoreboard/support.html`
- `bukuma/privacy.html`
- `bukuma/terms.html`
- `bukuma/support.html`

## Ticket Stub Diary (観戦アルバム) URLs

- Privacy Policy: https://www.so-kuma.com/privacy-policy/kansen-album/privacy.html
- Terms of Use: https://www.so-kuma.com/privacy-policy/kansen-album/terms.html
- Support (App Store support URL): https://www.so-kuma.com/privacy-policy/kansen-album/support.html

## ボウリングノート（Bowling Note）URLs

- Privacy Policy: https://www.so-kuma.com/privacy-policy/bowling-note/privacy.html
- Terms of Use: https://www.so-kuma.com/privacy-policy/bowling-note/terms.html
- Support (App Store support URL): https://www.so-kuma.com/privacy-policy/bowling-note/support.html

日本国内向けのアプリのため、日本語のみで掲載する。利用状況は Firebase Analytics で集計する（Crashlytics は未導入）。送る情報を増やすときは、プライバシーポリシーの第4条を改定してから配布する。

## バレー得点板（Volleyball Scoreboard）URLs

- Privacy Policy: https://www.so-kuma.com/privacy-policy/volley-scoreboard/privacy.html
- Terms of Use: https://www.so-kuma.com/privacy-policy/volley-scoreboard/terms.html
- Support (App Store support URL): https://www.so-kuma.com/privacy-policy/volley-scoreboard/support.html

英日併記（`#en` / `#ja`）。アプリからは、端末の言語に合わせて `#ja` または `#en` を付けて開く。利用状況は Firebase Analytics、クラッシュ報告は Firebase Crashlytics で扱う。送る情報を増やすときは、プライバシーポリシーを改定してから配布する。

## ブクマ（Bukuma / Manage bookmark with images）URLs

- Privacy Policy: https://www.so-kuma.com/privacy-policy/bukuma/privacy.html
- Terms of Use: https://www.so-kuma.com/privacy-policy/bukuma/terms.html
- Support (App Store support URL): https://www.so-kuma.com/privacy-policy/bukuma/support.html

英日併記（`#en` / `#ja`）。バージョン3.0（Flutter版）以降が対象。課金は RevenueCat を使わず、ストア標準の購入だけ。利用状況は Firebase Analytics、クラッシュ報告は Firebase Crashlytics で扱い、ページのアドレス・題名・メモ・タブの名前・サムネイル画像は送らない。送る情報を増やすとき、広告を消す機能を入れるときは、プライバシーポリシーを改定してから配布する。2.x までの旧ページ（`privacy.so-kuma.com/?p=4`、旧お問い合わせフォーム、`help.so-kuma.com`）は、3.0 が行き渡ったらこのページへ寄せる。

## DartLog URLs

- App homepage: https://www.so-kuma.com/privacy-policy/dartlog/

- Privacy Policy: https://www.so-kuma.com/privacy-policy/dartlog/privacy.html
- Terms of Use: https://www.so-kuma.com/privacy-policy/dartlog/terms.html
- Support (App Store support URL): https://www.so-kuma.com/privacy-policy/dartlog/support.html

Configure these values in DartLog's release settings:

```json
{
  "PRIVACY_POLICY_URL": "https://www.so-kuma.com/privacy-policy/dartlog/privacy.html",
  "TERMS_URL": "https://www.so-kuma.com/privacy-policy/dartlog/terms.html"
}
```

## Support Form

Common app support form details are documented separately:

- [docs/support-form.md](docs/support-form.md)

Operational scripts for the support form live under:

- [scripts/support-form/](scripts/support-form/)
