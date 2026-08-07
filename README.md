# 画像形式変換

iPhoneのHEIC・WebP・PNG・JPEG をまとめて相互変換するWebアプリ。

**公開URL:** https://choppermoon1623-tech.github.io/image-convert/

## 特徴

- **HEIC対応** — iPhoneの写真をJPEGに変換。Windowsでも開けるようになります
- **まとめて処理** — ドラッグ＆ドロップで複数枚、ZIPで一括保存
- **長辺の上限指定** — 2000/1600/1200/800px に縮小して軽量化
- **画質スライダー** — JPEG・WebPの圧縮率を調整（既定88）
- **端末内で完結** — 画像はどこにも送信されません。**Exif（位置情報を含む）も変換時に消えます**

## 入出力

| | 対応 |
|---|---|
| 読み込み | HEIC / HEIF / JPEG / PNG / WebP / GIF / BMP / AVIF |
| 書き出し | JPEG / PNG / WebP |

※ WebP書き出しに未対応のブラウザでは、そのボタンが自動的に無効になります。

## 技術メモ

- デコードはまず `createImageBitmap` に任せ、失敗した場合のみ heic2any にフォールバックします
  （SafariはHEICを標準で読めるため、その環境では重いデコードを回避できます）
- HEIC判定は拡張子・MIMEに加えて `ftyp` ボックスのブランドも確認します
- ライブラリ（heic2any / JSZip）は `vendor/` に同梱。CDNに依存しません

[孫の手](https://choppermoon1623-tech.github.io/magonote/) の道具のひとつです。
