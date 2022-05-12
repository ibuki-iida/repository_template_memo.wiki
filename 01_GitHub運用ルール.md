# GItHub運用ルール

## ブランチのルール

### 各ブランチの立ち位置
- mainブランチ
  - 現在動いているシステムと同様の状態
- developブランチ
  - 次回リリース用のブランチ
  - リリース時にmainへマージする

- 作業用ブランチ
  - 個人の開発用ブランチ
  - レビューが通ればdevelopブランチへマージする
  - マージ後はブランチを削除する

### 作業用ブランチの命名規則

- ブランチ名
  - プレフィックス/issueID/機能名
- プレフィックス
  - feature: 機能追加
  - fix: 機能修正
- 例）feature/32/show_message


## コミットルール
### コミットメッセージ

例) commit -m "prefix: 作業内容を簡潔に… "

#### コミットメッセージprefix
- feat: 新しい機能
- fix: バグの修正
- docs: ドキュメントの変更
- style: styleの変更
- refactor: リファクタリング
- perf: パフォーマンスに関すること
- test: テストの変更
- chore: 細かいこと、雑用
  
[参考資料](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#type)


## issue
- 実装する機能の詳細
- バグの報告
	- 事象
	- 期待する動作
	- 前提条件
	- 実行環境
	- 再現手順

## PR
- issueのリンクを貼る
	- \#333
		- これを書くだけでissueと紐付けされる
- レビューしていただきたい部分の詳細の記載