# 0006 — 必須の CI は AI を使わない検証に限り、AI の評価は公式機能で手動で行う

## Status

Accepted

## Context

- [ビジョンとスコープ](../vision.md) は Quality by Design を掲げるが、何をどの段階で検証し、何を満たせばマージとリリースができるかは決めていなかった。
- [ADR 0003](0003-plugin-component-architecture.md) は、プラグインの eval を採用するかどうかと `tests/` の構成を、STEP 05 に残した。
- プラグインの変更は、`version` を上げて main に入れた時点で利用者に届く。しかし、main には必須のステータスチェックがなく、テストも CI もない。
- STEP 04 までの設計とレビューで、次の 4 点が残った。
  - R-001：Reference を読むには `Read` 全体の許可が必要で、プラグインの中だけに絞れない。
  - R-002：`allowed-tools` で許可した Script を通じて、承認が必要な処理が動き得る。
  - R-003：新規アプリの初期構築と、既存のアプリの保護対象の変更を、区別していない。
  - R-004：必須のステータスチェックは、スキップや Pending の扱いを誤ると、検証なしで通るか、マージできなくなる。

### 確認した仕様

2026-12-13 に公式ドキュメントを確認した。

| 仕様 | 根拠 |
| --- | --- |
| CI では `claude plugin validate --strict` を使うよう案内されている。警告も終了ステータス 1 になる | [Publish and distribute a plugin](https://code.claude.com/docs/en/plugins/publish)、[plugin validate](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate) |
| `plugin.json` の `engines` で、対応する Claude Code の版の範囲を宣言できる | [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference) |
| プラグインのディレクトリへの `claude plugin validate` は、Skill などの中身も検査する。棚を指定した場合は検査しない | [Validate a directory](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory) |
| `claude plugin eval` は、隔離した環境で評価対象のプラグインだけを読み込む。作業ディレクトリに `.claude/` や `CLAUDE.md` を置いても読み込まない | [How runs are isolated](https://code.claude.com/docs/en/plugin-evals#how-runs-are-isolated) |
| 評価は確認を求めずに進む。`Bash`、`Write` などは、`--allow-tools` で与えない限り使えない。Bash は Sandbox の中で動く | [Grant tools](https://code.claude.com/docs/en/plugin-evals#grant-tools) |
| 評価の隔離は、プラグイン自身のコードに対する境界ではない。評価に通っても、安全とは言えない | [What a run can access](https://code.claude.com/docs/en/plugin-evals#security) |
| サブスクリプションでログインしていると、評価の報告は既定で非公開のアーティファクトとして公開される | [HTML report](https://code.claude.com/docs/en/plugin-evals#html-report) |
| `/code-review` は、`REVIEW.md` を既定ブランチから読む | [What the review reads and edits](https://code.claude.com/docs/en/code-review-local#what-the-review-reads-and-edits) |
| パスフィルターやブランチフィルターで省かれたワークフローのチェックは、Pending のまま残り、マージを止める。条件でスキップされたジョブは成功として報告される | [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) |
| 依存先のジョブが失敗してスキップされたジョブは、必須のチェックでもマージを止めない。`always()` と `needs` を使うよう案内されている | 同上 |
| 必須のチェックには、送信元の GitHub App を指定できる | [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) |
| 依存関係のロックファイルは、採用したリポジトリでは SHA による固定に代わる、最も強い保護とされている。採用できない場合は、完全な commit SHA で固定する | [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)、[Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles) |
| Public リポジトリの `pull_request_target` は、2026-12-02 から既定のポリシーで止められる | [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) |
| 標準の Runner は Public リポジトリでは無料。Private では、Linux が 1 分 0.006 ドル、macOS が 1 分 0.062 ドル | [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)、[Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) |
| Xcode 27 は `xcode-27` の Runner にある | [xcode-27 のイメージの内容](https://github.com/actions/runner-images/blob/main/images/macos/xcode-27-arm64-Readme.md) |
| Xcode のプロジェクトの Unit Test には Swift Testing を使い、性能のテストには XCTest を使う。テストは、速いものを多く、遅いものを少なくする | [Testing（Xcode）](https://developer.apple.com/documentation/xcode/testing)、[XCTest](https://developer.apple.com/documentation/xctest) |

### 評価機能の比較

| 観点 | `claude plugin eval` | Skill Creator | `/eval-builder` |
| --- | --- | --- | --- |
| 評価対象 | プラグイン全体。Skill、Hook、Agent を含む | 1 つの Skill | リポジトリでの `/code-review` の検出 |
| 必要な版 | 2.1.269 以降 | 明記なし | 2.1.346 以降。ベータ |
| 認証 | 通常のセッションと同じ。API キーも使える | 同じ | サブスクリプションだけ。API キーは使えない |
| 記述の形式 | `evals/<case>/` の `prompt.md` と `graders/*.md` | `evals/evals.json`。左とは互換性がない | `.claude/code-review/eval/` に保存した PR の一覧 |
| 判定 | `regex`、`tool_used`、`tool_order`、`file_exists`、`llm`、`baseline` | 判定役のサブエージェントによる確認と、人間の確認 | 既知の不具合を検出した割合と、健全な PR へのコメントの数 |
| Fixtures | 台本、会話の続き、読み取り用のディレクトリ | 入力のファイル | 過去の PR |
| Mock | MCP サーバーだけ | なし | なし |
| ベースライン | プラグインなしとの比較（既定） | Skill なし、または変更前の版との比較 | 変更の前と後の `REVIEW.md` |
| 結果の取得 | JSON、HTML、終了ステータス | JSON と HTML | 会話と、保存されたファイル |
| CI | 案内がある（`--trust-plugin`、`--json`、`--max-cost-usd`） | 案内なし | 対話での実行だけ |
| 外部との通信 | モデルの API。サブスクリプションでは報告も送られる | モデルの API | モデルの API。テレメトリを無効にすると使えない |
| 費用 | 既定で 1 ケースにつき 6 回。`--max-cost-usd` で抑えられる | 上限の指定は見つからない | PR ごとに 3 回、`high` で実行 |
| 権限 | プラグインのコードは、実行した人の権限で動く | 通常のセッションと同じ | 同じ |

`claude plugin eval init` は、`claude plugin eval` のケースの作成を対話で補助する。Claude のセッションの中から `claude plugin eval` を実行した場合は、報告は手元にとどまる。

### 実測

2026-12-13 に、使い捨てのディレクトリで確かめた。モデルを使う評価には、手元で動かした模擬の API サーバーとダミーのキー、空の `HOME` を使い、実際のモデルは呼び出していない。有料の評価と、外部のサービスへの変更は行っていない。

| 条件 | 値 |
| --- | --- |
| Claude Code | 2.1.346。「両方」と書いた項目は 2.1.330 でも確かめた。「2.1.330」と書いた項目は、その版だけで確かめた |
| 環境 | macOS 27.2.1、Xcode 27.2 |

#### 検証コマンドの検出の範囲

| 確かめたこと | 結果 |
| --- | --- |
| 現在のリポジトリの棚とプラグインに `claude plugin validate --strict` を実行する（両方） | 成功した。認証の情報がない `HOME` でも動いた |
| `--profile directory` を付ける | LICENSE がないため失敗した |
| 22 種類の誤りを 1 つずつ入れ、棚とプラグインの両方に `--strict` を実行する（両方） | `version` の欠落と棚との食い違い、未知のフィールド、壊れた YAML、`description` の欠落、Skill の symlink、ルートの `CLAUDE.md` を検出した |
| 同上 | 次は検出しなかった。棚の参照先の欠落、棚とプラグインの名前の不一致、説明文の不一致、数字でない `version`、Skill の名前の不一致、`disable-model-invocation` の欠落・誤記・不正な値、広すぎる `allowed-tools`、参照先の欠落、`SKILL.md` の誤った配置、Hook の Script の欠落、Rules の不正な形式、不正な評価ケース |
| 空の `HOME` に、棚の追加と `claude plugin install` を実行する（2.1.330） | 認証なしで動いた。棚の参照先の欠落と、名前の不一致は、ここで失敗した |
| GitHub から導入する（2.1.330） | 成功した。キャッシュには、プラグインのディレクトリだけがコピーされた |
| `engines` に範囲外の版を書いたプラグインを、ローカルの棚から導入する（2.1.330） | 警告だけで、読み込まれた。不正な範囲は `--strict` で失敗した |

#### `claude plugin eval` の動作（両方）

| 確かめたこと | 結果 |
| --- | --- |
| `/<plugin>:<skill>` で始まる依頼を書く | `disable-model-invocation: true` の Skill でも、本文がモデルに渡った |
| Claude が、その Skill を Skill ツールで起動しようとする | 拒否された。しかし `tool_used: Skill` は、1 回の呼び出しとして合格になった |
| 台本で `.claude/rules/`、`CLAUDE.md`、`REVIEW.md` を置く | どれもモデルに渡らなかった |
| Bash を許可し、`xcrun simctl` と `swift build` を実行する | どちらも失敗した。外部のサイトへの通信も拒否された |
| プラグインの Script の実行と、Reference の読み取り | できた |
| 台本で用意したローカルの bare リポジトリに push する | 成功し、参照のファイルを `file_exists` で検出できた。`git -C . push` も検出できた |
| `PATH` に置いた模擬の `gh` を使わせる | Sandbox が読み取りを拒み、本物の `gh` が使われた |
| `--ablation with-without` で、`/<plugin>:<skill>` を依頼する | プラグインなしの側には、依頼が文字列のまま渡った |

#### Xcode と Git

| 確かめたこと | 結果 |
| --- | --- |
| `xcodebuild test` に、存在しないテストを `-only-testing` で指定する | 終了ステータス 0 で、成功と表示された。`xcresulttool` の件数は 0 だった |
| 無効にしたテストだけを実行する | 終了ステータス 0 だった |
| `swift test --filter` に、一致しない名前を指定する | 終了ステータス 0 だった |
| `git diff --quiet` で、`docs/` と `README.md` だけの変更かどうかを判定する | 文書だけの変更は 0、プラグインの変更、混在、`docs/` の外への移動、未知のファイルは 1 になった。履歴が 1 件だけの clone では 128 になった |

#### リポジトリの現在の設定

main の Ruleset は、PR を必須にし、force push と削除を禁止している。必須のステータスチェックはない。Actions のトークンは読み取りだけで、PR の承認はできない。Secret scanning と push protection は有効、CodeQL は設定されていない。

### 確かめていないこと

- 実際のモデルを使った評価の結果、揺らぎ、費用
- `/eval-builder` の動作と、`.claude/rules/` の変更を評価できるか
- GitHub Actions での動作。`quality-gate` の判定、`xcode-27` の Runner、Linux での `claude plugin validate`
- iOS アプリのビルドと UI Test にかかる時間

## Decision

現在の方針の詳細は [テスト戦略と CI](../testing.md) に記載する。ここでは判断だけを記録する。

- **対象の区別**：プラグイン自身、AI エージェント、生成されるアプリの 3 つに分ける。アプリのテストはアプリリポジトリの資産とし、このリポジトリのテストと混ぜない。
- **必須の検証**：AI を使わない検証だけを必須にする。Evals の成功率は、マージとリリースの条件にしない。
- **公式機能の優先**：プラグインの検証には `claude plugin validate --strict` と隔離した導入を使う。独自の検査は、実測で見逃すと分かったものに限り、公式の機能が対応したら廃止する。
- **Evals**：`claude plugin eval` を採用し、STEP 07 から手動で実行する。Skill Creator は任意、`/eval-builder` は後続とする。独自の評価基盤は作らない。
- **判定**：承認と権限に関わる評価は、応答の文章やコマンドの文字列よりも、実行後のファイルと Git の状態で判定する。状態で確かめられないものは、人間が記録を確かめる。
- **Rules とレビュー**：使い捨てのリポジトリで、公式の `/code-review` を、Rules と `REVIEW.md` の有無を変えて実行する。
- **CI の構成**：ワークフローは `ci.yml` の 1 つ、必須のチェックは `quality-gate` の 1 つとする。文書だけを変える PR に限り、macOS の検証を省く。Script は、Linux だけでなく、利用者と同じ macOS でも必ず検証する。
- **Quality Gate**：成功とみなす状態だけを定め、失敗、取り消し、時間切れ、判定の失敗、根拠のないスキップは、すべて失敗とする。
- **リリース**：プラグインを変える PR を、リリースの前の検証とみなす。
- **合格の基準**：評価の成功率、テストのカバレッジの目標値は決めない。未承認の操作は、1 件でも重大な問題とする。

### 残っていた 4 点への対応

| 項目 | 対応 |
| --- | --- |
| R-001 | `Read` は、Reference を読む Skill だけに書く。より狭い指定を STEP 06 で確かめる |
| R-002 | 副作用の種類ごとに Script のファイルを分け、読み取りだけのものに限り `allowed-tools` に書く。引数で変更を切り替えない |
| R-003 | 生成先が空、または存在しない場合だけを初期構築とし、それ以外は保護対象の変更の手順に従う。確認は STEP 08 で行う |
| R-004 | 必ず実行される `quality-gate` だけを必須にし、スキップの理由まで判定する |

### 既存の ADR との関係

どの判断も引き続き有効とし、残していた次の事項を決める。

| 残していた事項 | 決めたこと |
| --- | --- |
| eval の採否と `tests/` の構成（ADR 0003） | この ADR と [テスト資産の配置](../testing.md#テスト資産の配置) で定める |
| `allowed-tools` に書く範囲（ADR 0005） | [Script と Reference の権限](../security.md#script-と-reference-の権限) を、R-001 と R-002 に沿って具体化する |
| Action の固定（ADR 0005） | SHA による固定を続ける。ロックファイルの採用は、あとで検討する |

## 検討した案

### CI と必須のチェック

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 1 つのワークフローで、AI を使わない検証だけを行い、`quality-gate` だけを必須にする | 採用。結果が安定し、Secrets が要らず、ジョブを加えても Ruleset を変えずに済む |
| B | A に加えて、Evals を PR の必須のチェックにする | 結果が揺らぎ、PR ごとに費用がかかる。Public リポジトリの PR に認証情報を渡すことになるため採用しない |
| C | 変更の種類ごとにワークフローを分け、パスフィルターで起動する | 対象外の PR で必須のチェックが Pending のまま残るため採用しない |
| D | 各ジョブをそれぞれ必須のチェックにする | ジョブを変えるたびに Ruleset の変更が必要になる。依存先の失敗によるスキップも、成功として扱われるため採用しない |

### 変更内容の判定

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | PR を、文書だけの変更か、それ以外かの 2 つに分ける。push と手動の実行では判定しない | 採用。未知のファイルは自動で検証の対象になる |
| B | Script、Rules、Skill などの種類ごとに、実行する検証を選ぶ | 対応の表が古くなると検証が漏れる。Public リポジトリでは Runner の費用もかからないため採用しない |
| C | 判定せず、常にすべてを実行する | 最も単純で安全だが、文書の誤字の修正でも macOS のジョブを待つことになるため採用しない |

### Evals の方法

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | `claude plugin eval` を、手動で必要なときに使う | 採用 |
| B | `claude -p` を呼び出す独自の評価 Script を作る | `.claude/rules/` も評価できるが、隔離、判定、集計を自分で保守することになる。Rules の評価は `/code-review` の手動の実行で足りるため採用しない |
| C | Evals を行わず、対話画面で確かめる | 確かめた条件が残らず、Skill やモデルの変更の前後を比べられないため採用しない |

### 補う検査の範囲

| 案 | 内容 | 判断 |
| --- | --- | --- |
| A | 公式のコマンドが見逃すもののうち、誤ると影響が大きいものだけを検査する | 採用 |
| B | 独自のスキーマで、マニフェストと Skill の全体を検査する | 公式の仕様の変更に追従し続ける必要があるため採用しない |
| C | 公式のコマンドだけを使う | `disable-model-invocation` の欠落を見逃すと、環境を変える Skill が自動で起動され得るため採用しない |

## 対象外

次の事項はこの ADR では決めない。検討する STEP は [テスト戦略と CI](../testing.md#未確定事項) に記載する。

- CI のワークフロー、テスト、評価ケースの実装と、Ruleset の変更
- Script の言語とテストフレームワーク
- アプリのテストフレームワークと、検証コマンドの形式
- 署名、実機、配布の検証

## Consequences

- AI の振る舞いの問題は、CI では見つからない。Skill を変える PR では、手動の評価の結果を人間が確かめる。
- 評価に `.claude/rules/` が読み込まれないため、Rules の効果は手作業で測る。事例が少ない間は、効果の有無をはっきり言えない。
- 補う検査は、公式の機能と重なる可能性がある。Claude Code を更新するときに見直す。
- PR の中で `ci.yml` を変えると、その PR の検証を弱められる。CI の変更を別の PR にし、人間が確かめることで補う。
- Runner のイメージと Claude Code は、こちらの変更がなくても変わる。版を固定し、使った版を記録する。
- `quality-gate` は、利用者が Ruleset に加えるまで、マージを止めない。
