---
applyTo: "**/prisma/**/*.ts,**/prisma/schema.prisma,**/migrations/**,db/**/*.sql"
---

# Database Review Rules

## Project Customization Notes

- Add rules for the actual migration tool and ORM used by the repository.
- Document operational expectations such as online migration patterns, backfill phases, and rollout sequencing.
- Include table- or domain-specific invariants that must never be broken.

## Focus Areas

- Validate schema evolution, nullability, defaults, indexes, constraints, and migration safety.
- Check data backfills, compatibility with existing records, and rollback considerations.
- Confirm destructive operations are guarded and scoped correctly.

## コードレビューで必ず指摘する内容

以下に該当する場合は、コードレビューで必ず指摘してください。

- 既存データに対して不整合を起こす可能性がある nullability 変更や制約追加がある
- インデックスが必要な検索条件や結合条件を追加しているのに、性能面の配慮が見当たらない
- マイグレーションが本番データ量を考慮しておらず、長時間ロックや障害の可能性がある
- 削除・更新処理の条件が広すぎて、想定以上のデータを書き換える危険がある

## Project-Specific Database Rules To Add

- 例: ENUM 追加時はアプリ側の分岐とバッチ処理も同時に更新する
- 例: 金額や集計テーブルは decimal 精度と丸め規則を固定する
- 例: 論理削除テーブルでは一意制約と検索条件に `deleted_at` を考慮する
