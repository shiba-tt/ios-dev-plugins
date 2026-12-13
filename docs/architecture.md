# アーキテクチャ

プラグイン `ios-dev` の全体構成、コンポーネントの責務、依存関係、アプリリポジトリとの境界を定める。目的と基本方針は [ビジョンとスコープ](vision.md) を正とし、このドキュメントはその方針を構成に落とし込む。Rules の管理方法は [Rules](rules.md)、独自 Skill の範囲は [Skill カタログ](skills.md)、操作の権限と承認は [セキュリティと権限](security.md)、テストと CI は [テスト戦略と CI](testing.md) に記載する。判断の背景と代替案は [ADR 0003](adr/0003-plugin-component-architecture.md)、[ADR 0004](adr/0004-official-first-and-rules-driven.md)、[ADR 0005](adr/0005-security-and-permission-model.md)、[ADR 0006](adr/0006-testing-and-ci-strategy.md) に記録する。

このドキュメントは配置と責務の指針である。現在あるのはプラグインのマニフェストだけで、各コンポーネントは必要になった STEP で追加する。空のディレクトリは先に作らない。

## 全体構成

```mermaid
flowchart TB
    user(["利用者"])
    event(["Claude Code のイベント"])
    official["Claude Code の標準機能・<br/>公式 Skill・既存のプラグイン"]

    subgraph plugin["プラグイン ios-dev（実行時に書き換えない）"]
        skills["Skills<br/>公式機能で足りない手順"]
        agents["Agents<br/>独立した専門的判断（現時点ではなし）"]
        hooks["Hooks<br/>イベントに応じた自動処理"]
        rulesrc["Rules<br/>規約・品質基準の配布元"]
        refs["References<br/>知識・背景情報"]
        scripts["Scripts<br/>定型処理"]
        assets["Scaffolding Assets<br/>生成用の資産（暫定）"]
    end

    tools["外部ツール<br/>Xcode、GitHub など"]

    subgraph app["アプリリポジトリ（プラグインなしで成立する）"]
        source["ソース・設定"]
        apprules["Rules・REVIEW.md"]
        entry["ビルド・テストの入口"]
        appci["アプリの CI"]
    end

    user -->|依頼・起動| official
    user -->|起動| skills
    official -->|開発・検証・レビュー| app
    official -->|読み込み| apprules
    event -->|発火| hooks
    skills -->|委任| agents
    skills --> refs
    skills --> scripts
    skills --> assets
    agents --> refs
    agents --> scripts
    hooks --> scripts
    scripts --> assets
    scripts --> rulesrc
    rulesrc -.->|同意を得てコピー| apprules
    skills --> tools
    agents --> tools
    scripts --> tools
    plugin ==>|読み取り・依頼に基づく変更| app
    appci --> entry
```

プラグインからアプリへの依存は一方向とする。アプリのビルド・テスト・CI からプラグインを参照しない。

## コンポーネントの責務

