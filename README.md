# ios-dev-plugins

iOSアプリ開発用マーケットプレースです。SwiftUI の iOS アプリを作成し、実機での確認まで進めるための Claude Code プラグイン `ios-dev` を置きます。

## 現状

移行中です。`ios-dev` はまだプラグインの枠だけで、Skill を含みません。テンプレートリポジトリ `shiba-tt/ios-app-template` の雛形と初期化の手順を、段階的にこのリポジトリへ移しています。方針と進め方は [ADR 0001](docs/adr/0001-consolidate-into-plugin.md) を参照してください。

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

- 変更を `main` に入れるときは、`plugins/ios-dev/.claude-plugin/plugin.json` の `version` を上げます。バージョンを書くのはこのファイルだけです。上げずに入れると、GitHub から導入した環境には届きません。
- プラグインの説明文は `plugin.json` と `.claude-plugin/marketplace.json` の両方にあります。変えるときは両方をそろえます。
- 手元のチェックアウトを棚にしている場合は、`version` に関係なくファイルの変更がそのまま読み込まれます。GitHub から導入した場合の動作とは異なります。

## 構成

| パス | 内容 |
| --- | --- |
| `.claude-plugin/marketplace.json` | 棚（マーケットプレース）の定義 |
| `plugins/ios-dev/` | プラグイン `ios-dev` |
| `docs/adr/` | 設計判断の記録 |
