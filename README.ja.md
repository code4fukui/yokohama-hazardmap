Here is the translation of the provided README markdown chunk from English to Japanese:

# yokohama-hazardmap
The Japanese README is available here: [README.ja.md](README.ja.md)

このリポジトリには、日本の横浜市のオープンソースの災害ハザードマップアプリケーションが含まれています。

## 機能
- 地すべりと洪水の危険地域を示す多角形を表示する
- 異なるリスクタイプ間の切り替えを許可する
- 市内の避難所マーカーを表示する

## 要件
このプロジェクトではDeno を実行環境として使用しています。Deno バージョン1.14.0以降が必要です。

Japanese markdown chunk:
## 使用方法
アプリケーションをローカルで実行するには:

1. リポジトリをクローンする
2. Denoをインストールする: https://deno.land/
3. サーバースクリプトを実行する: `deno run --allow-net --allow-read serve.js`
4. ウェブブラウザで `http://localhost:8000` にアクセスする

## データ/API
このアプリケーションは、リポジトリに格納されている静的な GeoJSON データを使用して危険ポリゴンを表示しています。避難所の場所は JSON ファイルからロードされています。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
