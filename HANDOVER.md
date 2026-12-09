# HANDOVER — Class Discussion

最終更新：2026-12-09　担当：Claude（Dev Core からの共通ファイル整備）

## 現在地
- 0.6。公開サイトは端末内保存版（index.html）
- クラウド版（cloud.html）は実装済みだが Firebase 未接続
- AI 議事録は Cloud Functions のコードのみ（未配置）

## 未完了・既知の問題
- cloud.html の Firebase 設定が未記入
- Cloud Functions は有料プランが必要（承認待ち）
- 自動テストがない

## 次の作業
1. 接続先プロジェクトの決定（管理者）
2. ルールのエミュレータテスト
3. AI 機能の費用見積

## 注意（壊してはいけないもの・承認待ち）
- API キーをリポジトリに置かない（Functions のシークレットを使う）
- 生徒の発言内容をログに出さない

## 状態の根拠
`devcore.json` の各機能の `evidence` を参照。確認できなかったことは「未確認」と書いています。
