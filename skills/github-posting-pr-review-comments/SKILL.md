---
name: github-posting-pr-review-comments
description: Posting line-specific review comments to a GitHub Pull Request with GitHub CLI and GraphQL. Covers creating a new inline review thread, submitting the auto-generated pending review, and verifying the posted comment. Use when writing a PR review comment on a specific changed line; use github-replying-to-pr-threads for replies to existing threads.
metadata:
  version: "1.0"
---

# GitHub PR 行指定レビューコメントの投稿

PR の該当コード行へレビューコメントを投稿する手順。新規スレッドの作成から、自動生成された pending レビューの提出、物理確認までを扱う。

既存スレッドへの返信は `github-replying-to-pr-threads` を使う。本文のラベル付けは `labeling-review-comments` を参照する。

## 基本原則

- GitHub CLI (`gh`) を優先する。GraphQL では必要なプロパティだけを抽出する。
- 提出済みレビューは API で削除できない。「最後に全体レビューを削除して行指定へ置換する」手順は組まない。行指定で残したいなら、最初からこの手順で投稿する。
- 本文は Conventional Comments のラベルを先頭に置き、末尾に署名を付ける。
- 投稿前に、対象行が PR 差分の RIGHT 側に存在することを確認する。

## 手順

### 1) 対象行の確認

ローカルの head コミットで対象ファイルを読み、行番号の中身を確認する。続いて差分のハンクヘッダで、その行が追加行（RIGHT 側）に含まれることを確認する。

```bash
git diff <base>..HEAD -- <file>
```

`@@ -a,b +c,d @@` の `c` から `c+d-1` までが RIGHT 側の行番号だ。対象行がこの範囲外なら、行指定コメントは投稿できない。

### 2) PR の node ID 取得

```bash
gh api graphql -f query='
query {
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: N) {
      id
      headRefOid
    }
  }
}'
```

`id` が `PR_...` 形式の node ID だ。`headRefOid` は差分の倍率確認に使う。後出の mutation では `headRefOid` を渡さない。

### 3) 本文ファイルの準備

本文は一時ファイルへ書き出す。改行、バッククォート、日本語を含む本文をシェル引数へ直接埋め込まない。

```md
todo (non-blocking): 所見の要約

詳細をここに書く。Severity と Frequency を明記する。

:robot: Commented by <実際の AI 名>
```

`<実際の AI 名>` はプレースホルダーだ。投稿時に実名へ置換する。プレースホルダーのまま投稿しない。

### 4) スレッドの作成

```graphql
mutation($prId: ID!, $path: String!, $line: Int!, $body: String!) {
  addPullRequestReviewThread(input: {
    pullRequestId: $prId
    path: $path
    line: $line
    side: RIGHT
    body: $body
  }) {
    thread {
      id
      path
      line
      comments(first: 1) { nodes { url databaseId } }
    }
  }
}
```

`commitOid` は渡さない。現行スキーマの `AddPullRequestReviewThreadInput` はこの引数を受け付けない。head 側の行指定は `side: RIGHT` で決まる。

`thread.url` は存在しない。URL は `comments(first: 1) { nodes { url } }` から取得する。

リクエスト JSON は `jq` で組み立て、ファイル本文は `--rawfile` で注入する。

```bash
MUT='mutation($prId: ID!, $path: String!, $line: Int!, $body: String!) { addPullRequestReviewThread(input: {pullRequestId: $prId, path: $path, line: $line, side: RIGHT, body: $body}) { thread { id path line comments(first: 1) { nodes { url databaseId } } } } }'

jq -n \
  --arg query "$MUT" \
  --arg prId 'PR_...' \
  --arg path 'path/to/File.kt' \
  --argjson line 133 \
  --rawfile body body.md \
  '{query: $query, variables: {prId: $prId, path: $path, line: $line, body: $body}}' \
  > req.json

gh api graphql --input req.json \
  --jq '{thread: .data.addPullRequestReviewThread.thread, errors: .errors}'
```

`errors` が `null` であることを確認する。

### 5) pending レビューの提出

`pullRequestReviewId` を渡さずにスレッドを作成すると、GraphQL がコンテナとなる新規レビューを自動生成する。初期状態は `PENDING` で、作成者以外には可視化されない。そのため `submitPullRequestReview` での提出が実質必須だ。

