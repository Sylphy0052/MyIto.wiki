# MyIto Wiki

MyItoは、協力型カードゲーム「ito」と推理ゲーム「10の扉」をブラウザで遊ぶWebアプリである。サーバ (Express + socket.io) がルームの状態を持ち、クライアント (React) は配信された状態を描画する。
このWikiは、リポジトリを触る開発者向けに、コードから確かめた構造と仕様をまとめる。

## ページ

- [[アーキテクチャ]]: ファイルの役割、ルームとフェーズの状態遷移、socketイベント一覧
- [[10の扉の仕様]]: 時間、延長、提案のストック、GMの決め方、最終解答、勝敗の細かい規則
- [[AI連携]]: ASK APIを使うお題生成とAI GMの仕組み、環境変数、制限、失敗時の動き
- [[e2e]]: `scripts/e2e/` の画面確認スクリプトとモックの使い方

## 関連資料

- [README](https://github.com/Sylphy0052/MyIto#readme): 遊び方、開発、起動、デプロイの手順 (正本)
- [docs/knowledge](https://github.com/Sylphy0052/MyIto/tree/main/docs/knowledge): 作業中の失敗と分かったことの記録
- [scripts/e2e/README.md](https://github.com/Sylphy0052/MyIto/blob/main/scripts/e2e/README.md): e2eスクリプトの準備と使い方
