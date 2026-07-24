# 週次チェックインテンプレ（ELITE版）

ユーザーが「振り返りたい」「先週どうだった」「進捗確認」と言った時に親スキル（ELITE）が使う。

---

## 進め方

1. 前回の30day_plan、目標値、KPIシートを読む
2. ユーザーに週次KPI実績を聞く（ELITE版KPIで）
3. 達成／未達／詰まりを整理
4. 翌週の調整を提案
5. `案件獲得/kpi_weekly_elite_YYYYMMDD.md` に保存
6. `user_anken_profile.md` に `ssid` が設定されていれば、KPI を GAS に書き込む（**curl 禁止・Python で POST**）：
   ```python
   import urllib.request, json
   url = "{GAS_ENDPOINT}"  # SKILL.md の GAS_ENDPOINT を使う
   payload = {
     "action": "update_kpi",
     "ssid": "{ssid}",
     "week_label": "{今週の週番号（W1〜W8）}",
     "接触数": X,
     "面談打診": X,
     "面談成立": X,
     "提案書": X,
     "受注": X
   }
   data = json.dumps(payload).encode()
   req = urllib.request.Request(url, data=data, headers={"Content-Type": "application/json"})
   resp = urllib.request.urlopen(req, timeout=15)
   print(resp.read().decode())
   ```
   成功時（`ok: true`）のみ「KPIをスプシに記録しました」と報告。失敗時はスキップ。

7. **成果ふりかえりウィザード起動**（`modules/weekly-value-wizard.md`）：
   KPI 記録後、自動で以下を提案する：

   ```
   今週のAI活用成果も「成果ふりかえりシート」に記録しますか？

   A. マネタイズ報告（案件獲得額を数字化）
   B. 業務効率化報告（時短・コスト削減を数字化）
   C. スキップ
   ```

   A または B を選んだ場合は `modules/weekly-value-wizard.md` のフローを実行し、最後に `record_seika` を GAS POST する。

8. **コーチFB生成 → `weekly_fb` GAS POST**：
   週次振り返り全体のコーチFBを生成し、以下を GAS に POST する：
   ```python
   payload = {
     "action": "weekly_fb",
     "ssid": "{ssid}",
     "week_label": "{週番号}",
     "fb_text": "{コーチとしての振り返りコメント}",
     "action_items": "{来週の具体的アクション}",
     "next_focus": "{来週の最重要1件}",
     "score": {達成度スコア 1〜5},
     "status": "✅ FB済"
   }
   ```

---

## ヒアリング項目（ELITE版）

### 1. 数値実績

```
今週のELITE KPI実績を教えてください：

接点
- 既存人脈接触数：
- 技術発信数（GitHub/記事/投稿）：
- コミュニティ投稿・回答数：
- 紹介依頼数：

面談
- 技術面談数：
- アーキテクチャ提案数：
- PoC合意数：

実装・納品
- PoC実装中の案件数：
- 完了報告数：
- リマインドされた回数：

継続化
- 業務委託契約化数：
- 24時間以内継続提案数：

紹介・拡大
- 紹介発生数：
- クロスセル提案数：

収益
- 今週の確定受注額：
- 月間累計：
```

### 2. 達成・未達の振り返り

```
- 目標通り達成できたものは？
- 達成できなかったものは？
- その理由は？（自分で分かっている範囲で）
```

### 3. 技術アセット進捗

```
- 今週、新しい技術アセット追加できた？（GitHub commit / 記事 / 登壇）
- 既存アセットの反応はあった？（GitHub star / 記事閲覧 / 引用）
```

### 4. 翌週の見通し

```
- 翌週の予定で動けない日は？
- 翌週特に注力したいことは？
- 助けが必要なことは？
```

---

## アウトプット形式

```markdown
# ELITE週次振り返り：YYYY-MM-DD〜YYYY-MM-DD

## 数値実績
| カテゴリ | 指標 | 目標 | 実績 | 達成率 |
|---|---|---|---|---|

## 達成できたこと
- ...

## 達成できなかったこと
- [指標]：[実績] — 原因：[原因]

## 詰まりポイント分析
- 行動量不足 → action-planner
- 技術発信が薄い → 親スキル直接（発信テーマ相談）
- 既存人脈起動できない → mindset-coach
- 技術面談取れない → tactics-researcher
- 単価提示で詰まる → elite-positioning
- 内製化反論で詰まる → objection-roleplay

## 技術アセット進捗
- 今週追加：
- 反応・効果：
- 次週予定：

## 翌週の調整提案
1. ...
2. ...
3. ...

## 翌週の最重要1件
[これだけは絶対やる]

## 次の一歩
（明日からの動き）
```

---

## 必ず聞くこと（ELITE特化）

- **数字を聞く**：感覚ではなく数字で
- **技術アセット進捗を必ず確認**：ELITE版の差別化要素
- **未達の原因を聞く**
- **詰まりを次のサポートにつなぐ**（elite-positioning など）
- **翌週の最重要1件を確定**
- **保存する**

---

## 翌週も同じ目標で良いか判断

- 3週連続で達成 → KPIを少し上げる
- 3週連続で未達 → KPIを下げる／詰まりの原因に対処
- 達成感がない／燃え尽き気味 → mindset-coach
- 技術発信が3週ゼロ → 技術発信の最小ハードル設計（mindset-coach）
