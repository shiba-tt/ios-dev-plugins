# ios-dev プラグインの枠（段階 1）Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** このリポジトリを Claude Code のマーケットプレース `ios-dev-plugins` にし、Skill を持たないプラグイン `ios-dev` 0.1.0 を手元で導入できる状態にする。

**Architecture:** リポジトリ直下の `.claude-plugin/marketplace.json` が棚を定義し、`plugins/ios-dev/.claude-plugin/plugin.json` を参照する。README に導入方法を書き、その手順どおりに手元で導入して確かめる。

**Tech Stack:** Claude Code プラグイン（JSON マニフェスト）、`claude plugin` CLI

**Spec:** `docs/adr/0001-consolidate-into-plugin.md`（進め方の段階 1）

## Global Constraints

- 棚の名前は `ios-dev-plugins`、プラグインの名前は `ios-dev`、バージョンは `0.1.0`、置き場所は `plugins/ios-dev/`。
- 段階 1 では Skill、Hook、Agent を入れない。
- 作者は GitHub のユーザー名 `shiba-tt` だけを書く。メールアドレス、Team ID、証明書の名義は書かない（リポジトリは Public）。
- 文書は日本語で書く。
- commit、push、PR 作成、ユーザー設定を変える導入は、利用者の承認を得てから行う。ステージはファイル名を指定する。

## Review Focus

1. バージョンを棚とプラグインの両方に書くと食い違う。バージョンは `plugin.json` だけに書く（Task 1 Step 4 で確認）。
2. 公開リポジトリのマニフェストに個人の連絡先が入る（Task 1 Step 4 で確認）。
3. `source` のパスが棚の位置から解決できず、validate は通っても導入で失敗する（Task 2 の導入で確認）。
4. README の導入コマンドと実際の名前が食い違う（Task 2 は README のコマンドをそのまま実行する）。
5. 手元のパスで登録した棚が、GitHub に公開した後も残り続ける（Task 2 の README に切り替え方法を書く）。

---

### Task 1: 棚とプラグインのマニフェスト

**Files:**
- Create: `.claude-plugin/marketplace.json`
- Create: `plugins/ios-dev/.claude-plugin/plugin.json`

**Interfaces:**
- Produces: 棚 `ios-dev-plugins` と、その中のプラグイン `ios-dev`。導入 ID は `ios-dev@ios-dev-plugins`。

- [ ] **Step 1: マニフェストがない状態で validate が失敗することを確かめる**

Run: `claude plugin validate --strict /Users/shiba-tt/workspace/ios-dev-plugins`
Expected: 0 以外で終了し、マニフェストが見つからない旨を表示する

- [ ] **Step 2: `.claude-plugin/marketplace.json` を作る**

値：`$schema` は `https://anthropic.com/claude-code/marketplace.schema.json`、`name` は `ios-dev-plugins`、`description` は `iOSアプリ開発用マーケットプレース`（既存 README の説明文）、`owner.name` は `shiba-tt`。`plugins` は 1 件で、`name` は `ios-dev`、`source` は `./plugins/ios-dev`、`description` は plugin.json と同じ文。`version` は書かない。

- [ ] **Step 3: `plugins/ios-dev/.claude-plugin/plugin.json` を作る**

値：`name` は `ios-dev`、`version` は `0.1.0`、`description` は `SwiftUI の iOS アプリを作成し、実機での確認まで進めるための手順`、`author.name` は `shiba-tt`、`repository` は `https://github.com/shiba-tt/ios-dev-plugins`。

- [ ] **Step 4: 棚とプラグインを検証する**

Run: `claude plugin validate --strict /Users/shiba-tt/workspace/ios-dev-plugins`
Expected: 終了コード 0

Run: `claude plugin validate --strict /Users/shiba-tt/workspace/ios-dev-plugins/plugins/ios-dev`
Expected: 終了コード 0。Skill がないことによる警告で失敗した場合は、内容を記録して利用者に報告し、マニフェストの誤りと区別する

Run: `python3 -I -c "import json; d=json.load(open('.claude-plugin/marketplace.json')); assert 'version' not in d['plugins'][0]; assert d['plugins'][0]['source']=='./plugins/ios-dev'"`
Expected: 出力なしで終了コード 0

Run: `grep -rn -i -E "email|@[a-z0-9.-]+\.[a-z]" .claude-plugin plugins`
Expected: 出力なし（`$schema` の URL は `@` を含まないので一致しない）

### Task 2: README と手元での導入

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: Task 1 の導入 ID `ios-dev@ios-dev-plugins`

- [ ] **Step 1: README を書く**

内容：1 行の説明（既存の `iOSアプリ開発用マーケットプレース`）、導入方法（GitHub から `claude plugin marketplace add shiba-tt/ios-dev-plugins` と `claude plugin install ios-dev@ios-dev-plugins`）、開発中に手元のフォルダから導入する方法（`claude plugin marketplace add <このリポジトリのパス>`）と、GitHub に切り替えるときは `claude plugin marketplace remove ios-dev-plugins` してから追加し直すこと、現状（Skill はまだなく、移行中であること）、`docs/adr/0001-consolidate-into-plugin.md` へのリンク。

- [ ] **Step 2: 導入の前に利用者の承認を得る**

`~/.claude/settings.json` に棚とプラグインが追加されることを伝え、承認を得る。承認がなければ Step 3〜4 を行わず、未確認として報告する。

- [ ] **Step 3: README の手元向けコマンドで導入する**

Run: `claude plugin marketplace add /Users/shiba-tt/workspace/ios-dev-plugins`
Expected: 棚 `ios-dev-plugins` が追加される

Run: `claude plugin install ios-dev@ios-dev-plugins`
Expected: 導入に成功する

- [ ] **Step 4: 導入された内容を確かめる**

Run: `claude plugin list`
Expected: `ios-dev@ios-dev-plugins` が有効な状態で表示される

Run: `claude plugin details ios-dev@ios-dev-plugins`
Expected: バージョン 0.1.0 で、Skill、Hook、Agent が 0 件

- [ ] **Step 5: commit、push、PR の内容を示し、承認後に実行する**

対象：`.claude-plugin/marketplace.json`、`plugins/ios-dev/.claude-plugin/plugin.json`、`README.md`、`docs/adr/0001-consolidate-into-plugin.md`、`docs/adr/README.md`、この計画。ブランチ `feat/ios-dev-plugin-skeleton` を `origin` に push し、`main` 向けの PR を作る。各コマンドは 1 回の Bash 呼び出しで 1 つずつ実行する。
