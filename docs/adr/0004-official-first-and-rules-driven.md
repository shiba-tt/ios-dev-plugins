# 0004 — 公式機能を優先し、開発規約を Rules で管理する

## Status

Accepted

## Context

- STEP 03 の当初の案では、iOS アプリ開発の流れを 9 種類の独自 Skill（`setup-environment`、`create-app`、`implement-feature`、`fix-bug`、`verify-ios`、`prepare-pr`、`review-pr`、`run-simulator`、`run-device`）と、レビュー用の Agent で覆うことを考えていた。
- その多くは、Claude Code の標準機能、Anthropic の公式プラグイン、Superpowers などの既存のプラグインと重なる。独自に作ると、公式機能の改善を取り込めず、保守の対象だけが増える。
- 一方、iOS 開発の規約、品質基準、レビュー観点は、公式機能には含まれない。これらを Skill の手順に埋め込むと、開発時とレビュー時で別々に管理することになる。
- [ADR 0003](0003-plugin-component-architecture.md) で定めたコンポーネントには、守るべき規約を置く場所がない。

### 確認した仕様

2026-12-13 に公式ドキュメントを確認した。

| 仕様 | 根拠 |
| --- | --- |
| プラグインの部品に Rules はない。プラグイン直下の `CLAUDE.md` も読み込まれない | [Plugin components](https://code.claude.com/docs/en/plugins/components)、実測 |
| `.claude/rules/` の `.md` は再帰的に読み込まれる。`paths` がないものはセッションの開始時に、あるものは一致するファイルを扱ったときに読み込まれる | [Organize rules](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/)、実測 |
| Rules の frontmatter で Claude Code が使うのは `paths` だけで、読み込むときに frontmatter は取り除かれる | [Rules frontmatter reference](https://code.claude.com/docs/en/memory#rules-frontmatter-reference)、実測 |
| 作業ディレクトリの外を指す symlink の Rules は、承認するまで読み込まれない。承認しても `paths` 付きは読み込まれない | [Share rules with symlinks](https://code.claude.com/docs/en/memory#share-rules-across-projects-with-symlinks) |
| サブエージェントは Rules を受け取る。組み込みの Explore と Plan は受け取らない | [What loads at startup](https://code.claude.com/docs/en/sub-agents#what-loads-at-startup)、実測（Plan を除く） |
| ローカルの `/code-review` は、`origin` の既定ブランチにあるルートの `REVIEW.md` に従う。v2.1.333 以降が必要 | [What the review reads and edits](https://code.claude.com/docs/en/code-review-local#what-the-review-reads-and-edits)、実測 |
| `REVIEW.md` の `@` で取り込めるのは、ルート直下のファイル 8 個まで（`SKILL.md` を除く）。PR を自動でレビューする Code Review の仕様だが、ローカルでもサブディレクトリのファイルは取り込まれなかった | [Include other files](https://code.claude.com/docs/en/code-review-customize#include-other-files-in-review-md)、実測（個数の上限を除く） |
| PR を自動でレビューする Code Review は、Team と Enterprise のプランに限られる | [Code Review](https://code.claude.com/docs/en/code-review#availability) |
| `/ship` 自身の commit と push には、確認を求める権限ルールと `PreToolUse` Hook が働かない | [Permission rules and hooks](https://code.claude.com/docs/en/ship-command#permission-rules-and-hooks-that-apply-to-%2Fship-and-%2Fsteward) |

### 実測した `/code-review` の動作

使い捨てのリポジトリに、独自のルールに違反する小さな差分を用意し、`claude -p` で確かめた。特記のないものは Claude Code 2.1.346 と Sonnet 5.5 で、各条件 1〜4 回の結果である。AI の判断を含むため、傾向として扱う。

| 条件 | 結果 |
| --- | --- |
| `low` | `REVIEW.md` の観点だけを報告した。`CLAUDE.md` と Rules の違反は報告しなかった |
| `medium` | `CLAUDE.md` と Rules の違反も報告した。Opus 5.5 でも同じだった |
| `paths` 付きの Rule | 自動では読み込まれなかった。レビュアーが自分で `.claude/rules/` を探して読んだ。2.1.330 では見落とした |
| `REVIEW.md` に「一致する Rules を読む」と書く | `low` でも、違反をすべて報告した（4 回中 4 回）。重大度も `REVIEW.md` の指定に従った |
| 作業ブランチだけにある `REVIEW.md` | 適用されなかった |

## Decision

現在の構成の詳細は [アーキテクチャ](../architecture.md)、[Rules](../rules.md)、[Skill カタログ](../skills.md) に記載する。ここでは判断だけを記録する。

- **設計原則の追加**：Official First、Reuse over Reinvention、Rules-driven Development、Minimal Custom Skills を加える。
- **追加の判断基準**：機能を加えるときは、まず Claude Code の標準機能、Anthropic の公式 Skill・プラグイン、信頼できる既存のプラグインの順に、既存の機能で足りるかを確かめる。足りない部分だけを、Rules、Script、独自 Skill、独自 Agent の順に検討して補う。公式機能であることだけを理由に採用しない。
- **廃止の検討**：公式機能が独自の実装を代替できるようになったら、独自の実装の廃止を検討する。
- **Rules の追加**：守るべき規約、制約、品質基準、判断基準を、独立したコンポーネントとして管理する。Reference は、技術知識、背景情報、参考資料に絞る。
- **Rules の配置**：プラグインの `rules/` を配布元とし、利用者の同意を得てアプリの `.claude/rules/` にコピーする。コピーした後は、アプリにあるものを正とする。
- **レビュー**：公式の `/code-review` を使う。独自の `review-pr` Skill とレビュー用の Agent は作らない。アプリの `REVIEW.md` は Rules への入口とし、ルールの内容を書かない。
- **Skill の絞り込み**：独自 Skill は `setup-environment` と `create-app` とする。`run-device` と `sync-rules` は、必要になった場合だけ作る。
- **Agent**：現時点では独自の Agent を作らない。
- **`/ship`**：標準の手順にしない。commit、push、PR の作成まで、短い取り消しの猶予だけで進み、Human on the Loop の方針と合わないため。利用を許す範囲は STEP 04 で決める。

### ADR 0003 との関係

ADR 0003 の判断は引き続き有効とし、次の点を補う。

| ADR 0003 の内容 | 扱い |
| --- | --- |
| Skill、Agent、Hook、Script、Reference への責務の分離 | 維持し、Rules を加える。Reference の対象から、守るべき制約を Rules に移す |
| アプリはプラグインに依存しない | 維持する。禁じるのは機能的な依存とし、コピーした Rules に出所を示すコメントを残すことは妨げない |
| MCP を同梱せず、利用者が別に導入した MCP を前提にしない | 維持する。Apple の `xcode` プラグインにも当てはめる |
| Superpowers を任意の依存とする | 維持する |
| Superpowers がない環境向けの最小限の手順を、Skill ごとに用意する（Consequences） | 該当する Skill を作らないため不要になる。Superpowers がない環境では、Claude Code の標準機能と Rules で進める |

## 検討した案

### Rules の配置

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | プラグインの `rules/` だけに置き、独自 Skill から読む | 配布は簡単だが、公式の `/code-review` が参照しない。プラグインがない環境でも使えないため採用しない |
| B | アプリの `.claude/rules/` から、プラグインのファイルへ symlink を張る | 複製がなくなるが、`paths` 付きの Rules が読み込まれず、アプリがプラグインの場所に依存するため採用しない |
| C | 利用者の `~/.claude/rules/` に置く | 1 か所で済むが、iOS 以外のリポジトリにも適用され、アプリごとに変えられないため採用しない |
| D | プラグインの Hook で、セッションの開始時に読み込ませる | 常にコンテキストを消費し、プラグインがない環境では使えないため採用しない |
| E | プラグインを配布元とし、アプリの `.claude/rules/` にコピーする | 採用。公式機能がそのまま読み、アプリごとに変えられ、プラグインなしでも使える |

### メタデータの置き場所

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | `id`、`title`、`category`、`level`、`impact`、`tags` をすべて frontmatter に書く | 機械的に扱いやすいが、読み込むときに取り除かれ、開発中の Claude から見えない。ファイル名や見出しとも重複するため採用しない |
| B | frontmatter は `paths` だけにし、レベルと影響度を本文に書く。残りはファイルの場所と見出しで表す | 採用 |

### `REVIEW.md` の内容

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | レビュー観点を `REVIEW.md` に直接書く | 確実に読まれるが、Rules と二重に管理することになるため採用しない |
| B | `@` で Rules のファイルを取り込む | サブディレクトリのファイルを取り込めず、数にも上限があるため採用しない |
| C | `.claude/rules/` の該当する Rules を読むように指示する | 採用。内容を重複させずに、`paths` 付きの Rules も検査できる |

### 独自 Skill の範囲

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 当初の 9 種類を作る | 入口はそろうが、多くが既存の機能のラッパーになるため採用しない |
| B | 独自 Skill を作らず、すべてを既存の機能と Rules に任せる | Xcode の環境の診断と、新規アプリの生成を担うものがないため採用しない |
| C | 既存の機能で足りない iOS 固有の手順だけを作る | 採用 |

## 対象外

次の事項はこの ADR では決めない。検討する STEP は、[アーキテクチャ](../architecture.md#未確定事項)、[Rules](../rules.md#未確定事項)、[Skill カタログ](../skills.md#未確定事項) の未確定事項に記載する。

- 具体的なルールの内容
- 独自 Skill、Script、Hook の実装
- 公式プラグインの導入
- 承認が必要な操作と、権限制御の詳細

## Consequences

- 公式機能の仕様の変更が、開発の流れに直接影響する。対応する最低バージョンを決め、公式機能の変更を定期的に確認する必要がある。
- `REVIEW.md` に対応していない版の `/code-review` は、`paths` 付きの Rules を見落とすことがある。確認した時点の stable（2.1.332）も対応していない。
- Rules とレビューは指示と検出であり、強制ではない。Mandatory のルールの最終的な担保は、アプリの CI と GitHub の設定が受け持つ。
- Rules をアプリにコピーするため、配布元を更新しても既存のアプリには反映されない。反映するには、差分を示して利用者の同意を得る手順が必要になる。
- iOS アプリでの `/run`・`/verify` と、Apple の `xcode` プラグインの動作は確かめていない。使えないと分かった場合は、独自の実装を改めて検討する。
