# ロードマップ

次の順序で段階的に設計・実装する。各 STEP の詳細は着手時に決める。目的とスコープは [ビジョンとスコープ](vision.md) を参照する。

| STEP | 内容 | 状態 |
| --- | --- | --- |
| 00 | Marketplace・Plugin の枠組み | 完了 |
| 01 | 目的・スコープの定義 | 完了 |
| 02 | 全体アーキテクチャ設計 | 完了 |
| 03 | Skill の責務・インターフェース設計、Rules の設計 | 完了 |
| 04 | セキュリティ・権限設計 | 完了 |
| 05 | テスト戦略・CI 設計 | 完了 |
| 06 | Plugin の共通基盤実装 | 未着手 |
| 07 | 開発環境セットアップ機能 | 未着手 |
| 08 | アプリ生成機能 | 未着手 |
| 09 | 機能開発・検証機能 | 未着手 |
| 10 | GitHub 連携機能 | 未着手 |
| 11 | Simulator・実機確認機能 | 未着手 |
| 12 | 品質保証・レビュー機能 | 未着手 |
| 13 | 配布・リリース機能 | 未着手 |
| 14 | 継続的な保守機能 | 未着手 |

状態は、その STEP の成果と同じ変更で更新する。

STEP 07 以降の「機能」は、独自の Skill を意味しない。公式機能と既存のプラグインで足りるかを先に確かめ、足りない部分だけを補う（[Skill カタログ](skills.md)）。STEP 05 の時点で、次のように見込んでいる。

| STEP | 主な作業 |
| --- | --- |
| 06 | 適用範囲の判定。プラグインの CI と最初のテスト。Script の共通の作り方。GitHub から導入した環境での、Script と Reference の権限の確認 |
| 07 | `setup-environment` の実装と、最初の評価ケース |
| 08 | `create-app` の実装、最初の Rules と `REVIEW.md` の雛形、アプリに置く権限の設定と検証コマンドの作成。生成からビルドまでの E2E テスト |
| 09 | iOS アプリでの `/run`・`/verify` の検証と、起動・検証の手順の整備。機能開発に関わる Rules の追加 |
| 10 | PR と Git の運用に関わる Rules の追加。アプリの CI と GitHub の設定、[保護レベル](security.md#保護レベル) の確認方法 |
| 11 | Apple の `xcode` プラグインの検証と、実機の操作の権限。足りない場合だけ `run-device` を実装する |
| 12 | `/code-review` で使う Rules の拡充と、検出の効果の確認。独自のレビュー機能は作らない |

## これまでの経緯

- STEP 00 は、[ADR 0001](adr/0001-consolidate-into-plugin.md) の段階 1 として実施した（[PR #1](https://github.com/shiba-tt/ios-dev-plugins/pull/1)）。
- ADR 0001 の段階 2〜5 は [ADR 0002](adr/0002-plugin-first-architecture.md) で取りやめ、このロードマップの STEP 02〜14 に置き換えた。
- STEP 01 の成果は、[ビジョンとスコープ](vision.md)、このロードマップ、ADR 0002 である。
- STEP 02 の成果は、[アーキテクチャ](architecture.md) と [ADR 0003](adr/0003-plugin-component-architecture.md) である。
- STEP 03 の成果は、[Rules](rules.md)、[Skill カタログ](skills.md)、[ADR 0004](adr/0004-official-first-and-rules-driven.md) である。当初は独自の Skill を 9 種類作る案だったが、公式機能を優先する方針に改めた。
- STEP 04 の成果は、[セキュリティと権限](security.md) と [ADR 0005](adr/0005-security-and-permission-model.md) である。STEP 03 のレビューで残った 4 点も、ここで解消した。
- STEP 05 の成果は、[テスト戦略と CI](testing.md) と [ADR 0006](adr/0006-testing-and-ci-strategy.md) である。実装する項目は [後続の STEP への引き継ぎ](testing.md#後続の-step-への引き継ぎ) にまとめた。
