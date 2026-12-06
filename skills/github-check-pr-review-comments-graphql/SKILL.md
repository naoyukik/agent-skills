---
name: github-check-pr-review-comments-graphql
description: Analyzing GitHub Pull Request review comments and managing follow-up tasks. This skill utilizes GraphQL to efficiently fetch review comments and categorizes them into critical fixes, future improvements, or out-of-scope items. Use when a PR has received feedback and the suggestions must be triaged systematically and tracked in Conductor.
metadata:
  version: "1.1"
  required-skills:
    - https://github.com/naoyukik/agent-skills/tree/main/skills/labeling-review-comments
---

# steps
- name: Review PR Comments
  description: GitHub Copilot のプルリクエストレビューコメントを確認し、必要な修正や改善を特定します。
- name: Document Changes
  description: 変更内容をドキュメント化し、将来の参考のために記録します。

# レビューコメントの取得方法 (GitHub-Efficiency)
情報の正確な取得とコンテキスト（トークン）効率を最大化するため、以下の手順で GraphQL を使用してください。

1. **リポジトリと PR 番号の確定**: ユーザー指定があればそのリポジトリと PR 番号を使う。指定がない場合は `git remote get-url origin` から owner と name を取得する。いずれも特定の値に固定しない。PR 番号が不明な場合はユーザーへ確認する。

2. **スレッド単位での取得**: `reviewThreads(first: 100)` を主経路とし、スレッド ID、位置、解決状態、コメント本文と作成者を取得する。レビュー本体の state は `reviews(first: 100)` から取得してよい。

```bash
gh api graphql -f query='
  query($owner: String!, $name: String!, $pr: Int!, $after: String) {
    repository(owner: $owner, name: $name) {
      pullRequest(number: $pr) {
        reviews(first: 100) {
          nodes { state }
        }
        reviewThreads(first: 100, after: $after) {
          pageInfo { hasNextPage endCursor }
          nodes {
            id
            path
            line
            side
            isResolved
            comments(first: 100) {
              nodes { databaseId id url body author { login } createdAt }
            }
          }
        }
      }
    }
  }' -f owner="$OWNER" -f name="$NAME" -F pr="$PR" -f after=""
```

3. **ページング**: `pageInfo.hasNextPage` が true の間、`endCursor` を `after` に渡して同じクエリを繰り返す。全スレッドを取得するまで続ける。

4. **内容確認**: `run_shell_command` の実行結果から、レビュー内容を直接確認してください。

# 重複排除（対応不要の判定）
取得したスレッドのうち、次に該当するものは「対応不要（既対応）」として扱い、分類対象から除外する。件数と理由を報告に明記する。

- `.inline-review-notes/<branch>.json` が存在する場合はそのファイル、存在しない場合は `.inline-review-notes/default.json` を読み、`resolvedAt` が非 null の項目に対応するスレッド。ファイルが存在しない場合は読み飛ばし、エラーとして扱わない。
- PR 上で `isResolved` が true のスレッド。
- 既に当該スレッドへ返信済みのスレッド。`comments` に対応者の返信が含まれるものを指す。

# レビューコメントの報告
レビューコメントを取得したら、ユーザーに以下のフォーマットで報告してください。
> **【PR Review Comments】**
> - **Total Comments**: `X` 件のレビューコメントが見つかりました（うち既対応 `Y` 件）
> - **Comments Summary**:
> - 1. `コメント内容1` - 指摘内容の概要
> - 2. `コメント内容2` - 指摘内容の概要
> - **分類結果と根拠**: 分類ごとの件数と、判定根拠を簡潔に記述する

# 妥当性やスコープの吟味
レビューコメントの内容を吟味し、実装すべき修正点や改善点を特定してください。必要に応じて、ユーザーに確認を取ることも検討してください。
また、指摘を「今回のPRの変更が影響を及ぼし、今回のPRで必須なもの」と「将来的な改善（別タスク）に回すべきもの」に明確に切り分けます。切り分けは後続の `分類と対応方針` を参照。
吟味した結果、トータル的に実装する必要がないと判断すれば、その旨をユーザーに報告してください。

## 分類と対応方針
レビューコメントを以下のカテゴリに分類し、対応方針を決定せよ。
1.  Critical / Safety: セキュリティ、クラッシュ、安全性、コンパイル警告に関わるもの。
    -> Action*: 今回のPRで必ず修正する。
2.  Bug Fix: PRの機能が正しく動作しない原因となるもの。
    -> Action*: 今回のPRで修正する。
3.  Refactoring / Design: 設計の美しさ、カプセル化、将来の拡張性に関するもの。
    -> Action*: 今回は修正せず、"Future Ticket" として起票する。
4.  Optimization: パフォーマンス改善（現状でボトルネックでない場合）。
    -> Action*: 今回は修正せず、"Future Ticket" として起票する。
5.  Nitpick: 些細な指摘（スコープ外のエッジケースなど）。
    -> Action*: 原則として無視、または丁重に断る。ただし docs の誤字脱字のような極めて軽微な修正である場合は対応も考える。

上記の分類に加え、`labeling-review-comments` の Conventional Comments を参照して次を付与する。

- **ラベル**: `nitpick` / `suggestion` / `issue` / `todo` / `question` / `thought` / `chore` / `note` から 1 つを選ぶ。1 コメントにつき 1 つとする。
- **デコレーション**: 重大度（Critical / High / Medium / Low）と発生頻度（高 / 中 / 低）のマトリクスにより `blocking` / `non-blocking` を決める。Critical は頻度に関わらず blocking とする。
- **頻度の実測**: 発生頻度は grep または IDE の参照検索で実測する。推測で決めてはならない。該当箇所を列挙し、根拠として記録する。

# 後続スキルへの受け渡し
分類結果に応じて、次のスキルへ受け渡す。

- **返信**: `github-replying-to-pr-threads`。スレッド ID を特定して返信する。
- **行指定の新規投稿**: `github-posting-pr-review-comments`。
- **後回しの Issue 登録**: `github-creating-issues`。登録の可否を必ずユーザーへ確認し、承認なしに起票しない。
- **Conductor のタスク化**: `conductor-implement`。進行中のトラックがある場合はその plan を更新し、なければ新規トラックを作成する。

# タスク管理

タスクを忘れずに実行できるように、Conductorのtrackにタスクを追加してください。
現在進行中のtrackがある場合はそこに追加。アーカイブされている場合等で現在進行中のtrackが存在しない場合、新規にtrackを作成してください。後回しの Issue はユーザーの承認を確認してから登録します。

# 終了
タスク管理まで完了したら、実装は行わずにこのスキルを終了してください
