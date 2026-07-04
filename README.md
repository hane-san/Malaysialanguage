# Bahasa Jalan-Jalan 120

マレー語を聴いて、読んで、マレーシア文化を味わう120課のPWA教材です。

## ファイル

- `index.html`：アプリ本体
- `manifest.webmanifest`：PWA設定
- `service-worker.js`：オフラインキャッシュ用
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png`：アプリアイコン

## GitHub Pagesで使う場合

このzipを展開して、リポジトリのルートにそのままアップロードしてください。GitHub Pagesを有効化すると、HTTPS上でPWAとしてインストールできます。

ローカルでHTMLを直接開いた場合、教材本体は使えますが、PWAのインストールやservice workerのオフラインキャッシュは動作しません。

## 音声について

音声は端末のWeb Speech APIを使います。端末にマレー語音声がない場合は、近い音声を選ぶか、音声設定から別の声を試してください。
