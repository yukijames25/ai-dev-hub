# ai-dev-hub

IssueにラベルをつけるとAIが設計・実装・レビューを進める、GitHub Actionsの共通ワークフロー。

1. Issueを書き、`ai:plan`を付ける → Claudeが要件と設計をコメント
2. 内容を確認し、`ai:approved`を付ける → 実装し、テストに通ればPRを作成
3. 別セッションのClaudeがPRにレビューをコメント
4. 人が確認してマージ

## このリポジトリの設定（1回だけ）

Settings → Actions → General → Access で、自分の他のリポジトリからの利用を許可する。

## 開発リポジトリの設定（リポジトリごと）

1. `templates/ai-dev.yml`を`.github/workflows/ai-dev.yml`に置き、`setup_command`と`test_command`を書き換える
2. `templates/AGENTS.md`をルートに置いて埋める
3. PCで`claude setup-token`を実行し、出たトークンをSettings → Secrets and variables → Actionsに`CLAUDE_CODE_OAUTH_TOKEN`として登録する
4. Settings → Actions → General → Workflow permissions で、Actionsによるプルリクエストの作成を許可する
5. ラベル`ai:plan`と`ai:approved`を作る

## 制限

- このリポジトリがPrivateの間は、Publicリポジトリから呼び出せない
- Claudeの利用枠とGitHub Actionsの実行時間を消費する
- AIが作ったPRでは、`pull_request`で動く他のワークフローが自動では始まらない
