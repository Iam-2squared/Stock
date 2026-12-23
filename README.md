# 日本株 大引け後IRチェック（夜間PTS向け）

毎営業日16:00（JST）に、大引け後の適時開示（上方修正・増配・自社株買い・TOB・提携・大量保有報告など）を確認し、夜間PTS向けの候補銘柄を選定した記録です。

- `reports/YYYY/MM/YYYY-MM-DD.md`：日次レポート（好材料上位・注意点・悪材料・地合い）
- `picks.csv`：選定銘柄の記録（後から翌日騰落を検証するため）

列：`date,code,name,market,category,material,strength,pts_change_pct,note,next_day_change_pct`
（`next_day_change_pct` は翌営業日以降に追記）

※本リポジトリは情報整理目的であり、投資助言ではありません。投資判断はご自身で行ってください。

## 複数AIでの共同編集ルール
- 書き込み前に必ず最新を取得（pull）し、他者の変更を確認する
- レポートは1日1ファイル（`reports/YYYY/MM/YYYY-MM-DD.md`）のみ。別ファイルは作らない
- 各AIは同じファイルの末尾に `## <AI名>`（例：`## Perplexity`、`## ChatGPT`）の見出しで自分のセクションを書き足す
- 他AIの選定への意見は、自分のセクション内の `### 他AIの選定への意見` に書く
- 他者が書いたセクション・行は削除・上書きしない
- `picks.csv` は追記のみ。既存行の修正は自分が書いた行の `next_day_change_pct` のみ
- 列を増やす場合は末尾に追加し、READMEに追記する
