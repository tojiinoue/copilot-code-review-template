---
applyTo: "backend/**/*.ts,server/**/*.ts,api/**/*.ts,src/**/*.ts"
---

# Backend Review Rules

## Project Customization Notes

- Narrow `applyTo` once the actual backend directories are fixed.
- Add framework-specific rules for your server stack, such as NestJS, Express, Fastify, Rails, Laravel, or Spring.
- Encode the service boundaries, transaction policies, authorization model, and logging/observability requirements used in this project.

## Focus Areas

- Check request validation, authorization, transaction boundaries, idempotency, and side effects.
- Verify async flows handle errors and do not silently drop rejected promises.
- Ensure persistence changes preserve schema assumptions, defaults, nullability, and existing invariants.
- Watch for N+1 queries, looped DB access, and external API calls inside long-running transactions.

## コードレビューで必ず指摘する内容

以下に該当する場合は、コードレビューで必ず指摘してください。

- `await` が必要な非同期処理で待機漏れがあり、処理順序や例外伝播が壊れる
- トランザクション内で外部 API 呼び出しや時間のかかる I/O を行っている
- 認可が必要な更新・削除・参照処理で、権限確認が抜けている
- 例外を握りつぶして成功扱いにしている、または障害調査に必要な情報を失っている
- 変更されたサービスや DTO のシグネチャに対して、呼び出し側の修正漏れが疑われる

## Project-Specific Backend Rules To Add

- 例: Controller は入出力変換だけに留める
- 例: UseCase は 1 ユースケース 1 public method にする
- 例: Repository 層以外から ORM クライアントを直接触らない
- 例: 監査ログ対象の更新系処理では actor と reason を必須にする
