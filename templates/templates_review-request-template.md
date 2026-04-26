# Review Request Template

## Reference Guides
- [ ] guides/review/ai-code-review-guide.md
- [ ] 必要に応じて、成果物リポジトリ側で参照しているガイドのパスまたはURLを書く

## Review Targets
- [ ] 課題文:
- [ ] 設計ドキュメント:
- [ ] README:
- [ ] ソースコード:
- [ ] テストコード:
- [ ] その他:

## Review Scope
今回レビューしてほしい範囲を記載する。

例:
- 設計全体
- API層とアプリケーション層の責務分離
- ドメインロジックと永続化境界
- テストしやすい構造になっているか

## Focus Areas
今回特に見てほしい観点を記載する。

例:
- 責務分離
- 変更容易性
- 命名
- 過剰設計の有無
- 状態遷移追加への耐性

## Constraints / Intentional Simplifications
今回、意図的に簡略化した点や制約を書く。

例:
- 1週間課題のため認証機能は省略
- 永続化はインメモリ実装
- UIは対象外
- ログ出力は最低限のみ

## Known Concerns
自分で気になっている点、悩んでいる点を書く。

例:
- Service に責務を集めすぎているかもしれない
- Repository 抽象化が過剰かもしれない
- バリデーションの置き場所に迷いがある

## Review Output Request
以下の形式でレビューしてください。

1. 総評
2. 良い点
3. 懸念点
4. 改善提案
5. 将来の変更要求に対して弱い箇所
6. 優先度つきアクション
7. 次回意識ポイント