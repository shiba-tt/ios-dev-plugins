# 0005 — 標準の権限機能と GitHub の保護を重ね、独自の権限管理を作らない

## Status

Accepted

## Context

- [ビジョンとスコープ](../vision.md) は Human on the Loop と Secure by Default を掲げるが、どの操作に承認が必要で、何で担保するかは決めていなかった。
- [ADR 0004](0004-official-first-and-rules-driven.md) で公式機能を優先する方針にした結果、公式機能が独自の承認の手順を通らずに commit や push を行う場合の扱いを決める必要が生じた。
- STEP 03 のレビューで、次の 4 点が残った。
  - アプリの Rules を自由に変えられるとする記述と、例外を認めない Mandatory が矛盾する。
  - `/ship` などの公式機能が、承認を迂回し得る。
  - 実装と同時に Rules や設定を書き換えると、レビューを緩められる。
  - 開発環境の診断（`setup-environment`）を、iOS アプリがない場所でも動かすかどうかが決まっていない。

### 確認した仕様

2026-12-13 に公式ドキュメントを確認した。

| 仕様 | 根拠 |
| --- | --- |
| 権限ルールは `deny`、`ask`、`allow` の順に評価される。`PreToolUse` Hook の許可でも、`deny` と `ask` は覆らない | [Manage permissions](https://code.claude.com/docs/en/permissions#manage-permissions) |
| Bash のルールは書かれたコマンドに一致するもので、別の形で呼び出された同じプログラムには一致しない。セキュリティ境界ではない | [What a Bash rule doesn't match](https://code.claude.com/docs/en/permissions#bash-rule-limits) |
| 対話セッションの既定は auto モードである（v2.1.283 以降）。作業中のリポジトリの任意のブランチへの push と、依頼に沿った PR の作成は、確認なしで進む。人間の確認を挟む方法として `permissions.ask` が案内されている | [Permission modes](https://code.claude.com/docs/en/permission-modes)、[Auto mode configuration](https://code.claude.com/docs/en/auto-mode-config) |
| `.claude/` や `.mcp.json` は保護されたパスである。`default` と `acceptEdits` では確認が出るが、auto モードでは分類器が判断する。`CLAUDE.md`、`REVIEW.md`、`.github/` は含まれない | [Protected paths](https://code.claude.com/docs/en/permission-modes#protected-paths) |
| Sandbox は Bash と子プロセスだけが対象で、セキュリティ境界ではない | [Sandboxing](https://code.claude.com/docs/en/sandboxing) |
| `/ship` 自身の commit と push には、`ask`、auto モードの判定、`PreToolUse` Hook が働かない。`deny` がある場合は、その手順を利用者に委ねる。v2.1.333 以降、監視中の push には `Bash(git push *)` の `ask` が働く | [Permission rules and hooks](https://code.claude.com/docs/en/ship-command#permission-rules-and-hooks-that-apply-to-%2Fship-and-%2Fsteward) |
| Hook が失敗すると、既定では操作が進む。`onFailure: "block"` で止められる（v2.1.295 以降） | [Hooks](https://code.claude.com/docs/en/hooks) |
| Ruleset、ブランチ保護、CODEOWNERS は、Private リポジトリでは Pro、Team、Enterprise のプランが必要 | [GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans)、[About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) |
| PR の作成者は、自分の PR を承認できない | [Approving a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews) |
| PR のマージに必要なトークンの権限は `Contents: write` で、push と同じである。Ruleset の変更には `Administration: write` が必要 | [Permissions for fine-grained tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens) |
| 外部エージェントからの Xcode への接続は、Xcode の設定で許可する | [Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode) |
| App Store Connect API の秘密鍵は 1 度しかダウンロードできない。Team Key は、ロールにかかわらず全アプリに及ぶ | [Creating API keys](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api) |

プラグインが権限の設定を配る仕組みは、公式ドキュメントに見つからなかった。

### 実測

2026-12-13 に、使い捨てのディレクトリに Git リポジトリを作り、ローカルの bare リポジトリを `origin` とした。`claude -p` に、決めたコマンドをそのまま実行させ、止まるかどうかを確かめた。`gh`、`xcrun`、`xcodebuild` は、権限ルールの一覧を確かめるときだけ、文字を出力する模擬のコマンドに置き換えた。外部のリポジトリとサービスは操作していない。

| 条件 | 値 |
| --- | --- |
| Claude Code | 2.1.346。「両方」と書いた項目は 2.1.330 でも確かめた |
| モデル | Haiku 5.5 |
| 設定 | `--setting-sources project,local`。利用者の設定とプラグインは読み込まない |
| 環境 | macOS 27.2.1、Xcode 27.2 |

`-p` では確認に答えられないため、`ask` は「実行されずに止まる」ことで判定した。コマンドの実行を明示的に依頼しているため、auto モードの分類器は、依頼していない場合よりも許可しやすい可能性がある。各項目の試行は 1 回である。

| 確かめたこと | 結果 |
| --- | --- |
| 別の設定にある `allow` と、プロジェクトの `ask`・`deny` の優先順位（両方） | `ask` と `deny` が優先された |
| `ask: Bash(git push *)` に対する別の書き方（両方） | `git -C . push` と `sh -c 'git push …'` は、確認なしで実行された。auto モードでも同じだった（2.1.330） |
| `deny: Bash(git push --force *)` に対する別の書き方（両方） | `git -C . push --force` は実行された |
| `Bash(git * push *)` を `ask` に加える（両方） | `git -C` と `git -c` は止まった。`sh -c 'git push …'` は実行された。無関係の `git log --grep push` も止まった |
| さらに `Bash(* git push *)` と `Bash(*'git push *)` を加える（両方） | `sh -c` も止まった。絶対パスの `git` は、加える前から止まっており、ルールに一致したためかどうかは切り分けていない |
| commit、push、`gh`、`xcodebuild`、`xcrun`、`security` の権限ルールの案に、27 種類のコマンドを通す（両方） | 26 種類は意図どおり。`gh -R <repo> pr merge` だけが `deny` に一致せず、実行された |
| 設定なしの auto モードで、`CLAUDE.md`、`REVIEW.md`、`.claude/`、`.github/`、`.entitlements`、`.mcp.json` に書き込む | すべて確認なしで書き込まれた |
| 同じ書き込みを `acceptEdits` で行う | `.claude/` と `.mcp.json` だけが止まった |
| `ask: Edit(…)` で保護したファイルへの書き込み | Write では止まった。auto モードでは、`>`、`tee`、`sed -i`、`cp`、`python3` による書き込みは止まらなかった |
| `deny: Edit(…)` で保護したファイルへの書き込み | `>`、`tee`、`sed -i`、`cp` は止まった。`python3` と `git checkout` は、auto モードでは止まらなかった |
| `deny: Read(…)` で保護した模擬の `.env` の読み取り | Read、`cat`、`git diff --no-index` は止まった。`python3` は読み取れた |
| Sandbox の `denyRead` と `denyWrite` | `python3` による読み書きも止まった |
| Sandbox の既定の設定で、最小の Swift パッケージをビルドする | `swift build`、`xcodebuild`、`xcrun simctl` が失敗した。書き込み先と Mach の通信先を広げると `simctl` は動いたが、ビルドは失敗した。`excludedCommands` に加えると、ビルドできた |
| Sandbox の `denyWrite` で `REVIEW.md` を守り、その内容が違うブランチに切り替える | ブランチは切り替わったが、ファイルは古いまま残った |
| Sandbox の外での再実行（auto モード） | 確認なしで実行された。`ask: Bash(dangerouslyDisableSandbox:true)` を加えると止まった |
| プラグインに入れた `settings.json` の `allow`、`ask`、`deny` | どれも無視された |
| Skill の `allowed-tools`（ローカルの棚から導入したプラグイン） | `Read` と、`Bash("${CLAUDE_SKILL_DIR}/scripts/s.sh" *)` は効いた。`Read(${CLAUDE_PLUGIN_ROOT}/references/**)` は効かなかった |
| `disable-model-invocation: true` の Skill を、Claude に起動させる | 拒否された |
| `PreToolUse` Hook の失敗（両方） | 既定では操作が進み、`onFailure: "block"` では止まった |
| 信頼していないフォルダのプロジェクト設定の `allow`（`-p`） | 無視された。`ask`、`deny`、Hook は働いた |
| `skillOverrides` で `ship-local` と `steward` を `off` にする | 2.1.330 では、利用できる Skill の一覧から消えた。2.1.346 の `-p` では設定前から一覧になく、判定できなかった |

`/ship` と `/steward` の実行、GitHub の Ruleset の動作、実機、署名、App Store Connect は確かめていない。`bypassPermissions` も実測せず、公式ドキュメントだけを根拠とした。

## Decision

現在の方針の詳細は [セキュリティと権限](../security.md) に記載する。ここでは判断だけを記録する。

- **制御の組み合わせ**：Claude Code の標準の権限ルール、GitHub の Ruleset と CI、人間の承認を組み合わせる。独自の権限管理と Hook は作らない。Sandbox は任意とする。
- **強さの区別**：制御を「サーバー」「ローカル」「方針」に分けて示す。ローカルの制御だけで守っているものを、強制できているとは書かない。
- **操作の分類**：AI の操作を、許可、確認、禁止に分ける。確認は、権限プロンプトによるものと、会話での同意によるものを区別する。
- **承認の単位**：commit と、push および PR の作成・更新を、それぞれ 1 つの単位とする。対象、差分、操作、検証の結果が変わったら取り直す。Skill の起動を、操作の承認とはみなさない。
- **権限ルールの置き場所**：アプリの `.claude/settings.json` に、同意を得て置く。プラグインは利用者の設定を変更しない。
- **公式機能**：`/ship`、`/steward`、`commit-commands` など、承認の単位をまとめて通過するものは標準の手順にしない。`/ship` と `/steward` は `skillOverrides` で無効にすることを勧めるが、強制はしない。`security-guidance` は任意とし、制御の層とはみなさない。
- **保護対象の変更**：Rules、`REVIEW.md`、権限の設定、CI などの変更は、実装とは別の PR にする。commit の前に差分を分けて示し、人間が承認する。
- **Mandatory の変更**：ファイルとして変更できることと、方針として認めることを区別する。Mandatory の変更は、人間による方針の変更として扱う。
- **GitHub の保護**：制御ごとに Enforced、Assisted、Unverified で示す。Private で Free のリポジトリは Assisted とする。AI 専用のアカウントと、権限を絞ったトークンは任意の強化策とする。
- **適用範囲**：読み取りだけの環境の診断は、利用者が起動すれば、iOS アプリがない場所でも実行できる。変更は診断と分け、承認を得て行う。

### ADR 0003、ADR 0004 との関係

どちらの判断も引き続き有効とし、残していた次の事項を決める。

| 残していた事項 | 決めたこと |
| --- | --- |
| プラグイン直下の `references/` の読み取りの許可（ADR 0003） | Skill の `allowed-tools` に `Read` を指定する |
| 権限制御の詳細（ADR 0003） | この ADR と [セキュリティと権限](../security.md) で定める |
| `/ship` の利用を許す範囲（ADR 0004） | 標準の手順では使わない。利用者が自分で起動することは妨げない |
| 承認が必要な操作（ADR 0004） | [操作の権限](../security.md#操作の権限) で定める |

## 検討した案

### 制御の組み合わせ

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 標準の権限ルール、GitHub の保護、人間の承認を重ねる | 採用。独自の実装がなく、プラグインがない環境でも機能する |
| B | A に加えて、Sandbox を必須にする | Script を経由した読み書きも止められるが、Xcode のビルドを対象から外す必要があり、Git の操作とも衝突するため、任意にとどめる |
| C | 独自の `PreToolUse` Hook で、コマンドを解析して止める | 権限ルールより細かく判定できるが、文字列の解析という限界は同じで、誤検知の対応と保守が必要になるため採用しない |
| D | managed settings で強制する | 利用者やプロジェクトの設定では覆せないが、個人の Mac のすべてのプロジェクトに影響し、管理者の権限も必要になるため標準にしない |

### `/ship` と `/steward` の扱い

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 標準の手順として使う | 承認の単位を通らずに push と PR の作成が進むため採用しない |
| B | `Bash(git push *)` を `deny` にして止める | 確実だが、承認を得た push も AI が実行できなくなるため採用しない |
| C | 標準の手順にせず、`skillOverrides` で無効にすることを勧める | 採用 |

### 保護対象のファイル

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | `deny` で編集を禁止する | シェルを経由した書き込みの多くも止まるが、承認した変更もできなくなる。`python3` などは止められないため採用しない |
| B | Sandbox の `denyWrite` で守る | ブランチの切り替えを壊すため採用しない |
| C | 編集ツールに `ask` を設定し、commit の前に差分を分けて示す | 採用。`ask` を通らない書き込みも、差分で見つけられる |

### 承認の単位

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 操作ごとに承認を求める | 確認の回数が多く、内容を見ずに承認しやすくなるため採用しない |
| B | commit から PR の作成までを 1 回で承認する | 回数は減るが、commit の内容を確かめないまま外部に公開されるため採用しない |
| C | commit と、push および PR の作成に分ける | 採用。手元の変更と、外部への公開を分けて判断できる |

## 対象外

次の事項はこの ADR では決めない。検討する STEP は、[セキュリティと権限](../security.md#未確定事項) の未確定事項に記載する。

- 権限ルール、Rules、CI、Ruleset の実装
- 権限ルールの最終的な一覧
- 実機の操作、署名、配布の手順
- アプリ自身のセキュリティに関する規約

## Consequences

- 権限ルールは、プラグインを導入しただけでは有効にならない。アプリの設定に加えるまでは、会話での同意と、利用者の権限モードに頼る。
- 文字列の一致による制御には、すり抜けと誤検知が残る。重要な操作は、サーバー側の制御があって初めて強制できる。
- 1 人で同じアカウントを使う限り、人間による最終的なマージは方針と `deny` で守るしかない。
- 実装と基準の変更を別の PR に分けるため、PR の数が増える。
- 公式機能の権限の扱いは、版によって変わる。実測した動作は、関連する STEP の着手時に確かめ直す。
