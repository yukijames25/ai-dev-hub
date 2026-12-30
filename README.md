# ai-dev-hub

IssueにラベルをつけるとAIが設計・実装・レビューを進める、GitHub Actionsの共通ワークフロー。

1. Issueを書き、`ai:plan`を付ける → Claudeが要件と設計をコメント
2. 内容を確認し、`ai:approved`を付ける → 実装し、テストに通ればPRを作成
3. 別セッションのClaudeがPRにレビューをコメント
4. 人が確認してマージ

## 開発リポジトリの設定（リポジトリごと）

1. `templates/ai-dev.yml`を`.github/workflows/ai-dev.yml`に置き、`setup_command`と`test_command`を書き換える。テストが長い場合は、AIが作業中に使う短いものを`ai_test_command`で指定する
2. `templates/AGENTS.md`をルートに置いて埋める
3. PCで`claude setup-token`を実行し、出たトークンをSettings → Secrets and variables → Actionsに`CLAUDE_CODE_OAUTH_TOKEN`として登録する
4. Settings → Actions → General → Workflow permissions で、Actionsによるプルリクエストの作成を許可する
5. ラベル`ai:plan`と`ai:approved`を作る

## 制限

- Claudeの利用枠を消費する。Privateの開発リポジトリでは、そのGitHub Actionsの無料枠も消費する
- 他の人が書いたIssueは、AIへの不正な指示が含まれていないか読んでからラベルを付ける
- AIが作ったPRでは、`pull_request`で動く他のワークフローが自動では始まらない
