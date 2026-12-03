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
- `soccer-lineup-board/team-share/ja.html` (チームの共有ガイド / 日本語)
- `soccer-lineup-board/team-share/en.html` (Team Sharing Guide / English)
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
