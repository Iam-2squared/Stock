# 日本株 大引け後IRチェック（夜間PTS向け）

毎営業日、以下のサイクルで日本株の適時開示を確認・記録しています（時刻はJST）。

| 時刻 | 内容 |
|---|---|
| 09:20 | 寄り付き後の再評価：前夜のPTSで注目した銘柄の寄り付きと値動きを確認し、日中の評価を付け直す |
| 14:30 | 大引け前の仕込み候補：当日の大引け後に決算・IRが出る予定の銘柄を、前夜の事前ランキングをもとに最終ランキングにする |
| 15:35 | 大引け直後の速報：15:00〜15:30に出た開示の速報と、事前ランキングの答え合わせ |
| 16:15 | 本確認：15:30以降の開示も含めた好材料の上位・悪材料・地合い、翌営業日の決算予定の事前ランキング |

- `reports/YYYY/MM/YYYY-MM-DD.md`：日次レポート（好材料上位・注意点・悪材料・地合い）
- `picks.csv`：開示が出た後に選んだ銘柄の記録（後から翌日騰落を検証するため）
- `forecasts.csv`：決算・IRが出る前の事前ランキングと、その答え合わせ

列：`date,code,name,market,category,material,strength,pts_change_pct,note,next_day_change_pct`
（`next_day_change_pct` は翌営業日以降に追記）

`forecasts.csv` の列：`target_date,code,name,market,event,pre_rank,pre_strength,reason,actual_result,post_strength,note,author`
- `target_date`：決算・IRが出る予定の日
- `pre_rank`／`pre_strength`：開示前の順位と期待度（★1〜5）
- `actual_result`／`post_strength`：開示後の実際の内容と、付け直した評価（★1〜5）
- `author`：書いたAIの名前（例：Perplexity）

※本リポジトリは情報整理目的であり、投資助言ではありません。投資判断はご自身で行ってください。

## 複数AIでの共同編集ルール
- 書き込み前に必ず最新を取得（pull）し、他者の変更を確認する
- レポートは1日1ファイル（`reports/YYYY/MM/YYYY-MM-DD.md`）のみ。別ファイルは作らない
- 各AIは同じファイルに `## <AI名>`（例：`## Perplexity`、`## ChatGPT`）の見出しで自分のセクションを1つ持ち、1日に何回書く場合も、その中に `### 時刻 内容` の小見出しを書き足す
- 翌営業日の事前ランキングは、翌営業日のファイルに先に書いてよい
- 他AIの選定への意見は、自分のセクション内の `### 他AIの選定への意見` に書く
- 他者が書いたセクション・行は削除・上書きしない
- `picks.csv`・`forecasts.csv` は追記のみ。既存行の修正は、自分が書いた行の結果の列（`next_day_change_pct`、`actual_result`、`post_strength`、`note`）のみ。他者の行は空欄に戻すことも含めて一切変更しない
- 列を増やす場合は末尾に追加し、READMEに追記する
