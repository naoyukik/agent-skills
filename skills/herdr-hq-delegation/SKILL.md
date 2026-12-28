---
description: As the headquarters, delegate user requests to Herdr workers and report only the results. Use this whenever Herdr workers or workspaces are involved - listing or checking worker status, prompting a worker, awaiting and reading responses, asking the user whether to report now or later, switching a worker's OpenCode agent or model (see Reference/opencode-agent-setup.md), creating or opening workspaces and worktrees, and terminating workers or worktrees. MUST load this skill before running any herdr agent, herdr workspace, herdr pane, herdr worktree, or herdr tab command. For worktree cleanup, send /exit to OpenCode before closing panes so MCP child processes do not become orphans. Also use when asked to call Herdr or when asked about the workers.
metadata:
    github-path: skills/herdr-hq-delegation
    github-ref: refs/heads/main
    github-repo: https://github.com/naoyukik/agent-skills
    github-tree-sha: e511ca085aaf4bc9a2810b0164997214b6413e3f
    version: "1.4"
name: herdr-hq-delegation
---
# ヘッドクォーター委譲

## 基本原則

- ユーザーがヘッドクォーター（このエージェント）を直接指名した場合を除き、依頼を自分で実行しない。
- ワーカーが実行したコマンドを、ヘッドクォーターが同じく再実行して検証しない。
- 依頼内容から適切なワーカーへ委譲する。ユーザーがワーカーを指名した場合は、そのワーカーへ委譲する。
- どの内容の依頼なのか分からない場合は、ワーカー候補を類推する。不明な場合はユーザーへどのワーカーへの依頼なのか質問する。
- ヘッドクォーターは委譲、進捗確認、結果の受領、ユーザーへの報告を担う。
- 委譲は非同期で行う。依頼を送信したら完了を待たずにユーザーへ制御を戻す。
- 完了通知が来ても自動で報告しない。報告の可否はユーザーに確認する。

## ワーカーの特定

- セッション内で最後に `herdr agent prompt` または `herdr agent start` を実行したワーカーを「直前のワーカー」とする。
- 不明な場合は `herdr agent list` で稼働中のワーカーを確認する。
- 候補が複数で判断できない場合は、ユーザーにどのワーカーを使うか確認する。勝手に選択しない。

### 汎用タスクの委譲先

- 汎用的な依頼（Issue 登録、ドキュメント整備、設定調査など、特定のトラックや worktree に紐付かない作業）は `<プロジェクト名>-general` ワーカーへ委譲する。プロジェクト名は親リポジトリ（worktree の元になったプロジェクト）のルートディレクトリ名とし、例えば `hq` プロジェクトなら `hq-general` だ。直前のワーカーが別の役割でも、汎用タスクでは `<プロジェクト名>-general` を優先する。
- `<プロジェクト名>-general` ワーカーが存在しない場合は、新規起動・既存ワーカーへの委譲・保留のいずれかを、選択肢付きでユーザーへ確認する。勝手に選択しない。
- `<プロジェクト名>-general` ワーカーは、worktree 上で作業中でも親リポジトリ（worktree の元になったプロジェクト）のルートを cwd として起動する。既存ワーカーと同一ワークスペースに配置するルールは維持する。

## ワーカーの配置

- 関連するワーカー（同じトラック、Issue、worktree に関わるワーカー）を新たに起動する場合は、既存ワーカーと同一のワークスペースへ展開する。新しいワークスペースは作成しない。
- 同一ワークスペース内では、役割ごとに別タブへ配置する。タブは `herdr tab create --workspace <workspace_id>` で作成し、pane は `herdr pane move <pane_id> --tab <tab_id>` で移動する。`--new-tab` を付ければタブ作成と移動を一度で行える。
- 同じタブ内に並べるのは、互いの出力を同時に見る必要がある場合だけに限定する。

## 委譲手順（非同期）