PENDING レビューの確認:

```bash
gh api graphql -f query='
query {
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: N) {
      reviews(first: 10, states: PENDING) {
        nodes { databaseId id state }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviews.nodes[] | {databaseId, id, state}'
```

提出:

```graphql
mutation($reviewId: ID!) {
  submitPullRequestReview(input: {pullRequestReviewId: $reviewId, event: COMMENT}) {
    pullRequestReview { id state }
  }
}
```

```bash
gh api graphql \
  -f query='mutation($reviewId: ID!) { submitPullRequestReview(input: {pullRequestReviewId: $reviewId, event: COMMENT}) { pullRequestReview { id state } } }' \
  -f reviewId='PRR_...'
```

`event` は `COMMENT` 固定だ。`APPROVE` でも `CHANGES_REQUESTED` でもない。応答の `state` が `COMMENTED` になれば提出成功だ。

### 6) 物理確認

```bash
gh api graphql -f query='
query {
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: N) {
      reviews(first: 10) {
        nodes { databaseId id state bodyStart: body }
      }
      reviewThreads(first: 20) {
        nodes {
          id
          path
          line
          isResolved
          comments(first: 1) {
            nodes { databaseId url authorLogin: author { login } bodyStart: body }
          }
        }
      }
    }
  }
}' --jq '.data.repository.pullRequest | {
  reviews: [.reviews.nodes[] | {databaseId, state, bodyStart: .bodyStart[0:40]}],
  threads: [.reviewThreads.nodes[] | {
    id, path, line, isResolved,
    author: .comments.nodes[0].authorLogin.login,
    url: .comments.nodes[0].url
  }]
}'
```

次を確認する。

- 対象スレッドが指定どおりの `path` と `line` に存在する
- `isResolved` が `false`
- 投稿者の `author.login` が意図したアカウント
- `url` が `#discussion_r<REST コメント ID>` 形式
- `bodyStart` が Conventional Comments ラベルで始まる
- 自動生成されたレビューの `state` が `COMMENTED`

## 落とし穴

| 事象 | 対処 |
|---|---|
| 提出済みレビューを削除しようとして `Can not delete a non-pending pull request review` が返る | 仕様どおり。削除は pending レビューにしか効かない。最初から行指定で投稿する |
| `InputObject 'AddPullRequestReviewThreadInput' doesn't accept argument 'commitOid'` | `commitOid` を削除する。現行スキーマに存在しない |
| `Field 'url' doesn't exist on type 'PullRequestReviewThread'` | `comments(first: 1) { nodes { url } }` から取得する |
| `Field 'pullRequest' doesn't exist on type 'DeletePullRequestReviewPayload'` | `deletePullRequestReview` の戻り値フィールドは `pullRequestReview` |
| 作成直後のレビューが `PENDING` で他人に見えない | `submitPullRequestReview(event: COMMENT)` で提出する |
| GraphQL へ jq 構文を混ぜて構文エラーになる | GraphQL 側では `authorLogin: author { login }` のようなエイリアスを使う |
| `Variable $owner of type String! was provided invalid value` | 宣言した変数をすべて `-f name=value` で渡す。単発実行なら変数宣言せずリテラル埋め込みが安全 |
| 本文の改行やバッククォートで JSON が壊れる | `jq --rawfile body file.md` で注入する |
| 投稿成否が不明 | `--jq '{..., errors: .errors}'` で `errors: null` を確認する |

## 未検証事項

次は実行していないため、記載するなら未検証と明記する。

- `addPullRequestReviewThread` の `pullRequestReviewId` 指定による既存レビューへのスレッド追加
- REST `PUT /repos/{owner}/{repo}/pulls/{n}/reviews/{id}` による提出済みレビュー本文の書き換え
- `originalCommitOid` / `originalLine` 系の引数
- `subjectType` / `subject` 指定
- `GitObjectID` 型が他の入力で有効かどうか
- `reviews(first: 10)` / `reviewThreads(first: 20)` を超える件数でのページング

## 禁止事項

- 削除を前提とした手順を組まない。
- 本文のシェルエスケープを手書きしない。
- スキーマ検証エラーを無視して再投稿しない。まずエラー原因を特定する。
