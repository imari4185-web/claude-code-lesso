# カルテ「成果ふりかえり」シート 設計＆作成手順

ELITE会員の個人カルテスプシに、週次成果（マネタイズ／業務効率化）を記録する専用シートを1枚足す。
既存の「チェックイン/週報履歴」やフォーム連携には一切触らない（独立シート）。

## シート設計

シート名: `成果ふりかえり`

1行目ヘッダー（マネタイズと業務効率化を分離）:

| 列 | 見出し | 内容 |
|---|---|---|
| A | 日付 | 記録日（yyyy/MM/dd） |
| B | 週 | 週ラベル（例: W1, W2） |
| C | 報告タイプ | マネタイズ / 業務効率化 |
| D | 確定受注額 | マネタイズ：実際に受注した金額（実績） |
| E | 案件獲得額(推定) | マネタイズ：売るならこの単価（elite-positioning推定。受注額とは別） |
| F | マネタイズ内容 | 案件名・成果の説明 |
| G | 外注代替価値 | 業務効率化：外注相場−AI活用コスト |
| H | 時短(h) | 業務効率化：短縮できた時間 |
| I | 時短価値(円) | 業務効率化：短縮時間×時給 |
| J | 効率化内容 | 何をAIで効率化したか |
| K | 今週の価値合計 | その週の合計（マネタイズ or 効率化） |
| L | ひとこと | メモ |

設計意図: **確定受注額(D)と案件獲得額・推定(E)を別列**にして二重計上を防ぐ（ウィザードと整合）。

## GAS 自動書き込み（record_seika）

**GAS_ENDPOINT に `record_seika` アクションを POST するだけ**でシートに自動追記される（シートが存在しない場合は自動作成）。

`weekly-value-wizard.md` の Step 2 が自動で POST する（curl 禁止・Python urllib 使用）。

## 手動作成スクリプト（GAS未連携のカルテ用）

カルテスプシを開き、`拡張機能 → Apps Script` にこの関数を貼り付けて `成果シートを作成` を1回実行する。
（このスクリプトはそのスプシ内でシートを1枚作るだけ。外部送信なし）

```javascript
function 成果シートを作成() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var name = '成果ふりかえり';
  var sh = ss.getSheetByName(name);
  if (sh) {
    SpreadsheetApp.getUi().alert('「' + name + '」は既にあります。');
    return;
  }
  sh = ss.insertSheet(name);
  var headers = ['日付','週','報告タイプ','確定受注額','案件獲得額(推定)','マネタイズ内容',
                 '外注代替価値','時短(h)','時短価値(円)','効率化内容','今週の価値合計','ひとこと'];
  sh.getRange(1, 1, 1, headers.length).setValues([headers])
    .setFontWeight('bold').setBackground('#EDD2E2');
  sh.setFrozenRows(1);
  sh.setColumnWidths(1, headers.length, 130);
}
```

## 全会員へのロールアウト

- `record_seika` POST でシートがない場合は GAS 側が自動作成する（`build_sheet` 実行済みカルテは不要）
- 旧カルテ（build_sheet 前）は上記スクリプトを手動実行して1行目ヘッダーを作成する