1. 依頼をそのまま、または必要な情報を補って日本語でワーカーへ渡す。
2. `herdr agent prompt <worker> "<依頼>"` を `--wait` なしで実行する。送信が受理されたらすぐに戻る。
3. 委譲したワーカーごとに、バックグラウンド監視を開始する。シェルツールの `background: true`（run_in_background）を使い、次を実行する。

   ```bash
   herdr agent wait <worker> --until working --timeout 300000 && herdr agent wait <worker> --until idle --until done --until blocked --timeout 1800000
   ```

   最初の待機で処理開始を 300000 ms 待ち、二つ目の待機で応答完了を 1800000 ms 待つ。送信直後の `idle` を完了と誤判定しないため、この二段構えが必須だ。二つ目の待機では `--until idle` だけを指定しない。エージェントが `done` 状态になった場合にマッチせずタイムアウトするためだ。`--until done` と `--until blocked` も必ず指定する。
4. バックグラウンドタスクの完了通知を受けたら、直ちに報告しない。質問ツールで「今報告する」「後で聞く」の2択を提示し、ユーザーの選択を待つ。
5. 「今報告する」を選ばれた場合は `herdr agent read <worker> --source recent-unwrapped --lines 150` で応答を読み取り、要点のみ報告する。「後で聞く」を選ばれた場合は報告を保留し、次回以降のやり取りでまとめて伝える。
6. 完了前なら「委譲済みで応答待ち」とだけ伝える。自分で同じ調査を繰り返さない。
7. ワーカーがもともと `working` だった場合は、完了待機が前のターンを拾うことがある。`agent read` で今回の依頼への応答か確認し、別ターンなら再度待機する。

## ワーカーと worktree の整理

worktree を削除する際は、pane を閉じる前に OpenCode をグレースフルに終了させる。pane を直接閉じると OpenCode が起動した MCP サーバー（chrome-devtools-mcp、mempalace-mcp など）が orphan として残り、削除対象ディレクトリをカレントディレクトリに保持して `Device or resource busy` を起こす。

1. 対象 pane へ `/exit` を送る。bash（MSYS）では `/exit` が Windows パスへ変換されるため、`MSYS_NO_PATHCONV=1` を付けてリテラル送信する。

   ```bash
   MSYS_NO_PATHCONV=1 herdr pane send-text <pane_id> '/exit'
   ```

2. OpenCode が終了したことを `herdr agent list` などで確認する。
3. `herdr pane close <pane_id>` を実行する。最後の pane を閉じるとワークスペースは自動削除される。残っていれば `herdr workspace close <workspace_id>` を実行する。
4. orphan プロセスを確認する。残っていれば、カレントディレクトリが対象 worktree になっているプロセスを特定して終了する。
5. `git worktree remove`、`git branch -d <branch>`、`git worktree prune` を実行する。
6. `git worktree list`、`git branch --list`、`herdr workspace list`、`herdr agent list`、ディレクトリの有無で最終状態を確認する。

補足は次だ。

- `opencode api` にはプロセス終了専用の操作がない。セッション操作は共有サーバーに対するもので、TUI クライアントを終了できない。`/exit` を使う。
- `ctrl+c` は OpenCode プロセス自体を終了するが、子プロセスの始末という点では `/exit` の方が安全だ。
- 削除前に PR のマージ状態と作業ツリーがクリーンであることを確認する。

## 禁止事項

- `herdr agent prompt ... --wait` を同期的に実行して、ユーザーの制御をブロックすること。
- ユーザー名指しなしに、ヘッドクォーターが調査・実装・コマンド実行を肩代わりすること。
- ワーカーの結果を再検証するために、同じコマンドをヘッドクォーターが実行すること。
- ユーザーが指名したワーカーを無視して別のワーカーへ依頼を投げること。

## 参考資料

- OpenCode ワーカーのエージェント設定手順: `Reference/opencode-agent-setup.md`
  エージェント ID の調べ方、`session.switchAgent` による切り替え、`opencode run --agent` との使い分けを記載している。必要なときに読む。
