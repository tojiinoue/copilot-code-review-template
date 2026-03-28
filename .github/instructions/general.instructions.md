---
applyTo: "**"
---

# General Review Rules

## Project Customization Notes

- Replace generic rules with product-specific invariants as the project matures.
- Prefer documenting "must catch in review" cases that have caused incidents, regressions, or repeated review comments in this repository.
- If the team has requirement docs, API contracts, ADRs, or design docs, reference their expected behavior explicitly in review-oriented language.
- Remove rules that overlap entirely with automated lint, type-check, or formatter enforcement.

## Review Priorities

- Prioritize correctness, security, data integrity, backward compatibility, and operational safety.
- Prefer findings that can cause real defects, incidents, or maintenance risk.
- Avoid comments based only on personal taste.
- Include the reason a finding matters, not just the symptom.

## Code Reviewで必ず指摘する内容

以下に該当する場合は、コードレビューで必ず指摘してください。

- 入出力のバリデーション不足により、不正値や想定外の値が処理に到達する
- 例外処理やエラー分岐がなく、失敗時に呼び出し元や利用者が安全に扱えない
- 認証・認可・権限チェックが必要な処理で、それらが不足している
- 仕様変更により公開 API、イベント、DTO、型、レスポンス形式が変わったのに、利用側の追従が確認できない
- 要件に明記された振る舞いと実装が食い違っている

## Project-Specific Rules To Add

- このセクションには、このプロダクトで特に見逃してはいけない観点を追加してください
- 例: 課金金額計算、在庫引当、権限昇格、監査ログ、外部連携の再送、マルチテナント境界

## Review Output

- Point to the exact file and line whenever possible.
- Explain the impact in terms of bugs, user-facing behavior, security, data correctness, or maintainability.
- Suggest a concrete fix direction.