| コンポーネント | 責務 | 守ること |
| --- | --- | --- |
| Rules | 守るべき規約、制約、品質基準、判断基準を管理する | 開発時とレビュー時に同じものを使う。作業の手順や参考情報を書かない。形式と配置は [Rules](rules.md) に従う |
| Skills | 公式機能で足りない手順の起点。作業手順、判断、完了条件を定義する | 公式機能を呼び出すだけのものを作らない。規約の本文や定型処理の実装を `SKILL.md` に書かず、Rules、Script、Reference に分ける |
| Agents | 独立したコンテキストで専門的な判断をする | 会話の履歴は引き継がれないため、必要な情報を委任時に渡す。単純な処理のために作らない |
| Hooks | 特定のイベントに応じて自動で処理・制御する | 特定の Skill の起動を前提としない。対象外のリポジトリに影響を与えない。重い処理や複雑なワークフローを置かない。唯一のセキュリティ境界にしない。[採用基準](security.md#独自-hook-の採用基準) を満たす場合だけ作る |
| Scripts | AI の判断が不要な定型処理を実行する | 会話のコンテキストに依存しない。単独で実行・テストできる。入出力と失敗時の扱いを明確にする |
| References | 技術知識、背景情報、参考資料を管理する | 守るべきことは Rules に書く。必要な時点で必要な分だけ読み込ませる。同じ情報を複数の場所に書かない |
| Scaffolding Assets | 新規アプリの生成に必要な資産を管理する | 生成したアプリに、プラグインへの機能的な依存を残さない。`shiba-tt/ios-app-template` の移行はしない |
| MCP・外部ツール | 外部の機能に接続する | CLI など既存の仕組みで足りる場合は MCP を導入しない |
| CI | Claude Code の判断に依存しない品質保証をする | プラグイン自身の CI と、生成したアプリの CI を分ける |

## コンポーネントの選択基準

### 1. 既存の機能で足りるかを確かめる

次の順に確かめ、足りるものがあれば独自に作らない。

1. Claude Code の標準機能
2. Anthropic の公式 Skill・プラグイン
3. 信頼できる既存のプラグイン

公式機能や既存のプラグインであることだけを理由に採用しない。責務、利用できる条件、副作用、承認の方針との整合、iOS アプリでの動作を確かめ、結果を [Skill カタログ](skills.md#公式機能の評価) に記録する。

### 2. 足りない部分を補う

足りない部分を処理ごとに分け、それぞれを上から順に当てはめて、最初に合うものを選ぶ。

1. 守るべき規約や判断基準を伝えれば足りるものは **Rules** にする。
2. AI の判断が不要な処理は **Script** にする。イベントのたびに必ず動かす場合は、**Hook** から呼び出す。Hook には起動の条件だけを置く。
3. 利用者への確認や状況に応じた判断を含む手順は **Skill** にする。必要なときだけ読めばよい知識は **Reference** に分ける。
4. 独立した視点や、大量の読み込みを本体の会話から切り離すことに価値があり、組み込みのサブエージェントでは足りない処理だけを **Agent** にする。

既存の CLI では足りない外部接続だけ、**MCP** を検討する。

たとえばコードレビューは、手順と独立した判断を公式の `/code-review` に任せ、iOS 固有の観点を Rules、整形や Lint のような機械的な検査をアプリの CI が受け持つ。

## ディレクトリ構成

```text
ios-dev-plugins/
├── .claude-plugin/
│   └── marketplace.json
├── .github/
│   └── workflows/            プラグイン自身の CI
├── plugins/
│   └── ios-dev/              利用者に配布される範囲
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── rules/            アプリにコピーする Rules の配布元
│       │   └── <category>/
│       │       └── <rule>.md
│       ├── skills/
│       │   └── <skill-name>/
│       │       ├── SKILL.md
│       │       └── references/
│       ├── agents/
│       ├── hooks/
│       │   └── hooks.json
│       ├── scripts/
│       ├── references/
│       ├── templates/        暫定
│       └── evals/            公式の評価ケース
├── tests/
├── docs/
│   ├── vision.md
│   ├── architecture.md
│   ├── rules.md
│   ├── skills.md
│   ├── security.md
│   ├── testing.md
│   ├── roadmap.md
│   └── adr/
├── README.md
├── LICENSE
└── CHANGELOG.md
```

### ディレクトリの区別

| 区分 | 対象 | 扱い |
| --- | --- | --- |
| Claude Code が自動で認識する | `.claude-plugin/plugin.json`、`skills/`、`agents/`、`hooks/hooks.json` | 既定の場所に置き、`plugin.json` にパスを書かない |
| このプラグイン独自の補助 | `rules/`、`scripts/`、`references/`、`templates/`、`skills/<skill-name>/references/` | 自動では読み込まれない。`rules/` は、アプリにコピーして初めて公式機能に読み込まれる。ほかは Skill、Agent、Hook から明示的に参照する |
| 公式の評価コマンドだけが使う | `evals/` | `claude plugin eval` の仕様により、プラグインの中に置く。配布物に含まれるが、通常のセッションでは読み込まれない |
| 配布されない | `plugins/ios-dev/` の外側（`tests/`、`docs/` など） | 導入先には届かない。プラグインの中から参照しない |

### 配置のルール

- `rules/` には、ルールのファイルだけを置く。コピーした先では、`README.md` などもルールとして読み込まれるため。
- 1 つの Skill だけが使う Reference は、その Skill の `references/` に置く。複数のコンポーネントが使うものは、プラグイン直下の `references/` に置く。
- Script はプラグイン直下の `scripts/` に集める。Skill、Agent、Hook が同じものを使い、まとめてテストできるようにする。
- `templates/` は暫定とする。生成方式が決まっていないため、名前と構成は生成方式と合わせて決める。
- `commands/` は使わない。Skill の旧形式にあたる。
- `bin/` は使わない。全プロジェクトで実行パスに加わるうえ、claude.ai と Cowork では導入できなくなる。

## 依存関係

| 利用元 | 利用してよい | 利用しない |
| --- | --- | --- |
| Skills | 公式機能、Agents、Scripts、References、Scaffolding Assets、外部ツール | Skill 同士の循環、プラグインの Rules の直接の参照 |
| Agents | Scripts、References、外部ツール | ワークフローの Skill、プラグインの Rules の直接の参照 |
| Hooks | Scripts | Skills、Agents、会話や Skill の実行状態 |
| Scripts | 他の Script、Rules（配布と比較のため）、Scaffolding Assets、外部ツール | Skills、Agents、会話や Skill の実行状態 |
| Rules | なし | 他のコンポーネント。コピーした先では参照できない |
| References | なし | 他のコンポーネント |
| Scaffolding Assets | なし | プラグインのすべてのコンポーネント |
| アプリリポジトリ | なし | ビルド・テスト・CI でのプラグインの利用 |

- Skill 同士、Script 同士の循環を禁止する。共通の手順は、Skill を呼び合うのではなく Script や Reference に切り出す。
- Skill と Agent がアプリの規約を確かめるときは、プラグインの `rules/` ではなく、アプリの `.claude/rules/` を読む。アプリにあるものを正とするため。
- 依存は、利用元のファイルに明示する。名前や配置の偶然に頼る暗黙の依存を作らない。

### 資産のパスの解決

GitHub から導入した環境では、プラグインは版ごとのキャッシュにコピーされる。手元のチェックアウトを棚にした環境では、元の場所からそのまま読み込まれる。どちらでも動くよう、次のとおりにする。

- パスは、Claude Code が変数を展開する入口（`SKILL.md`、Agent の本文、`hooks/hooks.json`）だけで解決する。プラグイン直下は `${CLAUDE_PLUGIN_ROOT}` で示す。
- Script には必要なパスを引数で渡す。Script から同じプラグインの資産を使うときは、Script 自身の場所を起点にする。
- Reference と Rules にはプラグインのパスを書かない。Reference の中では変数が展開されず、Rules はアプリにコピーされる。
- 絶対パスやキャッシュの場所を直接書かない。
- プラグインの配布物には実行時に書き込まない。更新のたびに場所が変わり、内容も失われる。
- 読み取りだけの Script の実行と、Reference の読み取りの許可は、Skill の `allowed-tools` で与える。変更を伴う Script には与えない（[Script と Reference の権限](security.md#script-と-reference-の権限)）。

## アプリリポジトリとの責任境界

資産の分担は [ビジョンとスコープの責任境界](vision.md#責任境界) に従う。アーキテクチャとしては次を守る。

- ビルド、テスト、フォーマット、Lint の正式なコマンドと設定は、アプリリポジトリに置く。プラグインの Script はそれを呼び出す側とし、別の手順を持たない。
- 生成したアプリは、プラグインのキャッシュ、導入先、環境変数に依存しない。コピーした Rules に残す出所のコメントは、動作に影響しない記録であり、依存とはみなさない。
- アプリの `.claude/rules/` と `REVIEW.md` は、コピーした後はアプリの資産とする。プラグインがなくても、Claude Code の公式機能がそのまま使える。
- プラグインの更新をきっかけに、アプリの設定、Rules、ソースコードを変更しない。変更が必要な場合は内容を示し、利用者の同意を得てから行う。

## アプリ情報の取得

既存の設定から自動で取得し、足りない分を補うハイブリッド型とする。情報の正は、次の順に優先する。

1. **Xcode とリポジトリの設定**：プロジェクト名、プロジェクトと Workspace、Scheme、Deployment Target、ソースコードとテストの配置、ビルドとテストの方法、フォーマットと Lint の設定
2. **アプリリポジトリの既存の文書**：`CLAUDE.md`、README など。アプリ固有のアーキテクチャと開発規約
3. **利用者への確認**：1 と 2 で決まらない情報

次の原則に従う。

- 候補が複数ある場合や、情報どうしが食い違う場合は、推測で確定せず利用者に確認する。
- 確認した内容をアプリリポジトリに記録するのは、利用者の同意を得た場合だけにする。記録先は既存の設定や文書を優先する。
- プラグイン独自の設定ファイルは、必要性が明確になるまで導入しない。
- プラグインの `userConfig` は利用者ごとに保存されるため、アプリ固有の情報には使わない。
- 取得した情報をプラグイン側に複製して正としない。

## 適用範囲

| 環境 | Hook と自動処理 | 利用者が起動した Skill | 開発環境の診断（読み取りだけ） |
| --- | --- | --- | --- |
| ios-dev-plugins 自身の開発リポジトリ | 何もしない | 対象外であることを伝えて止まる | 利用者が起動すれば実行する |
| iOS アプリリポジトリ（worktree を含む） | 実行する | 実行する | 実行する |
| 複数の iOS アプリを含むリポジトリ、一部だけが iOS アプリのリポジトリ | 対象のアプリを特定できる場合だけ実行する | 対象のアプリを利用者に確認してから実行する | 実行する |
| iOS アプリを新規作成する空フォルダ | 何もしない | アプリを作成する Skill だけ、作成場所を確認してから実行する | 利用者が起動すれば実行する |
| iOS 開発の対象外のリポジトリ | 何もしない | 対象外であることを伝えて止まる | 利用者が起動すれば実行する |
| 適用対象を特定できない環境 | 何もしない | 推測で操作を進めず、足りない情報を利用者に確認する | 利用者が起動すれば実行する |

- 診断は、開発環境の状態を読み取って報告するだけの処理に限る。Mac の状態を調べるもので、リポジトリの種類に左右されないため、利用者が起動すれば場所を問わず実行できる。
- 診断の結果に基づく開発環境の変更は、診断と分け、項目ごとに [承認](security.md#承認) を得る。Xcode のランタイムの導入のような Mac への変更は、表の「利用者が起動した Skill」の例外として、iOS 開発の対象外のリポジトリや、特定できない環境でも行える。ただし、リポジトリの中のファイルは変更しない。ios-dev-plugins 自身の開発リポジトリでは、診断だけを行う。

- プラグインの Hook は、有効にしたすべてのプロジェクトで発火する。リポジトリの種類では絞り込めないため、Hook から呼ぶ Script の最初に適用範囲を判定し、対象外なら何も出力せずに終了する。
- 自身の開発リポジトリかどうかを最初に判定する。将来、生成用の資産や検証用のプロジェクトを含むと、iOS アプリと誤って判定する可能性があるため。
- 適用範囲の判定は 1 か所にまとめ、Hook と Skill で同じものを使う。
- Skill と Agent の名前と説明は、対象外のリポジトリでも Claude Code に読み込まれる。これはプラグイン側では防げない。プロジェクトごとに止めたい場合は、利用者がプラグインを無効にする。

## Mandatory の担保

プラグインの Skill と Hook は、利用者の設定で無効にできる。プラグインだけでは [Mandatory のルール](vision.md#標準化のレベル) を強制できないため、次の層を重ねる。

| 層 | 役割 | 性質 |
| --- | --- | --- |
| Rules と Skills | 守るべきことと正しい手順を伝える | 指示であり、強制ではない |
| Claude Code の権限ルール | AI の操作に確認と禁止を設ける | 書き方しだいで迂回でき、利用者が変更できる |
| `/code-review` | Rules に対する違反を検出する | AI の判断を含み、見落としがあり得る |
| Hooks | 違反を早い段階で検知し、可能なら止める | 無効化や失敗があり得る。現時点では使わない |
| アプリの CI と GitHub の設定 | 最終的に検証し、満たさない変更を取り込ませない | プラグインと Claude Code に依存しない。プランと公開範囲で使えない場合がある |
| 人間の承認 | 機械的に判定できない違反と、方針の変更を判断する | 見落としがあり得る |

どの層で担保するかは、[ルールの性質](security.md#mandatory-の担保) によって決める。GitHub のルールを使えない場合の扱いは、[GitHub の保護](security.md#github-の保護) に従う。

プラグインには、Mandatory のルールを無効にする設定を設けない。

## 外部ツールとの関係

- 外部ツールは、Claude Code から直接、または Script を通じて使う。CLI で足りる場合は CLI を使う。
- 有効にするだけで自動的に動く部品（MCP サーバー、LSP サーバー、monitor）は、原則として同梱しない。対象外のリポジトリでも起動し、適用範囲の方針に反するため。必要になった場合は、必要性と起動範囲を確認して ADR に記録する。
- 利用者が別に導入した MCP は利用してよいが、前提にはしない。MCP サーバーを含む Apple の `xcode` プラグインも同じ扱いとする。

## Superpowers との関係

[Superpowers](https://github.com/obra/superpowers) との連携は任意とする。

| 担当 | 範囲 |
| --- | --- |
| Superpowers など既存のプラグイン | 汎用的な設計、実装計画、TDD、デバッグの手法 |
| `ios-dev` | iOS 開発固有のワークフロー、技術知識、ツール操作、品質保証 |

- `plugin.json` の `dependencies` には書かない。書くと必須の依存になる。
- Superpowers がない環境では、Claude Code の標準機能と Rules で進める。そのための代わりの手順を、独自の Skill として用意しない。
- 既存のプラグインと同等の汎用的な手法を作り直さない。

## CI

| CI | 対象 | 置き場所 |
| --- | --- | --- |
| プラグインの CI | マニフェスト、Script など、プラグイン自身 | このリポジトリ |
| アプリの CI | アプリのビルド、テスト、品質検証 | 各アプリリポジトリ |

検証の内容、CI の構成、テスト資産の配置は [テスト戦略と CI](testing.md) に従う。どちらの CI も、Claude Code の判断に依存しない検証だけを必須とする。

## 未確定事項

アーキテクチャに関わる次の事項は確定していない。STEP は検討時期の目安とする。方針に関わるものは [ビジョンとスコープ](vision.md#未確定事項)、Rules、Skill、権限に関わるものは、それぞれ [Rules](rules.md#未確定事項)、[Skill カタログ](skills.md#未確定事項)、[セキュリティと権限](security.md#未確定事項) に記載する。

| 事項 | STEP |
| --- | --- |
| アプリ情報を受け渡す形式と、取得の手順 | 06 |
| 適用範囲の判定方式。リポジトリの一部だけが iOS アプリの場合や、worktree で作業する場合を含む | 06 |
| Mandatory の具体的なルール。AI の操作と承認は [セキュリティと権限](security.md) で定めた | 10 |
| Script の言語、入出力の形式、失敗時の表し方 | 06 |
| 対応する Claude Code の最低バージョン。`/code-review` が `REVIEW.md` に従う 2.1.333 以降を候補とし、`plugin.json` の `engines` で宣言することを検討する | 06 |
| アプリの生成方式と、`templates/` の名前・構成 | 08 |
| 生成用の資産に含まれる `CLAUDE.md`、`.claude/`、`REVIEW.md` が、このリポジトリの開発中やレビュー時に読み込まれることへの対処 | 08 |
| 採用する MCP と外部ツール | 必要になった STEP |
| LICENSE の種類と、CHANGELOG の運用 | 06 |
