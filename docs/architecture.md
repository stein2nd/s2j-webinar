# S2J Webinar - アーキテクチャー

## 設計意図 (ゴール) `{@architecture:s-h001}`

OAuth、HTTP、メタ、画面を WordPress 側に閉じ、計算を `s2j/webinar-service` に任せます。GatherPress フォークは改変しません。

## 設計方針 `{@architecture:s-h002}`

* 本プラグインはアダプタ。FOP (Functional Object-Oriented Programming) の計算はサービス。
* フック登録、設定、メタ、`wp_remote_*` は本プラグイン。
* クラスを使ってよいのはこの境界 (画面、HTTP、永続化)。

## レイヤー構成 `{@architecture:s-h003}`

| 層 | 責務 | 非責務 |
| --- | --- | --- |
| Admin UI | **設定 → S2J Webinar** / **GatherPress → Webinar** — PHP フォーム。Gutenberg パネル — React ([`src/gutenberg/`](../src/gutenberg/)) | Zoom REST 規則 |
| PHP アダプタ | OAuth (`admin-post` connect/callback)、HTTP、メタ、Webhook (REST)、Source QR 向け **定義 GET** ([`TrackingSourceDefinitionsController.php`](../includes/Rest/TrackingSourceDefinitionsController.php)) | 検証・差分の本体 |
| Webinar Service | 純関数 | I/O、WP |
| GatherPress | イベント UI、公開リンク | Webinar メタ |

```mermaid
flowchart TD
  U["担当者"] --> P["イベントパネル / 設定"]
  P --> A["本プラグイン PHP"]
  A --> S["s2j/webinar-service"]
  A -->|"種別ごとの Authorization + HTTP"| Z["Zoom REST / OAuth"]
  A --> M["イベントメタ / option"]
  G["GatherPress"] -.->|"Slot / 日時 / set_online"| A
  SV["S2J Webinar Survey"] -.->|"`ready` 文書"| A
  Z -->|"Webhook"| A
```

## フォルダー構成 (想定) `{@architecture:s-h004}`

```plaintext
s2j-webinar/
├── README.md
├── CHANGELOG.md
├── composer.json
├── package.json
├── s2j-webinar.php
├── docs/                 # 確定仕様の正本
├── docs_mod/             # 改訂案と進行中イニシアチブの起草
├── includes/             # PHP (設定、OAuth、HTTP、メタ、Webhook、Provider)
├── src/                  # 管理画面・パネル用 TS/TSX
├── build/                # ビルド成果
└── languages/
```

## 技術スタック `{@architecture:s-h005}`

| 項目 | 方針 |
| --- | --- |
| PHP | WordPress プラグイン。Composer で `s2j/webinar-service` |
| JS | Gutenberg / `@wordpress/*`、Vite ビルド |
| ドキュメント lint | `@s2j/docs-linter` / `npm run lint:docs` |

## 関連 `{@architecture:s-h006}`

* 原則: [principles.md](./principles.md)
* 実行: [sync_execution_spec.md](./sync_execution_spec.md)
* サービス: [architecture.md](https://github.com/stein2nd/s2j-webinar-service/blob/main/docs/architecture.md)
