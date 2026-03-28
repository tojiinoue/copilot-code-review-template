# GitHub Copilot Code Review Agent Template

このワークスペースには、GitHub Copilot 用のコードレビューエージェントのひな形を配置しています。

## 主要ファイル

- `.github/agents/code-reviewer.agent.md`
- `.github/skills/code-review/SKILL.md`
- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`

## まずやること

1. 実プロジェクトのコードをこのリポジトリに置く
2. `.github/instructions/*.instructions.md` の generic な部分を実案件ルールに置き換える
3. 事故になりやすい観点を `.github/instructions/*` の `コードレビューで必ず指摘する内容` に追加する
4. 要件書や設計書の置き場所を決め、`Review --spec <path>` でレビューできるようにする

## Copilot での使い方

- `code-reviewer` エージェントを選択する
- 例:
  - `Review current changes`
  - `Review src/foo.ts`
  - `Review --base main --branch feature/bar`
  - `Review --spec docs/requirements/example.md`

## cc-sdd との併用

- `/kiro-spec-impl {feature} [tasks]` で実装
- その差分を `code-reviewer` でレビュー
- 指摘を反映したら `/kiro-validate-impl {feature}` で仕様整合を確認
- validate で修正が入ったら、再度 `code-reviewer` に戻す
- `code-reviewer` と `validate-impl` の両方が通った状態を完了とする

役割分担:

- `code-reviewer`: 差分品質、影響範囲、プロジェクト固有ルール、一般的な不具合観点
- `validate-impl`: requirements / design / tasks に対する仕様整合

## このひな形の狙い

- 差分だけでなく、ファイル全体の整合性と影響範囲も見る
- 一般論ではなく、プロジェクト固有ルールをレビューに反映する
- ノイズを減らし、修正可能な指摘だけを返す
- `origin/<base>...origin/<branch>` や `HEAD` など、レビュー中の差分基準を明示して一貫して使う
- `[必須]` はルール該当タグとして扱い、重大度は実害ベースで判定する
- 可能なら非破壊な type-check / test / lint を併用して誤検知を減らす
