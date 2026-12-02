# e2e

`scripts/e2e/` は、Playwright-core で複数クライアントを開き、画面と通信を確かめる手動用のスクリプト群である。CIには載せていない。準備 (`npm install`)、ブラウザの指定、使い方の表、注意は [scripts/e2e/README.md](https://github.com/Sylphy0052/MyIto/blob/main/scripts/e2e/README.md) が正本なので、ここでは用途と要点だけをまとめる。

画面確認スクリプトに共通の仕組み (モックの2本は除く。各スクリプトの冒頭を確かめた内容):

- 引数は `<base URL> <出力dir>`。サーバは先にこちらで起動しておく。
- 各項目を `PASS` / `FAIL` として標準出力に出し、画面を出力dirへ撮る。撮影したスクリーンショットはrepoに置かない。例外は、アプリ内の遊び方に載せる画像 (`client/public/howto/*.webp`)。配信物なので置く。
- Chromeの場所 (`executablePath`) と `--no-sandbox` はスクリプトに直書きされている。

## スクリプトの用途

| スクリプト | 用途 | 起動するサーバの条件 |
|---|---|---|
| `scripts/e2e/lobby-check.mjs` | ホストとゲストの2クライアントで、AIのお題候補の表示、生成中表示、選択の反映を見る | 「AIで○案生成」ボタンを押すため、ASKの設定が必要 (モックでも本物でもよい) |
| `scripts/e2e/doors-check.mjs` | 10の扉を3クライアントで通す。GMランダムの次のGM表示と引き直し、GM指名での答えの漏えい、承認、残り回数、結果画面。第3引数 `reduced` でreduced-motion | 特になし |
| `scripts/e2e/doors5-check.mjs` | GM指名の10の扉を5クライアント (GM 1 + 回答者 4) で通す。質問3回・嘘1回・テーマ自由入力で、並行提案、全員OKの承認、取り消し、Yes・嘘・不正解・却下・おしい、GMの訂正、延長の依頼などを見る | 特になし |
| `scripts/e2e/doors-time-check.mjs` | 10の扉の制限時間を3クライアントで通す。答えの確定から数える、時間切れで承認待ちが取り消され新規提案が断られる、「時間 +1分」で質問へ戻る、最終解答の判定待ちの間は止まる、最終解答の段階で残りが0なら負け | `DOORS_MINUTE_MS=6000` (1分を6秒に縮める) |
| `scripts/e2e/ito-time-check.mjs` | itoの制限時間を通す。ゲストにも残り時間が出てゲストは選べない、時間切れで未配置のカードが右端へ置かれて自動でめくる、切断者は自動配置されない、締切前のオープンは時間切れにならない、制限なしは待ち続ける、設定の不正値を無視する | `DOORS_MINUTE_MS=6000` (1分を6秒に縮める) |
| `scripts/e2e/doors-turn-check.mjs` | 10の扉の1手番の制限時間を3クライアントで通す。確定から数える、GMへ届くと止まる、取り消すと残りから再開、回答で満タンから数え直す、時間切れで回数を使う、回数を使い切ると最終解答へ進み手番は出ない | `DOORS_TURN_UNIT_MS=2000` (10秒を2秒に縮める) |
| `scripts/e2e/ai-gm-check.mjs` | AI GMを1クライアントで通す。答えの非公開、質問への回答、失敗の通知・順番待ち・取り消し・再試行、解答3種、結果画面、スマホ幅の横あふれ | `mock-ask-doors.mjs` に向ける |
| `scripts/e2e/ai-live-ui.mjs` | 本物のASKで、テーマごとにAI GMが決めた答えを画面から読んで一覧にする。質問を2つ送って返答を読み、ラウンドを中止して公開された答えを読む。テーマ省略時はスクリプトに書かれた8件とテーマ指定なし2件。合っているかは人が出力と画像で判断する | 本物のASK設定 |
| `scripts/e2e/entry-shot.mjs` | 入室前の画面のタイトルを幅違い (320/360/390/1280px) で撮り、はみ出しを調べる | 特になし |
| `scripts/e2e/howto-shots.mjs` | アプリ内の遊び方 (`client/src/HowTo*.tsx`) に載せる画面を、itoと10の扉それぞれ3クライアントで進めて撮り、ffmpeg (libwebp) でwebpへ変換する。引数は `<base URL> [出力dir]` で、出力先の既定は `client/public/howto`。他のスクリプトと違い、`PASS` / `FAIL` は出さない。撮り直したらUIやルールの変更と一緒に画像もcommitする。「概要と勝ち方」の図解 (`client/public/howto/*-diagram.webp`) は撮影ではなくCodexで作り、このスクリプトは作らず上書きもしない (作り直しは`scripts/e2e/README.md`の「遊び方の図解を作り直す」) | 特になし (クライアントをビルド済みで起動する) |
| `scripts/e2e/mock-ask.mjs` | ASK APIの簡易モック。1.5秒待ってから固定のお題5件を返す | (モック) |
| `scripts/e2e/mock-ask-doors.mjs` | 10の扉のAI GM用のASKモック | (モック) |

`DOORS_MINUTE_MS` と `DOORS_TURN_UNIT_MS` は `server/doors.ts` が読む環境変数で、時間の規則そのものは変えずに、待ち時間だけを縮める。規則は [[10の扉の仕様]] を参照。

## モックの使い方の要点

- サーバのASKの向き先を、モックのURLにする (`ASK_API_URL=http://localhost:<モックのポート>`)。`http` は `localhost` だけ許可される (`server/ai.ts`、[[AI連携]])。
- `ASK_API_KEY` と `ASK_PROJECT_ID` はダミーでよい。ただし `ASK_PROJECT_ID` は正の整数でないと設定が無効になる。
- モックのポートは、引数で指定する。省略時は47301。
- `mock-ask-doors.mjs` の動き:
  - リクエストのsystem prompt (`template`) の中身で、答えの決定・質問への回答・解答の判定を見分ける。プロンプトの該当部分を書き換えると、モックが見分けられなくなる。
  - 答えは「ペンギン」固定。事実メモも固定。
  - 質問に「失敗」を含むと、その質問の1回目だけHTTP 500を返す (再試行の確認用)。
  - 質問は、「わからない」を含めば `unknown`、「たぶん鳥」で `maybe-yes`、「たぶん違う」で `maybe-no`、「鳥」を含めば `yes`、それ以外は `no` (立ち絵の確認用)。
  - 解答は、「ペンギン」を含めば `correct`、ちょうど「鳥」なら `close`、それ以外は `wrong`。
  - どれにも当たらない呼出は、ロビーのお題生成とみなして候補を1件返す。
  - 答えがテーマに合うかは見られない。それを見るのは `ai-live-ui.mjs`。
- 応答までの待ちは約0.6秒 (`mock-ask-doors.mjs`)。

## 環境変数ファイルについて

`server/loadEnv.ts` は、起動時にカレントディレクトリの環境変数ファイルがあれば読む。既にプロセスにある環境変数は上書きしない。AIモードが有効かは、起動ログに `ASK API is not configured` が出ないことと、ロビーでAIがGMの選択肢が出ることで確かめる。
