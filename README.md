# 動詞の空間イメージ

ロシア語の動詞を「接頭辞の道筋 × 語根の動き方 × アスペクト」の動く図で学ぶ、日本語の学習ツールです。
静的なファイルだけで動くので、どの静的ホスティングにも置けます。

## ファイル
- `index.html` … ページ本体
- `data.js` … 動詞データ（約1,440語）
- `manifest.webmanifest`, `sw.js`, `icon-*.png` … スマホのホーム画面に追加・オフライン利用のため

## 公開のしかた（GitHub Pages）
1. GitHub で新しいリポジトリを作り、このフォルダの中身をすべてアップロードする
2. Settings → Pages → Branch を `main` / `(root)` にして保存
3. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で開ける

Netlify Drop（app.netlify.com/drop）にフォルダをドラッグするだけでも公開できます。

## 出典・ライセンス
- 活用形・分詞：pymorphy3（OpenCorpora 辞書、CC BY-SA）
- 語の頻度：wordfreq（CC BY-SA 4.0）
- 語の分解・像の割り当て・例文・解説は学習用にまとめたもので、誤りを含む可能性があります。
