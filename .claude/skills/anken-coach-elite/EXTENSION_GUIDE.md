# anken-coach-elite 拡張ガイド

ELITEプラン会員向けスキル。AIエージェント・スキル開発の技術力を案件に変換する伴走支援を行う。すでに技術がある人も、これから学んで稼ぐ人も対象。想定レンジ（月50〜200万など）は到達した人もいるという目安・事例であり、必達ではない。

## 構造おさらい

```
~/.claude/skills/anken-coach-elite/
├── SKILL.md                              # ELITE親スキル本体
├── EXTENSION_GUIDE.md                    # このファイル
├── references/                           # 通常版と共通の知識ベース（コピー）
├── agents/                               # ELITE版エージェント8つ
│   ├── target-designer.md                # 50-100万レンジで目標設計
│   ├── action-planner.md                 # 技術案件向け30日プラン
│   ├── mindset-coach.md                  # 技術者特有のマインドブロック
│   ├── tactics-researcher.md             # 技術コミュニティ・登壇場リサーチ
│   ├── meeting-roleplay.md               # 技術面談・CTOクラスとの議論
│   ├── objection-roleplay.md             # 内製化・精度保証・セキュリティ反論
│   ├── ai-positioning-coach.md           # AI推し戦略（ELITEは推し基本）
│   ├── elite-positioning.md              # ELITE固有：技術力→価格化戦略
│   └── diagnosis.md                      # ELITE版数値ベンチマークで診断
├── modules/                              # テンプレ生成3つ
│   ├── meeting-invite-writer.md          # 技術前面の打診文
│   ├── demo-script-writer.md             # 技術PoC設計
│   └── roadmap-report-writer.md          # ELITE版PDF生成
└── templates/                            # ELITE版ひな形3つ
    ├── intake_questions.md               # 技術スキル確認入り
    ├── 30day_plan_elite.md               # 技術案件向け30日
    ├── weekly_checkin.md                 # ELITE週次振り返り
    └── kpi_sheet.md                      # ELITE週次KPIシート
```

---

## 追加方法

通常版と同じ手順。雛形ファイルを参考にコピー＆書き換え、SKILL.md のルーティング表に追加。

### ELITE版で推奨される追加候補

| ファイル名 | 役割 | 雛形 |
|---|---|---|
| `agents/architecture-designer.md` | 提案前のアーキテクチャ設計支援 | elite-positioning.md |
| `agents/enterprise-decision-coach.md` | 法人意思決定者へのアプローチ判断 | mindset-coach.md |
| `agents/oss-strategy-coach.md` | OSSをマネタイズ導線にする戦略 | elite-positioning.md |
| `agents/speaker-coach.md` | 登壇・LT準備サポート | mindset-coach.md |
| `modules/sow-writer.md` | SOW（業務委託契約書）テンプレ生成（elite-positioning モード3を独立化） | meeting-invite-writer.md |
| `modules/poc-proposal-writer.md` | PoC提案書生成 | demo-script-writer.md |
| `modules/tech-blog-writer.md` | 技術記事構成生成 | demo-script-writer.md |
| `modules/lt-deck-outline-writer.md` | LT/登壇スライド構成生成 | demo-script-writer.md |
| `modules/architecture-diagram-writer.md` | アーキテクチャ図生成（Mermaid） | demo-script-writer.md |
| `modules/quote-elite-writer.md` | ELITE高単価向け見積生成 | meeting-invite-writer.md |

---

## 通常版（anken-coach）との関係

ELITE版は完全独立スキル。通常版を呼び出さない。
ただし、`references/` 配下の知識ベースは通常版からコピーして共有している（教材の原則は同じ）。

**重要（設計思想）**：ELITE会員を通常プランへ誘導する機能は持たない。技術知識の有無・目標金額・達成見込みのいずれを理由にしても切り替えを案内してはいけない。ELITEは「技術がこれからの人も学んで稼ぐ場」であり、目標値は目安・事例として扱う（SKILL.md「絶対ルール」参照）。会員が自分から通常プランへの変更を希望した場合のみ、事務局相談を案内する。

---

## ELITE版固有のチェックリスト

新機能を追加するとき、以下を必ず守る：

- [ ] 教材の数値・原則と矛盾しない（48時間以内デモ／週3件面談／24時間以内継続提案）
  - ※ELITE版では面談数は週1〜2件でも可、ただし密度上げる
- [ ] 「次の一歩を必ず置く」原則を守る
- [ ] **ELITE版の単価レンジ（30〜200万）で書く**
- [ ] **「業務委託」「PoC」「SOW」「エンタープライズ」の語彙を使う**
- [ ] **本業時給ベンチマークを意識**：副業時給を本業の2〜3倍に
- [ ] **技術者特有のマインドブロックに配慮**：「営業卑下」「インポスター症候群」「単価提示恐怖」
- [ ] **AI推しは基本前面**：通常版より積極的に
- [ ] **量より質**：面談数より、面談密度・PoC質を重視
- [ ] **PDF生成と整合**：roadmap-report-writer に反映させるべきか検討
- [ ] `SKILL.md` のルーティング表を更新

---

## ELITE版を別スキル化する候補（将来の構想）

機能が大きくなりすぎたら、ELITE版からさらに切り出す候補：

- `anken-elite-oss-strategy`：OSSマネタイズ専用
- `anken-elite-enterprise`：エンタープライズ案件・大型PoC専用
- `anken-elite-speaker`：登壇・カンファレンス専門家化

skill-creator スキルで作成し、anken-coach-elite から呼び出す。
