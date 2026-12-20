# 同一IDのExcelファイル統合アプリ

複数のExcelファイル（.xlsx / .xls）にある同じタブ名（ID）のシート（1行目＝項目名、2行目＝値）を、**1行＝1ID** の1つの集計表にまとめるアプリです。

- 公開URL: https://hardbk313-hash.github.io/excel-id-merger/

## データについて
- ファイルの読み込みから統合・出力まで、すべてブラウザ内（お使いの端末内）で処理します。データが外部に送信されることはありません。外部CDN・外部フォントも使用していません。
- 出力は .xlsx / .csv（UTF-8 BOM付き、Excelで文字化けしにくい形式）に対応しています。

## オフラインでの利用
- 公開URLを一度開くと、以降はインターネット接続がなくても利用できます（PWA対応。スマートフォンやタブレットでは「ホーム画面に追加」も可能です）。
- `excel-id-merger-offline.html` をPCに保存して、Chrome / Edge / Safari などで直接開けば、ネット接続なしでそのまま使えます。

## ファイル
`index.html`（公開URL用・PWA対応）, `excel-id-merger-offline.html`（単体で開けるオフライン版）, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `.nojekyll`
