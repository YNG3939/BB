# MAKIスプレッド掲示板 GitHubテンプレート

Google Sheetsの公開CSVを読み込み、VRChat向けの `board.json` としてGitHub Pagesに公開するテンプレートです。

## 使い方

1. このリポジトリを自分のGitHubアカウントへ複製します。
2. 商品に同梱されている `MAKISheetBoard_SheetTemplate.xlsx` をGoogle Sheetsへインポートします。
3. Google Sheets上で、お知らせ内容を書き換えます。
4. Google Sheetsを「ウェブに公開」し、CSV URLをコピーします。
5. `config.json` の `sheet_csv_url` にCSV URLを貼ります。
6. GitHub Pagesを有効にします。
7. Actionsの「お知らせを同期して公開」を実行します。
8. 表示された `https://ユーザー名.github.io/リポジトリ名` をUnityの「公開掲示板URL」に貼ります。

この商品は最大8件まで表示します。`max_items` は8のまま変更しないでください。新しいお知らせを追加する時は、不要な古いお知らせをGoogle Sheetsから削除してください。

## 通信エラー時の動作

Google Sheetsの取得は1回30秒でタイムアウトし、最大3回まで自動再試行します。それでも一時的に取得できない場合は、直前に成功した `board.json` を維持して、GitHub Pagesを空の状態で上書きしません。初回同期やURL・共有設定の間違いはエラーとして表示されます。

`.github/workflows/keepalive.yml` が月1回活動記録を更新し、GitHub Actionsの定期実行が長期間の無活動で停止されるのを防ぎます。Actionsの書き込み権限が必要です。

## CSVの列

- `title`: お知らせタイトル
- `body`: 本文
- `date`: 日付や補足表示
- `color`: 色名。`青`, `ピンク`, `緑`, `黄`, `紫`, `オレンジ`, `グレー` が使えます。

上級者向けに、`#AFCBFF` のような `#RRGGBB` 形式も使えます。

## 更新履歴をスプレッドシートで管理する

切替時は、固定のお知らせを先にスプレッドシートへ移し、公開CSVで内容を確認してから `config.json` の `pinned_notices` を `[]` にします。移行前に固定設定だけを外すと、既存の履歴が掲示板から消えるため、順番を守ってください。

切替後は、更新履歴をシートの `title`・`body`・`date`・`color` 列で更新します。日々のお知らせ更新にGitHubファイルの編集は不要です。公開処理は既存のGitHub Actionsが担当します。

ワールド側では本文が900文字まで表示されます。長い履歴は「最新の更新」と「過去の更新履歴」などに分け、各本文を900文字以内にしてください。公開対象はシートの先頭8件です。
