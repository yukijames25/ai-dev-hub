# ai-dev-hub

## 目的
Issueから設計・実装・レビューまでを複数のAIで進める、GitHub Actionsの共通ワークフロー。使い方はREADME.mdを参照。

## 設計の決まり
- 人の承認は2回。設計（`ai:approved`ラベル）とマージ。
- 合否はAIの自己申告ではなく、テストの終了コードで決める。
- AIが動くジョブに書き込み権限を渡さない。push、PR、コメントはAIを使わないジョブで行う。
- 起動できるのはリポジトリの所有者だけ。
- CIでは毎回Claude Codeを新規に入れるためAGENTS.mdが自動で読まれないことがある。プロンプトで読むよう指示する。
- Issueやコメントの文字列を`run:`に直接埋め込まない。`env:`で渡す。

## テスト
`actionlint .github/workflows/*.yml templates/ai-dev.yml`

## 現在の状況
- v0.1: 計画、実装、テスト、PR、Claudeの別セッションによるレビュー。Antigravityのレビューは手動。
- 次: 小さなIssue 3件で試し、手作業より楽か確かめる。
- v0.2: 指摘の自動修正（最大2回）、Museのレビュー。
- v0.3: 新規リポジトリの自動作成。
