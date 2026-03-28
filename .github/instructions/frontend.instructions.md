---
applyTo: "frontend/**/*.{ts,tsx,js,jsx,vue},src/**/*.{ts,tsx,js,jsx,vue}"
---

# Frontend Review Rules

## Project Customization Notes

- Narrow `applyTo` once the actual frontend directories and framework are fixed.
- Add framework-specific guidance for React, Vue, Svelte, Angular, or mobile stacks used by the project.
- Encode project rules for state management, API hooks, design system usage, analytics, and accessibility expectations.

## Focus Areas

- Check loading, empty, error, and retry states.
- Verify user input handling, optimistic updates, and rollback behavior.
- Confirm API contract changes are reflected in UI state, rendering, and form validation.
- Look for accessibility regressions in semantics, labels, keyboard usage, and focus management.

## コードレビューで必ず指摘する内容

以下に該当する場合は、コードレビューで必ず指摘してください。

- API レスポンスの nullability や optional 項目を考慮せず、実行時エラーの可能性がある
- 非同期処理の失敗時にユーザーへ適切な状態表示や復旧導線がない
- 権限制御や表示条件の変更により、本来見えてはいけない UI や操作が露出している
- フォームや画面の仕様変更に対して入力検証や送信 payload が追従していない
- 一覧や詳細表示で key、依存配列、購読解除、リソース解放の不備により不整合やリークが起きうる

## Project-Specific Frontend Rules To Add

- 例: Container と Presentational の責務を分離する
- 例: 直接 fetch せず共通 API client を使う
- 例: Feature flag 配下の UI は無効時の導線も維持する
- 例: Form 送信時は二重送信防止と失敗時リトライ導線を必須にする
