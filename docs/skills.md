# Skill カタログ

`ios-dev` が独自に作る Skill と、公式機能や既存のプラグインに任せる範囲を定める。公式機能ごとの権限と承認の扱いは [セキュリティと権限](security.md#公式機能との整合) に記載する。判断の背景と代替案は [ADR 0004](adr/0004-official-first-and-rules-driven.md) に記録する。

独自 Skill の数を増やすことは目的としない。公式機能で足りない iOS 固有の手順だけを Skill にする。どの Skill もまだ実装していない。

## 開発の流れと分担

| 作業 | 主に使うもの | `ios-dev` が補うもの |
| --- | --- | --- |
| 開発環境の準備 | `/doctor`（Claude Code の設定） | `setup-environment`（Xcode、iOS ランタイム、署名、GitHub CLI） |
| 新規アプリの作成 | 相当する公式機能は見つかっていない | `create-app` |
| 設計・計画 | `/plan`、または Superpowers | Rules |
| 機能開発・不具合修正 | Claude Code の標準機能、または Superpowers | Rules（完了条件、テストの方針など） |
| ビルド・テスト | アプリのコマンド | `create-app` が生成時に用意する |
| Simulator での確認 | `/run`、`/verify`、デスクトップアプリの Simulator 機能 | アプリに置く起動・検証の手順 |
| 実機での確認 | Apple の `xcode` プラグイン（未検証） | 足りない場合だけ `run-device` |
| レビュー | `/code-review`、`/security-review` | Rules、`REVIEW.md` |
| PR の作成 | Claude Code の標準機能 | Rules（PR の規約）、アプリの PR テンプレート |
| Rules の導入・更新 | 相当する公式機能はない | 必要になったら `sync-rules` |

## 独自 Skill

| Skill | 状態 | 独自に作る理由 |
| --- | --- | --- |
| `setup-environment` | STEP 07 で作る | `/doctor` は Claude Code の設定だけを診断し、Xcode などの開発環境を対象にしない |
| `create-app` | STEP 08 で作る | 標準構成の iOS アプリを生成する公式機能が見つからない |
| `run-device` | 条件付き。STEP 11 で判断する | Apple の `xcode` プラグインで実機の操作を完了できない場合だけ必要になる |
| `sync-rules`（仮称） | 条件付き。既存のアプリに Rules を導入または更新する必要が生じたとき | 同意を得て差分を反映する公式機能がない |

### 共通の方針

- いずれも利用者が起動したときだけ動かす（`disable-model-invocation: true`）。環境、リポジトリ、実機の状態を変えるため。
- 診断、生成、差分の計算のような定型処理は Script に置く。Skill は、結果の解釈、利用者への確認、完了の判断を受け持つ。
- 最初に [適用範囲](architecture.md#適用範囲) を確認する。
- 何かを変更する前に、内容を示して [承認](security.md#承認) を得る。Skill を起動したことを、操作の承認とはみなさない。
- `allowed-tools` には、使う Script のうち読み取りだけのものを書く。`Read` は、Reference を読む Skill だけに書く。確認や禁止の対象とする操作は書かない（[Script と Reference の権限](security.md#script-と-reference-の権限)）。
- 公式機能を呼び出すだけの Skill は作らない。

### `setup-environment`

| 項目 | 内容 |
| --- | --- |
| 責務 | iOS 開発に必要な環境を診断し、足りないものを整える |
| 入力 | なし |
| 出力 | 診断の結果（満たすもの、足りないもの、確認できないもの）と、対処の手順 |
| 確認する対象 | Xcode とコマンドラインツール、iOS ランタイム、署名の準備、GitHub CLI、Claude Code のバージョン |
| 動かせる場所 | 診断は、利用者が起動すれば場所を問わない。変更できる範囲は [適用範囲](architecture.md#適用範囲) に従う |
| 変更と同意 | 導入と設定の変更は、項目ごとに同意を得てから行う。Apple Account へのサインインなど、利用者本人の操作が必要なものは手順を案内する |
| 完了条件 | 必須の項目をすべて満たす。満たさない場合は、残りの項目と理由を示す |
| 扱わないもの | Claude Code の設定の診断（`/doctor`）、プラグインの無断の導入 |

### `create-app`

| 項目 | 内容 |
| --- | --- |
| 責務 | 標準構成の新規 iOS アプリを生成し、開発を始められる状態にする |
| 入力 | アプリ名、Bundle ID、作成場所。足りないものは利用者に確認する |
| 出力 | プラグインなしでビルド・テストできるアプリ。Rules、`REVIEW.md`、起動と検証の手順を含む |
| 変更と同意 | 作成場所と生成する内容を示し、同意を得てから生成する。内容には、アプリに置く権限の設定を含める。GitHub のリポジトリの作成と push は、別に同意を得る。初回の push の方法は [未確定](security.md#未確定事項) |
| 完了条件 | 生成したアプリのビルドとテストが、プラグインを使わずに成功する |
| 扱わないもの | 既存のアプリの変換、機能の実装 |

Rules の配置は [Rules](rules.md) に従う。起動と検証の手順を `/run-skill-generator` に作らせるか、生成用の資産に含めるかは、STEP 09 の検証の結果で決める。

### 条件付きの Skill

| Skill | 責務 | 変更と同意 |
| --- | --- | --- |
| `run-device` | 接続した iPhone にアプリを導入し、起動を確認する。ビルドと導入は Script、端末の選択と署名の問題への対処を Skill が受け持つ | 実機への導入は、対象の端末を示して同意を得てから行う |
| `sync-rules` | 配布元とアプリの Rules の差分を示し、選ばれたものだけを反映する | ルールごとに同意を得る。自動では上書きしない |

## 作らない Skill と Agent

| 当初の案 | 代わりに使うもの |
| --- | --- |
| `implement-feature` | `/plan` または Superpowers と、完了条件を定めた Rules |
| `fix-bug` | Claude Code の標準機能または Superpowers と、再現テストの方針を定めた Rules |
| `verify-ios` | アプリのビルド・テストのコマンドと、`/verify` |
| `prepare-pr` | Claude Code の標準の PR 作成と、PR の規約を定めた Rules |
| `review-pr`、レビュー用の Agent | `/code-review` と Rules、`REVIEW.md` |
| `run-simulator` | `/run`、デスクトップアプリの Simulator 機能、Apple の `xcode` プラグイン |

## 公式機能の評価

2026-12-13 に公式ドキュメントで確認した内容である。仕様は変わるため、関連する STEP の着手時に確認し直す。

### 標準機能と公式 Skill

提供元はいずれも Anthropic で、Claude Code に含まれる。

| 機能 | 責務 | 条件 | 入力 → 出力 | カスタマイズ | 副作用 |
| --- | --- | --- | --- | --- | --- |
| [`/code-review`](https://code.claude.com/docs/en/code-review-local) | 差分の不具合と規約違反の検出 | `REVIEW.md` への対応は 2.1.333 以降 | 差分、PR、ブランチ、パス → 指摘の一覧 | `CLAUDE.md`、Rules、`REVIEW.md` | 既定は報告だけ。`--fix` はコードを編集し、`--comment` は PR に投稿する |
| [`/security-review`](https://code.claude.com/docs/en/commands#all-commands) | 差分の脆弱性の検出 | `origin` が必要 | ブランチの差分 → 報告 | 公式ドキュメントに記載が見つからない | 報告だけ |
| [`/simplify`](https://code.claude.com/docs/en/commands#all-commands) | 重複や複雑さの整理。不具合は探さない | — | 差分、PR、パス → 修正 | 対象の指定 | コードを編集する |
| [`/run`・`/verify`](https://code.claude.com/docs/en/skills#run-and-verify-your-app) | アプリを起動し、変更の動作を確かめる | — | アプリ → 確認の結果 | アプリの `.claude/skills/` に置いた手順 | `/verify` は、手順をアプリに書き込むことがある |
| [`/run-skill-generator`](https://code.claude.com/docs/en/skills#run-and-verify-your-app) | `/run` と `/verify` のための起動手順の記録 | — | アプリ → `.claude/skills/run-<name>/` | 生成された Skill を編集する | アプリにファイルを加える |
| [`/ship`](https://code.claude.com/docs/en/ship-command) | commit から PR の監視までの一括処理 | CLI 2.1.330 以降、GitHub CLI 2.63 以降 | 変更 → PR と、その後の修正 | 引数 | commit、push、PR の作成、修正の push。`/ship` 自身の commit、push、PR の作成には、確認を求める権限ルールと `PreToolUse` Hook が働かない |
| [`/steward`](https://code.claude.com/docs/en/ship-command) | 既存の PR の監視と修正 | `/ship` と同じ | PR → 修正、レビューへの返信 | アプリの `.claude/skills/steward/SKILL.md` | 修正の push、コメントの投稿。`git push` への `ask` は、2.1.333 以降で働く |
| [`/doctor`](https://code.claude.com/docs/en/skills#check-your-setup-with-/doctor) | Claude Code の設定の診断 | `prompt-audit` は 2.1.283 以降 | 設定 → 診断と修正案 | — | 確認を得てから修正する |
| [`/plan`](https://code.claude.com/docs/en/commands#all-commands) | 実装前の計画 | — | 依頼 → 計画 | — | 承認するまで編集しない |
| [`/init`](https://code.claude.com/docs/en/commands#all-commands) | `CLAUDE.md` の作成 | — | リポジトリ → `CLAUDE.md` | 環境変数 | ファイルを作る |
| [`/eval-builder`](https://code.claude.com/docs/en/eval-builder) | 過去の不具合を使った `/code-review` の評価 | 2.1.346 以降、サブスクリプション。ベータ | 過去の PR → 検出率 | 評価に使う事例 | 使用量が大きい |
| [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) | プラグインの Skill が指示どおりに動くかの評価 | 2.1.269 以降 | 評価ケース → 判定の結果（JSON、HTML） | 評価ケース、判定の方法 | 使用量を消費する。サブスクリプションでは、既定で報告を claude.ai に送る |

| 機能 | 判断 | 理由と、`ios-dev` が補う範囲 |
| --- | --- | --- |
| `/code-review` | 採用 | レビューの中心とする。iOS 固有の観点は Rules で補う |
| `/security-review` | 補助として採用 | 脆弱性だけを対象とする。規約の検査は `/code-review` で行う |
| `/plan` | 採用 | そのまま使える |
| `/doctor` | 採用 | Xcode などの開発環境は対象外のため、`setup-environment` で補う |
| `/run`、`/verify`、`/run-skill-generator` | 採用候補 | 公式ドキュメントの例に iOS アプリはない。STEP 09 で確かめ、起動と検証の手順で補う |
| `/simplify` | 任意 | コードを編集するため、完了条件には含めない |
| `/init` | 任意 | 既存のアプリに `CLAUDE.md` がない場合に使える |
| `/ship`、`/steward` | 標準にしない | 承認の単位を通らずに push まで進む。利用者が自分で起動することは妨げない。無効にする方法は [公式機能との整合](security.md#公式機能との整合) に示す |
| `claude plugin eval` | 採用 | STEP 07 から手動で使う。Rules とレビューは評価できない。使い方は [Evals](testing.md#evals) に示す |
| `/eval-builder` | 後続 | 評価に使う不具合の事例がたまってから検討する |

PR を自動でレビューする [Code Review](https://code.claude.com/docs/en/code-review) は、Team と Enterprise のプランに限られるため対象外とする。

### プラグイン

いずれも Anthropic の公式 Marketplace（`claude-plugins-official`）に掲載されている。`ios-dev` の依存には加えず、導入するかどうかは利用者が決める。

| プラグイン | 提供元 | 責務 | 判断 |
| --- | --- | --- | --- |
| `xcode` | Apple | Xcode プロジェクトのビルド・実行・テスト、Preview、Simulator と実機の操作、Apple の文書の検索 | 最有力の候補。導入も検証もしていない。実機で実行できるかは、Apple の文書では確認できなかった。STEP 11 で確かめる |
| `swift-lsp` | Anthropic | Swift のコードの参照と診断 | 任意。Xcode プロジェクトでの精度は確かめていない |
| `superpowers` | 第三者（obra） | 設計、計画、TDD、デバッグの手法 | 任意。[連携の方針](architecture.md#superpowers-との関係) に従う |
| `feature-dev` | Anthropic | 段階的な機能開発 | 任意。Superpowers と役割が重なる |
| `security-guidance` | Anthropic | 編集、応答の終了、commit のたびに行うセキュリティの検査 | 任意。問題を伝えるだけで操作は止めず、Web の脆弱性が中心。常に動き、使用量が増える |
| `commit-commands` | Anthropic | commit、push、PR の作成 | 標準にしない。一括で進む手順が承認の方針と合わない |
| `skill-creator` | Anthropic | Skill の作成と改善 | 任意。評価ケースの形式が `claude plugin eval` と異なるため、評価の正にはしない |
| `code-review`、`pr-review-toolkit` | Anthropic | PR のレビュー | 採用しない。標準の `/code-review` と重なる |

## 追加と廃止の基準

Skill を加えるときは、[コンポーネントの選択基準](architecture.md#コンポーネントの選択基準) に従い、独自に作る理由をこのカタログに書く。

次のいずれかに当てはまる Skill は、廃止を検討する。

- 公式機能や信頼できる既存のプラグインが、同じ目的を達成できるようになった。
- 手順の大部分が、別の機能を呼び出すだけになった。

## 未確定事項

| 事項 | STEP |
| --- | --- |
| `setup-environment` の必須の項目と、診断の方法 | 07 |
| アプリの生成方式と、`create-app` の入力の詳細 | 08 |
| iOS アプリでの `/run`・`/verify` の有効性と、起動・検証の手順の形式 | 09 |
| Apple の `xcode` プラグインの採否と、`run-device` の要否 | 11 |
| `sync-rules` の名前と、作る時期 | 既存のアプリへの導入や更新が必要になったとき |
