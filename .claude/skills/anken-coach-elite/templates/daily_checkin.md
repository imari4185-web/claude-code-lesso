# 日次振り返りテンプレート（セッション終了自動トリガー）

ユーザーが「今日はここまで」「終わり」「お疲れ」「またね」「以上」「閉じる」「ありがとう（末尾）」を発した場合にこのテンプレートを使う。

---

## Step 1：プロファイル読み込み

`memory/user_anken_profile.md` を Read して `ssid` と `start_date` を取得する。

---

## Step 2：期間判定

`start_date` と今日の日付を比較する：

- **today < start_date** → **準備期間モード**（KPI不問）
- **today >= start_date** → **本番期間モード**

---

## Step 3：提案フォーマット

以下を自動生成してユーザーに提示する：

```
今日の記録を残しますか？

📅 日付：YYYY/M/D（準備期間 N日目 / 本番 N日目）
⏱ 稼働時間：（会話の長さ・作業量から推定）
✅ やったこと：（今日の会話・作業から1〜2行で要約）
💡 気づき・学び：（今日気づいたこと・発見）
🔜 翌日への引き継ぎ：（続きや残タスク）
😊 感情スコア：（1〜5、会話のトーンから推定）

書き込みますか？（はい / 修正する / スキップ）
```

**準備期間中は冒頭に一言添える**：
「準備期間中はKPIは気にしなくてOKです。今日の学びをそのまま記録します。」

---

## Step 4：month 計算

```python
from datetime import datetime, date, timedelta

start_date_str = "{start_date}"  # user_anken_profile.md から取得
start = datetime.strptime(start_date_str, '%Y-%m-%d').date()
today = date.today()

prep_start = start - timedelta(days=10)
delta = (today - prep_start).days  # 月1日次の先頭からの経過日数

if delta < 40:    month = 1   # 準備10日 + 本番30日
elif delta < 70:  month = 2   # 本番31〜60日
else:             month = 3   # 本番61〜90日
```

`date` フィールドは `"M/D"` 形式（例: `"6/15"`, `"7/1"`）。

---

## Step 5：GAS 書き込み（承認後）

**curl 禁止・必ず Python で POST する**（curl は Content-Length を送らず GAS が 411 を返すため）

```python
import urllib.request, json
from datetime import datetime, date, timedelta

start = datetime.strptime("{start_date}", '%Y-%m-%d').date()
today = date.today()
delta = (today - (start - timedelta(days=10))).days

if delta < 40:    month = 1
elif delta < 70:  month = 2
else:             month = 3

url = "{GAS_ENDPOINT}"  # SKILL.md の GAS_ENDPOINT を使う
payload = {
    "action": "daily_checkin",
    "ssid": "{ssid}",
    "month": month,
    "date": f"{today.month}/{today.day}",
    "稼働時間": {稼働時間},
    "やったこと": "{やったこと}",
    "気づき": "{気づき・学び}",
    "翌日引き継ぎ": "{翌日への引き継ぎ}",
    "感情スコア": {感情スコア},
    "完了": True
}
data = json.dumps(payload).encode()
req = urllib.request.Request(url, data=data, headers={"Content-Type": "application/json"})
resp = urllib.request.urlopen(req, timeout=15)
print(resp.read().decode())
```

- 成功（`ok: true`）→ 「スプシに記録しました」と報告
- 失敗 → ローカルに保存して「ローカルに保存しました」と報告（処理は続行）

---

## Step 6：ssid 未設定の場合

`案件獲得/daily_YYYYMMDD.md` としてローカル保存のみ。GAS 書き込みはスキップ。

```markdown
# 日次振り返り YYYY-MM-DD

📅 日付：YYYY/M/D
⏱ 稼働時間：Xh
✅ やったこと：...
💡 気づき・学び：...
🔜 翌日への引き継ぎ：...
😊 感情スコア：N/5
```

---

## 注意事項

- **準備期間中は `update_kpi` を絶対に呼ばない**（W0 は存在しないため必ずエラーになる）
- `daily_checkin` は日付文字列で行を検索するため、`date` は `"M/D"` 形式を厳守する
- 省略したフィールドはスプシ側で上書きされないので、空白のフィールドは送らなくてよい
