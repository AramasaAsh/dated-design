<img src="images/icon.png" width="96" alt="Dated のアイコン">

# Dated — 消費期限とストック管理（設計資料）

食品や日用品の期限と残り数を記録し、期限が近い順に並べて、切れる前に通知で知らせる iPhone アプリです。企画から設計、実装、App Store での公開までを個人で行っています。

**[App Store で見る](https://apps.apple.com/jp/app/id6850978024)** ／ [製品ページ](https://blacklagunastudio.com/dated/) ／ [プライバシーポリシー](https://blacklagunastudio.com/dated/privacy/)

> このリポジトリは、ソースコードを非公開にしているアプリの**設計と判断の過程**をまとめたものです。コードは含みません。

<p>
<img src="images/screenshot-1.png" width="23%" alt="期限が近い順の一覧。上のカードに、今日中に使いたい品が出ている">
<img src="images/screenshot-2.png" width="23%" alt="品を登録・編集する画面">
<img src="images/screenshot-3.png" width="23%" alt="通知の日と時刻を選ぶ設定画面">
<img src="images/screenshot-4.png" width="23%" alt="ダークモードの一覧">
</p>

## 何をするアプリか

1. 品名・種類・期限・残り数を登録する
2. 「期限切れ」「今日まで」「3日以内」「それ以降」に分けて、期限が近い順に並べる
3. 期限の前日に通知する

買い切りの Pro では、品数の制限がなくなり、バーコードでの登録、通知の日時の変更、買い物リストの自動作成、iCloud 同期と家族へのファイル共有が使えます。

## 設計で力を入れたところ

| 課題 | 取った方法 | 詳細 |
|---|---|---|
| 品が増えると、iOS が予約できる通知の上限（64 件）に届く | 同じ時刻に出る通知を 1 件にまとめ、近いものから 60 件だけ予約する | [設計判断](docs/decisions.md) |
| 編集・設定変更・起動のたびに、予約と実際の在庫がずれうる | 差分を追わず、毎回すべて入れ直す。その処理は 1 つずつ順番に行う | [不具合の調査記録](docs/case-study-notifications.md) |
| 日付、重複、品数制限など、間違えやすい計算が多い | 計算を画面と OS から切り離した関数に集め、テストで確かめる | [アーキテクチャ](docs/architecture.md) |
| 毎日開くアプリなので、見てすぐ分かる必要がある | 今日使う品を最初に見せ、「あと N 日」をいちばん大きくする | [画面の設計](docs/ui-design.md) |

## 構成

| 項目 | 内容 |
|---|---|
| 対象 | iPhone / iOS 17 以上 |
| 言語・UI | Swift 6（Swift Concurrency）/ SwiftUI |
| 保存と同期 | SwiftData、CloudKit のプライベートデータベース（任意） |
| 通知 | User Notifications（ローカル通知） |
| バーコード | VisionKit |
| 課金 | StoreKit 2（買い切り） |
| テスト | XCTest 37 件 |
| 自前のサーバー・外部ライブラリ | なし |

## 資料

- [アーキテクチャ](docs/architecture.md)：全体の構成、処理の流れ、データの持ち方
- [設計判断](docs/decisions.md)：何を選び、何を捨てたか
- [不具合の調査記録](docs/case-study-notifications.md)：予約したはずの通知が 0 件になる
- [画面の設計](docs/ui-design.md)：情報の優先順位、色、押せないボタンの失敗
- [テスト](docs/testing.md)：何を自動で確かめ、何が残っているか

## 開発の進め方

実装とレビューには AI コーディングツール（Claude Code）を使っています。

## 権利

このリポジトリの文章と画像の著作権は作者にあります。閲覧は自由ですが、転載や再利用はご遠慮ください。

---

**English summary** — Dated is an iPhone app that tracks expiry dates and stock at home, sorts items by urgency, and notifies you before they expire. It is built with SwiftUI, SwiftData and StoreKit 2, with optional CloudKit sync, no custom server and no third-party libraries. The source code is private; this repository documents the architecture, design decisions, a debugging case study, UI design and testing (in Japanese).
