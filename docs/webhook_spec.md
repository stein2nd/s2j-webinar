# S2J Webinar - Webhook 仕様

## 設計意図 (ゴール) `{@webhook_spec:s-h001}`

Zoom から開催開始・終了を受け、セッション状態を固定します。検証・操作計画は使いません。公開リンクの出し分けは GatherPress に任せます。

## Local / 段階1–2 (Webhook は後回し) `{@webhook_spec:s-local-webhook}`

Zoom Marketplace の Event Subscriptions は **HTTPS かつ公衆到達可能** な URL のみ受け付けます。Local・WordPress Studio の HTTP 開発 URL では登録できません。

* **段階1–2:** GatherPress → Webinar の **Webhook secret / Zoom 側の Event Subscriptions は設定しない** (空のままでよい)。OAuth・Webinar 同期の確認を先にする。
* **本番・ステージング:** 管理画面の **Webhook URL** を Zoom に転記し、Secret Token を **Webhook secret** に合わせる。Pass 記録は [status.md](./status.md#status-external) E3。

## 非対象 `{@webhook_spec:s-h003}`

* Zoom イベント名の追加購読 (初版は下記2つのみ)
* 出席者一覧・録画完了の取り込み
* `admin-post` / カスタム rewrite による Webhook 受け口 (初版はプラグイン REST のみ)

## エンドポイント `{@webhook_spec:s-h004}`

署名検証に失敗したら `4xx` で終了し、メタを変えません。

| 項目 | 方針 |
| --- | --- |
| URL | 本プラグインの REST ルート (絶対 URL をサイト設定に表示)。OAuth コールバックの `admin-post` とは別 |
| 認証 | Zoom の署名 (Webhook 秘密鍵)。秘密は [oauth_and_settings_spec.md](./oauth_and_settings_spec.md) |
| 権限 | 署名検証に成功したリクエストのみ処理。Cookie 認証に頼らない |

## 購読イベント (初版) `{@webhook_spec:s-h005}`

対象イベントの解決は、ペイロードの webinar `id` と `_s2j_webinar_id` の一致で行います。見つからなければ `2xx` 相当で無視してかまいません (再送対策。エラーログはトークンなし)。

| Zoom イベント | 本プラグインの動き |
| --- | --- |
| `webinar.started` | `_s2j_webinar_session.phase` ← `started`。`join_url` があれば公開欄 (`gatherpress_online_event_link`) を維持 / 再設定 (`Event::set_online` 等) |
| `webinar.ended` | `phase` ← `ended` のみ。**公開欄の参加 URL は空にしない** (終了後の表示抑止は GatherPress の `maybe_get_online_event_link` 等に任せる)。公開欄を空にするのは Zoom 削除成功時のみ ([gatherpress_boundary_spec.md](./gatherpress_boundary_spec.md)) |

## セッションメタ `{@webhook_spec:s-h006}`

形は [data_dictionary.md](./data_dictionary.md) の `_s2j_webinar_session` です。

* `phase` のライフサイクル: メタ未作成、`webinar_id` 空、delete 成功後は `idle` (またはメタ削除 = `idle` と同義)。`started` / `ended` は本 Webhook のみが書く。
* レコード status (`synced` 等) は Webhook では変えない。
* `start_url` は扱わない。

## エンドポイント URL Challenge `{@webhook_spec:s-url-challenge}`

Zoom の URL 検証 (challenge-response) が必要な場合は、署名または公式手順に従い応答します。手順の細部は Zoom 公式に従い、秘密をログに出しません。

## 関連 `{@webhook_spec:s-h008}`

* 公開リンク: [gatherpress_boundary_spec.md](./gatherpress_boundary_spec.md)
* 設定: [oauth_and_settings_spec.md](./oauth_and_settings_spec.md)
