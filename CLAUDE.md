# CLAUDE.md

このファイルは、Claude Codeがこのリポジトリで作業する際のガイダンスです。

## プロジェクト概要

Ken.T のポートフォリオサイト（GitHub Pages: https://tadaken3.github.io/apps ）。
`index.html` 1枚の構成で、ページ下部の `config` オブジェクトのデータから各セクション（Apps・Story・Output など）を描画している。

## 言語

コミット・PR・コメントはすべて日本語。

## PRの作成

- ベースブランチは `main`（`main` が GitHub Pages で公開される）
- クラウド環境では、ユーザーに確認せずにPRを作成してよい。確認してほしい点はPR本文の「確認してほしい点」に書く
- マージはユーザーが行う

## 見た目に関わる変更のPRには、スクリーンショットを載せる

ユーザーはマージ前にレイアウトを確認したいので、見た目が変わるPR（HTML・CSS・表示内容の変更）には、**パソコン表示とスマホ表示のスクリーンショット**を必ず載せる。

- **撮る範囲**: 変更したセクションやカード。ページ全体ではなく、変更点が分かる範囲を要素単位で撮る
- **サイズ**: パソコン表示は幅1440px、スマホ表示は幅390px（デバイスピクセル比2）
- **置き場所**: 画像は `pr-screenshots` ブランチの `<PR番号>/` に置く（`main` には画像を入れない）
- **載せ方**: PRのコメントに `https://raw.githubusercontent.com/tadaken3/apps/pr-screenshots/<PR番号>/<ファイル名>.png` で埋め込む
- 変更を追加でpushして見た目が変わったら、撮り直して新しいコメントで載せる
- YouTube・Google Fonts・Font Awesome など外部のものが撮影環境で読み込めない場合は、その旨をコメントに一言添える
- どうしても撮れなかった場合は、PR本文の「確認してほしい点」に理由を書く

### クラウド環境での撮り方の例

ブラウザがない環境では、npm の `@sparticuz/chromium`（Chromium本体を同梱）と `puppeteer-core` で撮れる。リポジトリの外の作業用フォルダに入れる（このリポジトリに `package.json` は追加しない）。

```bash
# リポジトリのルートでローカル配信
python3 -m http.server 8765 --bind 127.0.0.1 &

# 作業用フォルダ（リポジトリの外）で
npm i @sparticuz/chromium puppeteer-core
```

```js
// shot.mjs: node shot.mjs <出力フォルダ>
import chromium from '@sparticuz/chromium';
import puppeteer from 'puppeteer-core';
const browser = await puppeteer.launch({ args: chromium.args, executablePath: await chromium.executablePath(), headless: true });
const page = await browser.newPage();
for (const [name, width, height, scale] of [['pc', 1440, 900, 1], ['phone', 390, 844, 2]]) {
  await page.setViewport({ width, height, deviceScaleFactor: scale });
  await page.goto('http://127.0.0.1:8765/index.html', { waitUntil: 'domcontentloaded' });
  await new Promise(r => setTimeout(r, 5000)); // ローダーのアニメーションが終わるのを待つ
  const el = await page.$('.app-feature'); // 変更した要素のセレクタに変える
  await el.screenshot({ path: `${process.argv[2]}/${name}.png` });
}
await browser.close();
```
