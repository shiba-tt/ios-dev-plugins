# 0003 — プラグインのコンポーネント構成と依存方向を定める

## Status

Accepted

## Context

- [ADR 0002](0002-plugin-first-architecture.md) で、Plugin First によりゼロベースで設計する方針とした。Skill などの実装を始める前に、拡張機構の使い分け、依存の方向、アプリリポジトリとの境界をそろえる必要がある。
- [ビジョンとスコープ](../vision.md) は、アプリがプラグインなしで成立すること、Superpowers との連携を任意とすること、Mandatory のルールを設けることを求めている。
- Claude Code の仕様には、設計を左右する次の制約がある。

### 確認した仕様

2026-12-13 に公式ドキュメントを確認した。「実測」は、Claude Code 2.1.330 で `--plugin-dir` により使い捨てのプラグインを読み込んで確かめたものである。

| 仕様 | 根拠 |
| --- | --- |
| プラグインの Hook は Skill の使用と関係なく、有効にしたすべてのプロジェクトで発火する | [When plugin hooks fire](https://code.claude.com/docs/en/plugins/components#when-plugin-hooks-fire) |
| 同梱した MCP サーバーは、プラグインを有効にすると自動で起動する。導入スコープの既定は `user`（全プロジェクト） | [Plugin-provided MCP servers](https://code.claude.com/docs/en/mcp#plugin-provided-mcp-servers)、[Install scope](https://code.claude.com/docs/en/plugins/install#choose-an-install-scope) |
| 利用者やプロジェクトの設定で、Hook をまとめて無効にできる | [Disable or remove hooks](https://code.claude.com/docs/en/hooks#disable-or-remove-hooks) |
| Hook が失敗しても、既定では元の操作が進む | [Block the action when a hook fails](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails) |
| GitHub から導入したプラグインはキャッシュにコピーされ、プラグインの外のファイルは含まれない | [In-place and copied plugins](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins) |
| `${CLAUDE_PLUGIN_ROOT}` は Skill と Agent の本文、Hook の設定などで展開される。Bash ツールの環境変数には入らない | [Environment variables](https://code.claude.com/docs/en/plugins/manifest-reference#environment-variables)、実測 |
| Read で開いた Reference の中では、`${CLAUDE_PLUGIN_ROOT}` は展開されない | 実測 |
| プラグインの中のファイルを Read で開くには、既定の権限モードで許可が必要になる。Skill の `allowed-tools` に指定すると許可なしで開けた | 実測 |
| `dependencies` に書いたプラグインは、有効でないと依存元も動かない。任意の依存を表す指定は見つからなかった | [Plugin dependencies](https://code.claude.com/docs/en/plugins/dependencies) |
| eval の置き場所はプラグインの中に限られる | [Use a different eval directory](https://code.claude.com/docs/en/plugin-evals#use-a-different-eval-directory) |

`allowed-tools` による Read の許可は、公式ドキュメントに明記が見つからなかった。GitHub から導入した環境では確かめていない。権限を設計する STEP 04 で改めて確認する。

## Decision

現在の構成の詳細は [アーキテクチャ](../architecture.md) に記載する。ここでは判断だけを記録する。

- **責務の分離**：Skill を開発ワークフローの起点とし、独立した判断を Agent、イベントに応じた処理を Hook、定型処理を Script、知識を Reference に分ける。
- **依存の方向**：Hook が利用するのは Script だけとする。Agent はワークフローの Skill を利用しない。Script は会話のコンテキストに依存しない。アプリのビルド・テスト・CI はプラグインを参照しない。
- **パスの解決**：プラグイン内のパスは、変数が展開される入口だけで解決し、Script には引数で渡す。
- **共有する知識**：複数のコンポーネントが使う知識は、プラグイン直下の `references/` に置く。
- **アプリ情報の取得**：既存の設定を正とし、足りない分を既存の文書と利用者への確認で補うハイブリッド型とする。プラグイン独自の設定ファイルは、必要性が明確になるまで導入しない。
- **適用範囲**：Hook は、対象外の環境と特定できない環境では何もしない。利用者が起動した Skill は、特定できない場合に確認する。
- **自動で起動する部品**：MCP サーバー、LSP サーバー、monitor は、原則として同梱しない。
- **Mandatory の担保**：Skill、Hook、アプリの CI と GitHub の設定を重ねる。最終的な強制は、プラグインに依存しない層が受け持つ。
- **Superpowers**：任意の依存とし、`dependencies` に書かない。

## 検討した案

### コンポーネントの構成

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | すべてを Skill として実装する | 構成は単純だが、定型処理まで AI の判断に頼ることになり、単独でテストできない。イベントに応じた自動処理もできないため採用しない |
| B | 用途ごとにプラグインを分ける | 使わない機能を読み込まずに済むが、マニフェストとバージョンが増え、共有する Script と Reference の置き場所も複雑になる。1 Plugin・複数 Skills の方針にも合わないため採用しない |
| C | 1 つのプラグインの中で、拡張機構ごとに責務を分ける | 採用 |

### 複数の Skill で共有する知識

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 使う Skill ごとに複製する | 同じ情報を複数の場所で管理することになるため採用しない |
| B | 知識だけを持つ Skill を作り、Claude に読み込ませる | Claude が自分で見つけて使えるが、説明が対象外のリポジトリでも常に読み込まれる。既定にはせず、自律的に読み込ませる必要がある知識が出たときに STEP 03 以降で検討する |
| C | プラグイン直下の `references/` に置き、Skill や Agent から参照する | 採用。必要なときだけ読み込まれる |

### アプリ情報の取得方式

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 自動検出だけにする | 設定が要らないが、複数の Scheme がある場合や、開発規約のように設定から読み取れない情報を確定できないため採用しない |
| B | プラグイン専用の設定ファイルを置く | 明示的だが、Xcode の設定と二重管理になり、食い違ったときにどちらが正しいか分からなくなるため採用しない |
| C | 自動検出を基本とし、足りない分を補うハイブリッド型にする | 採用。情報の正が既存の設定に一本化される |

### MCP の同梱

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | iOS 開発に使う MCP サーバーをプラグインに同梱する | 導入の手間は減るが、iOS と関係のないリポジトリでも起動する。適用範囲の方針に反するため採用しない |
| B | 同梱せず、CLI を基本とする。利用者が導入済みの MCP は利用してよい | 採用 |

### Superpowers との関係

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | `dependencies` に書き、必須にする | 手順を前提にできるが、Superpowers がないと `ios-dev` が動かない。任意とする方針に反するため採用しない |
| B | 連携せず、汎用的な手法も `ios-dev` に実装する | 既存のプラグインと責務が重複するため採用しない |
| C | 使える場合は利用し、ない場合は最小限の手順で進める | 採用 |

## 対象外

次の事項はこの ADR では決めない。検討する STEP は [アーキテクチャの未確定事項](../architecture.md#未確定事項) に記載する。

- Skill の名前、分割単位、インターフェース
- 適用範囲の判定方式、権限制御の詳細
- テスト戦略、CI の実装
- Script の言語、アプリの生成方式
- 採用する MCP と外部ツール

## Consequences

- Hook から呼ぶ Script は、必ず適用範囲の判定から始まる。対象外のリポジトリでも Hook 自体は起動するため、この判定は軽くする必要がある。
- 適用範囲を特定できないと、保護のための Hook も動かない。Hook を唯一のセキュリティ境界としない方針と合わせて受け入れる。
- Mandatory のルールは、アプリの CI と GitHub の設定がそろって初めて強制できる。GitHub のルールを使えない環境での扱いは、後続の STEP で決める。
- プラグイン直下の `references/` を使う Skill では、読み取りの許可が必要になる。許可の与え方は STEP 04 で決める。
- MCP を使う機能では、利用者が別に導入するか、CLI を使うことになる。
- Superpowers がない環境向けの最小限の手順を、Skill ごとに用意する必要がある。
