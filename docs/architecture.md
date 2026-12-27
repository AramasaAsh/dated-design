# アーキテクチャ

[← README](../README.md)

## 全体の構成

自前のサーバーは持ちません。データは端末の中に保存し、同期をオンにしたときだけ、利用者自身の iCloud を使います。

```mermaid
flowchart TB
    subgraph App["Dated"]
        UI["画面（SwiftUI）"]
        Actions["ItemActions<br>品を変える操作の入口"]
        Logic["Logic<br>期限・並び順・通知の計画<br>買い物リスト・取り込み"]
        Sched["NotificationScheduler<br>通知の予約"]
        Share["ShareService<br>書き出し・取り込み"]
        Store["StoreManager<br>購入状態"]
        DB[("SwiftData")]
    end
    subgraph OS["iOS"]
        UN["User Notifications"]
        CK["CloudKit<br>（任意）"]
        VK["VisionKit"]
        SK["StoreKit 2"]
    end
    UI --> Actions
    UI --> Logic
    UI --> Share
    UI --> Store
    UI --> VK
    Actions --> DB
    Actions --> Logic
    Actions --> Sched
    Share --> Logic
    Share --> DB
    Share --> Actions
    Sched --> Logic
    Sched --> UN
    DB <-.-> CK
    Store <--> SK
```

| 部品 | 役割 |
|---|---|
| `Logic` | 値を受け取って値を返すだけの関数。データベースにも OS の通知にも触らない |
| `ItemActions` | 追加・編集・使い切り・削除の入口。保存、買い物リストへの追加、通知の入れ直しをまとめて行う |
| `NotificationScheduler` | `Logic` が作った計画を OS に登録する |
| `ShareService` | 家族に渡すファイルの書き出しと取り込み |
| `StoreManager` | 購入、復元、返金の反映 |

## 計算と実行を分ける

「どの通知を、いつ、どんな文面で出すか」は `Logic` が決め、OS への登録は別の部品が行います。現在時刻とカレンダーも引数で渡すので、テストでは好きな日付で試せます。

同じ考え方を、日数の計算、並び順、無料版の品数制限、買い物リストの重複の判定、ファイルの取り込みにも使っています。

## 品を使い切ったときの流れ

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant UI as 画面
    participant A as ItemActions
    participant L as Logic
    participant DB as SwiftData
    participant N as NotificationScheduler
    User->>UI: 「使い切った」
    UI->>A: 品と理由を渡す
    A->>A: 使い切った日を記録
    opt Pro
        A->>L: 買い物リストに足すべきか
        L-->>A: 重複を除いた候補
    end
    A->>DB: まとめて保存
    A->>N: 在庫中の品で通知を入れ直す
    UI->>User: 取り消しの帯を 6 秒間出す
```

画面が増えても、入口が 1 つなら「保存したのに通知を直し忘れた」が起きにくくなります。

## データの持ち方

| モデル | 中身 |
|---|---|
| `StockItem` | 品名、種類、消費期限か賞味期限か、期限日、残り数、使い切った日と理由など |
| `ShoppingItem` | 買い物リストの行。どの品から作ったかも持つ |
| `BarcodeName` | バーコードの番号と、利用者が付けた名前の組 |

- 使い切った品は消さずに日付を付けて残します。取り消しと、買い物リストの元になります。
- CloudKit と同期できるよう、すべての属性に既定値を付け、一意制約は使っていません。重複はコードで防ぎます。
- 本番の CloudKit に出したモデルや項目は消せないので、これからの変更は「足すだけ」と決めています。

## うまくいかないときの動き

| 起きること | 動き |
|---|---|
| iCloud を使えない | 端末内の保存だけで動く |
| 保存したデータを開けない | 黙って空の画面を出さず、エラーを知らせる |
| 通知が許可されていない | 一覧と記録はそのまま使える |
| カメラが使えない | バーコードの番号を手で入れる |
| 新しい版で書き出したファイルを受け取った | 取り込まず、アプリの更新を案内する |
| オフラインで起動した | 端末に控えた購入状態で動く |

## プライバシー

登録した品物の情報は開発者に届きません。解析や広告の SDK も入れていません。カメラはバーコードを読むためだけに使い、映像は保存しません。
