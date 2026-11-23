---
description: Creates or updates GitLab issues with glab using Japanese title and body templates. Use when managing issues under these conventions.
metadata:
    version: "1.1"
name: gitlab-create-issue
---
# GitLab Issue作成ガイドライン

## タイトル形式

```
type: 日本語での簡潔な説明
```

接頭辞（type）は半角小文字とする。

## Type一覧

| Type | 用途 |
|------|------|
| `feat` | 新機能の追加 |
| `fix` | バグ修正 |
| `refactor` | リファクタリング（機能変更を伴わないコードの整理・改善） |
| `style` | コードの意味に影響しない修正（空白、フォーマット等） |
| `docs` | ドキュメントの更新 |
| `test` | テストの追加・修正 |
| `chore` | ビルドプロセスやツール、依存ライブラリの更新 |

## 内容テンプレート

```markdown
## 背景・目的 (Background / Purpose)

なぜこの作業が必要なのか、現状の課題は何かを記述する。
関連する設計指針やガイドラインがある場合は明記する。

## タスク (Tasks)

- [ ] 具体的な作業1
- [ ] 具体的な作業2
- [ ] 具体的な作業3

## ゴール (Goal)

どのような状態になれば、この Issue を「完了（Closed）」とみなすことができるかを定義する。
```

## 運用ルール

- **適切な粒度**: 1つのIssueで扱う範囲を大きくしすぎない。多岐にわたる場合は分割を検討
- **リファクタリングの根拠**: `refactor` Issueでは、どのコード規約やアーキテクチャ方針に基づいた変更なのかを明示
- **透明性**: 思考過程や途中の気付きはIssueのコメント欄に随時記録

## 対象リポジトリの自動検出

`glab` はカレントディレクトリの git リモートから対象リポジトリを自動検出する。リポジトリ名・ユーザー名をハードコードしてはならない。

```powershell
git remote get-url origin
# 例: https://gitlab.com/<GROUP>/<REPO>.git
```

別リポジトリを操作する場合のみ `-R` フラグで指定する（`glab issue create -R OWNER/REPO ...`）。

## GitLab CLI (glab) による Issue 作成時の注意点

PowerShell 環境から `glab issue create` や `glab issue update` を使用して Issue の本文を作成・更新する場合、ヒアドキュメントを利用することが推奨される。
その際、Markdown内のインラインコード（バッククォート `` ` ``）がPowerShellのエスケープ文字として解釈され消失してしまうのを防ぐため、**必ずシングルクォートのヒアドキュメント（`@' ... '@`）を使用すること。**

**正しい例:**
```powershell
$body = @'
## ゴール (Goal)
- `vte::Perform` の `osc_dispatch` を実装すること
'@
$body | Out-File -Encoding UTF8 temporary.local\issue_body.md
glab issue create --title "feat: xxx" --description-file temporary.local\issue_body.md
```

`--description-file` は `-` を指定することで標準入力からも読み取れる（`cat description.md | glab issue create -t "title" --description-file -`）。
オプションの要否は `glab issue create --help` で確認すること。

## GitLab 固有の仕様差

- Issue の識別子はプロジェクト内の IID（内部番号）であり、`#番号` 形式で参照する
- `glab issue create --linked-issues <IID>` と `--link-type`（`relates_to` / `blocks` / `is_blocked_by`）で、作成と同時に issue リンクを張れる。child/parent 階層リンクは API 非対応（詳細は `gitlab-sub-issue-linker` を参照）
- 認証は `glab` の設定（`GITLAB_TOKEN` または `glab auth login` の保存済み認証）に依存する。トークンを本文やコマンドに埋め込まないこと

## 有料プラン限定のパラメータ

GitLab の Issue 関連 API は、プランにより利用できるパラメータが異なる。一次情報は GitLab Docs の Issues API（`https://docs.gitlab.com/api/issues/`）および Linked issues（`https://docs.gitlab.com/user/project/issues/related_issues/`）。

| パラメータ | 意味 | glab のフラグ | 必要プラン |
| :--- | :--- | :--- | :--- |
| `assignee_ids` | 複数ユーザーへのアサイン | `--assignee`（複数指定） | Premium / Ultimate |
| `epic_id` / `epic_iid` | エピックへの紐付け | `--epic` | Premium / Ultimate |
| `weight` | Issue の重み | `--weight` | Premium / Ultimate |
| `iteration_id` / `iteration_title` | イテレーションの割り当て | （glab 非対応） | Premium / Ultimate |
| `health_status` | ヘルスステータス | （glab 非対応） | Ultimate |
| `link_type=blocks` / `link_type=is_blocked_by` | ブロック関係のリンク | `--link-type` | Premium / Ultimate |

注意点:

- `link_type=blocks` / `is_blocked_by` を Free プランで指定すると HTTP 403 `Blocked issues not available for current license` が返り、Issue 本体の作成後、リンク付与だけが失敗する。Free プランでは `relates_to`（デフォルト）のみ利用可
- `assignee_id`（単一アサイニー）は Free プランで利用可。`assignee_ids`（複数）のみ有料限定
- Free プランで依存関係（親子）を表現したい場合は、`relates_to` リンク + 両 Issue 本文への相互参照追記で代替する
