# 月次振り返りテンプレート

ユーザーが「月次振り返りして」「今月の振り返り」「月1振り返り」「月2振り返り」「月3振り返り」を発した場合に使う。

---

## Step 1：対象月の判定

`user_anken_profile.md` から `ssid` と `start_date` を読み、今月が何ヶ月目かを判定する：

```python
from datetime import datetime, date, timedelta

start = datetime.strptime("{start_date}", '%Y-%m-%d').date()
today = date.today()
delta = (today - start).days

if delta < 30:   month_num = 1; month_label = "月1振り返り"
elif delta < 60: month_num = 2; month_label = "月2振り返り"
else:            month_num = 3; month_label = "月3振り返り"
```

ユーザーが明示的に月を指定した場合（「月1振り返りして」等）はその月を優先する。

---

## Step 2：データ収集

振り返りに必要な情報を集める。以下の順で確認：

1. `案件獲得/` 配下の週次振り返りファイル（`kpi_weekly_elite_*.md`）を Read して今月の KPI 集計
2. 今月の日次振り返り（スプシの月N日次シート）の概況
3. ユーザーに補足ヒアリング（数字で答えられるもの）

### ヒアリング項目

```
今月（月N）の振り返りをします。以下を教えてください：

【成果】
- 面談数（合計）：
- 提案書送付数：
- 受注件数・金額：
- 技術発信数（記事/GitHub/登壇）：

【定性的な振り返り】
- 達成できた理由（うまくいったこと）：
- 未達の原因・ボトルネック：
- 来月絞る課題（1〜2件）：

【自己評価】
- 今月の自己評価（1〜10）：
- 今月呼んだ Claude エージェント・スキル：
```

---

## Step 3：コーチFB生成

ユーザーの回答を受けてコーチとして以下を生成する：

- 今月の成果サマリー（数字込み）
- 達成できた理由の深掘り
- 未達ボトルネックの根本原因分析
- 来月に向けた最重要課題（1〜2件に絞る）
- 来月の期待値・モチベーションコメント

---

## Step 4：ローカル保存

`案件獲得/monthly_review_月N_YYYYMMDD.md` として保存。

```markdown
# 月N 月次振り返り：YYYY-MM-DD

## 成果サマリー
- 面談数：X件
- 提案数：X件
- 受注：X件（X万円）
- 技術発信：X本

## 達成できたこと
...

## 未達・ボトルネック
...

## 来月の課題（優先2件）
1. ...
2. ...

## 自己評価：X/10

## コーチFB
...
```

---

## Step 5：GAS書き込み（**curl 禁止・Python で POST**）

```python
import urllib.request, json

url = "{GAS_ENDPOINT}"  # SKILL.md の GAS_ENDPOINT を使う
payload = {
    "action": "set_reflection",
    "ssid": "{ssid}",
    "month_label": "{month_label}",   # 例: "月1振り返り"
    "成果": "{面談X件・提案X件・受注X件（X万円）・発信X本}",
    "達成理由": "{達成できた理由}",
    "未達原因": "{ボトルネック}",
    "来月課題": "{来月の最重要課題1〜2件}",
    "評価": {自己評価スコア},           # 数値（1〜10）
    "相談ログ": "{呼んだエージェント一覧}"
}
data = json.dumps(payload).encode()
req = urllib.request.Request(url, data=data, headers={"Content-Type": "application/json"})
resp = urllib.request.urlopen(req, timeout=15)
print(resp.read().decode())
```

- 成功（`ok: true`）→ 「月N振り返りをスプシに記録しました」と報告
- 失敗 → 「ローカルに保存しました」と報告（処理は続行）

---

## 注意事項

- `month_label` は必ず指定する（`"月1振り返り"` / `"月2振り返り"` / `"月3振り返り"`）
- `month_label` がない場合、GAS は全月の振り返り行を上書きしてしまう（バグ防止）
- 月次振り返りは週次チェックイン（`update_kpi`）とは別アクション
