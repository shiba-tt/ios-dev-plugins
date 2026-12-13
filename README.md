# ios-dev-plugins

iOSアプリ開発用マーケットプレースです。Claude Code を活用したネイティブ iOS アプリ開発で、開発環境の構築から機能開発、品質保証、リリース、保守までを標準化・自動化する iOS Development Harness として、Claude Code プラグイン `ios-dev` を置きます。

## 現状

Plugin First の考え方に基づき、ゼロベースで設計しています。Claude Code の公式機能を優先し、足りない部分だけを独自に補います。`ios-dev` はまだプラグインの枠だけで、Skill も Rules も含みません。

- 目的、方針、スコープ：[ビジョンとスコープ](docs/vision.md)
- プラグインの構成と責務：[アーキテクチャ](docs/architecture.md)
- 開発規約の管理方法：[Rules](docs/rules.md)
- 独自 Skill と公式機能の分担：[Skill カタログ](docs/skills.md)
- AI に任せる操作と承認の方針：[セキュリティと権限](docs/security.md)
- 検証の方針と CI：[テスト戦略と CI](docs/testing.md)
- 進め方と進み具合：[ロードマップ](docs/roadmap.md)
- 設計判断の記録：[ADR](docs/adr/README.md)

## 導入

GitHub から導入します。

```sh
claude plugin marketplace add shiba-tt/ios-dev-plugins
claude plugin install ios-dev@ios-dev-plugins
```

### 開発中のプラグインを試す

手元のチェックアウトを棚として追加すると、未公開の変更を試せます。

```sh
claude plugin marketplace add <このリポジトリのパス>
claude plugin install ios-dev@ios-dev-plugins
```

棚の名前は手元でも GitHub でも `ios-dev-plugins` です。GitHub からの導入に切り替えるときは、手元の棚を削除してから追加し直します。

```sh
claude plugin marketplace remove ios-dev-plugins
claude plugin marketplace add shiba-tt/ios-dev-plugins
claude plugin install ios-dev@ios-dev-plugins
```

### 更新

GitHub から導入した環境は、`plugin.json` の `version` が上がったときだけ新しい版を取得します。最新の版にするには、棚とプラグインを更新し、Claude Code を再起動します。

```sh
claude plugin marketplace update ios-dev-plugins
claude plugin update ios-dev@ios-dev-plugins
```

## 変更するとき

- プラグインの中身（`plugins/ios-dev/` 以下）を変えて `main` に入れるときは、`plugins/ios-dev/.claude-plugin/plugin.json` の `version` を上げます。バージョンを書くのはこのファイルだけです。上げずに入れると、GitHub から導入した環境には届きません。`docs/` や README など、プラグインの外だけを変えるときは上げません。
- プラグインの説明文は `plugin.json` と `.claude-plugin/marketplace.json` の両方にあります。変えるときは両方をそろえます。
- 手元のチェックアウトを棚にしている場合は、`version` に関係なくファイルの変更がそのまま読み込まれます。GitHub から導入した場合の動作とは異なります。

## 構成

| パス | 内容 |
| --- | --- |
| `.claude-plugin/marketplace.json` | 棚（マーケットプレース）の定義 |
| `plugins/ios-dev/` | プラグイン `ios-dev` |
| `docs/vision.md` | 目的、方針、スコープ |
| `docs/architecture.md` | プラグインの構成、責務、依存関係 |
| `docs/rules.md` | Rules の形式、配置、更新方法 |
| `docs/skills.md` | 独自 Skill の一覧と、公式機能との分担 |
| `docs/security.md` | 操作の権限、承認、保護の方針 |
| `docs/testing.md` | テスト、評価、CI、品質基準の方針 |
| `docs/roadmap.md` | 開発の進め方と進み具合 |
| `docs/adr/` | 設計判断の記録 |
