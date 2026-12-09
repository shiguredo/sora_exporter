# 変更履歴

- CHANGE
  - 後方互換性のない変更
- UPDATE
  - 後方互換性がある変更
- ADD
  - 後方互換性がある追加
- FIX
  - バグ修正

## 2026.1.7

**リリース日**: 2026-12-09

- [UPDATE] go のバージョンを 1.26.12 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/common 0.73.1 => 0.74.0
  - prometheus/exporter-toolkit 0.20.0 => 0.21.0
  - @tnamao

## 2026.1.6

**リリース日**: 2026-11-11

- [UPDATE] go のバージョンを 1.26.11 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/common 0.72.1 => 0.73.1
  - @tnamao

## 2026.1.5

**リリース日**: 2026-10-20

- [UPDATE] go のバージョンを 1.26.10 に上げる
  - @tnamao

## 2026.1.4

**リリース日**: 2026-10-15

- [UPDATE] go のバージョンを 1.26.9 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/client_golang 1.24.1 => 1.25.0
  - prometheus/common 0.71.0 => 0.72.1
  - prometheus/exporter-toolkit 0.19.0 => 0.20.0
  - @tnamao

## 2026.1.3

**リリース日**: 2026-09-03

- [UPDATE] go のバージョンを 1.26.8 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/common 0.70.1 => 0.71.0
  - prometheus/exporter-toolkit 0.17.1 => 0.19.0
  - @tnamao


## 2026.1.2

**リリース日**: 2026-08-21

- [UPDATE] go のバージョンを 1.26.7 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/client_golang 1.23.2 => 1.24.1
  - prometheus/common 0.69.0 => 0.70.1
  - @tnamao

## 2026.1.1

**リリース日**: 2026-07-10

- [UPDATE] go のバージョンを 1.26.5 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/exporter-toolkit 0.16.0 => 0.17.1
  - @tnamao

## 2026.1.0

**リリース日**: 2026-06-24

- [ADD] ウェブフック応答時間ヒストグラムメトリクスを追加する
  - Sora 2026.1.0 で追加される認証 / セッション / イベント / 統計ウェブフックの応答時間統計に対応する
  - 以下の 4 種のヒストグラムメトリクスを追加する（Prometheus のヒストグラム形式に従い、各メトリクスには `_bucket{le="..."}` / `_sum` / `_count` のサフィックスが付与された上で出力される）
    - `sora_auth_webhook_response_time_seconds`
    - `sora_session_webhook_response_time_seconds`
    - `sora_event_webhook_response_time_seconds`
    - `sora_stats_webhook_response_time_seconds`
  - Sora の統計からの変換ルール:
    - `le` の境界値は Sora のバケツ境界値（ミリ秒単位）を秒に変換したもので、Sora の `webhook_response_timeout` 設定によって変わる
    - `_count` は `total_successful_*_webhook + total_failed_*_webhook`、`_sum` は `total_*_webhook_response_time_ms / 1000` で算出する
  - 出力例（`_bucket` / `_sum` / `_count` を含む）:
    ```
    sora_session_webhook_response_time_seconds_bucket{le="1.25"} 950
    sora_session_webhook_response_time_seconds_bucket{le="2.5"} 980
    sora_session_webhook_response_time_seconds_bucket{le="3.75"} 995
    sora_session_webhook_response_time_seconds_bucket{le="5"} 998
    sora_session_webhook_response_time_seconds_bucket{le="+Inf"} 1000
    sora_session_webhook_response_time_seconds_sum 71.234
    sora_session_webhook_response_time_seconds_count 1000
    ```
  - @sile
- [ADD] クラスターメトリクスに `sora_cluster_force_sync_session_resource_total` を追加する
  - Sora 2026.1.0 で追加される `GetStatsReport` の `cluster.total_force_sync_session_resource` に対応する
  - @sile

### misc

- [CHANGE] GitHub Action のイメージ指定をハッシュに変更する
  - @tnamao
- [UPDATE] GitHub Actions のイメージを更新する
  - actions/checkout v5 => v6.0.3
  - actions/checkout v6 => v6.0.3
  - actions/setup-go v6 => v6.4.0
  - dominikh/staticcheck-action v1 => v1.4.1
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/common 0.68.1 => 0.69.0
  - @tnamao
- [ADD] canary.py を追加する

## 2025.2.5

**リリース日**: 2026-06-03

- [UPDATE] go のバージョンを 1.26.4 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/common 0.67.5 => 0.68.1
  - @tnamao

## 2025.2.4

**リリース日**: 2026-05-11

- [UPDATE] go のバージョンを 1.26.3 に上げる
  - @tnamao
- [CHANGE] GitHub Actions のリリースワークフローを変更し、 `VERSION` ファイルからバージョン番号を取得するように変更する
  - @tnamao

## 2025.2.3

**リリース日**: 2026-04-09

- [UPDATE] go のバージョンを 1.26.2 に上げる
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/exporter-toolkit 0.15.1 => 0.16.0
  - @tnamao

## 2025.2.2

**リリース日**: 2026-03-06

- [UPDATE] go のバージョンを 1.26.1 に上げる
  - @tnamao

## 2025.2.1

**リリース日**: 2026-02-17

- [UPDATE] go のバージョンを 1.26.0 に上げる
  - @voluntas
- [UPDATE] actions/checkout@v6 に上げる
  - @voluntas
- [UPDATE] dominikh/staticcheck-action の staticcheck を 2026.1 に上げる
  - @voluntas

## 2025.2.0

**リリース日**: 2026-01-05

***破壊的変更*** が含まれています。バージョンアップの際に注意してください。

- [CHANGE] `sora_up` メトリクスの挙動を変更する
  - `sora_up` メトリクスは Sora exporter が Sora API の `GetStatsReport` と `GetLicense` の両方の API 呼び出しに成功した場合に 1、いずれかが失敗した場合に 0 を返すメトリクスに変更しました
  - Sora クラスターのノード情報を取得する `ListClusterNodes` API の呼び出しの成否は `sora_up` メトリクスには影響しなくなりました
    - `ListClusterNodes` API の呼び出しの成否は新たに追加した `sora_cluster_up` メトリクスで返します
  - @tnamao
- [FIX] 一部の Sora API 呼び出しが失敗した場合でも、他の API 呼び出しに成功した場合は、その API 呼び出しに対応するメトリクスを返すように変更する
  - 例えば、`GetStatsReport` API の呼び出しに成功し、`GetLicense` API の呼び出しに失敗した場合は、ライセンス情報に関するメトリクスは返しませんが、その他の統計情報に関するメトリクスは返します
  - この修正により `sora_up` メトリクスが 0 であっても、他のメトリクスが返される場合があります
  - 同様に `sora_cluster_up` メトリクスが 0 であっても、`sora_cluster_node` メトリクスは返しませんが、`GetStatsReport` API に由来するクラスター統計情報のメトリクスは返すようになりました
  - @tnamao
- [CHANGE] `sora_cluster_up` メトリクスを追加する
  - Sora のクラスターノードの情報を取得する `ListClusterNodes` API の呼び出しに成功した場合に 1、失敗した場合に 0 を返すメトリクスです
  - @tnamao
- [FIX] typo を修正する
  - `srtp_decrpyted_bytes_total` から `srtp_decrypted_bytes_total` にメトリクス名を修正しました
  - `srtp_decrypted_packets_total` の説明文の typo を修正しました
  - @tnamao
- [UPDATE] Go を 1.25.5 に上げる
  - @tnamao

### misc

- [UPDATE] 依存パッケージを更新する
  - prometheus/client_golang 1.22.0 => 1.23.2
  - prometheus/common 0.65.0 => 0.67.4
  - prometheus/exporter-toolkit 0.14.0 => 0.15.0
  - @tnamao
- [UPDATE] GitHub Actions のイメージを更新する
  - actions/setup-go v5 => v6
  - actions/checkout v4 => v5
  - dominikh/staticcheck-action v1.3.1 => v1.4.0
  - @miosakuma
  - @tnamao

## 2025.1.0

**リリース日**: 2025-06-25

- [ADD] 多段リレー（Plumtree） 関連のメトリクスを追加する
  - Sora 2025.1.0 で Sora API の GetStatsReport API に追加される予定の多段リレー関連の以下のメトリクスを追加する
    - `cluster_relay_plumtree_sent_gossip_total`
    - `cluster_relay_plumtree_received_gossip_total`
    - `cluster_relay_plumtree_received_gossip_hop_total`
    - `cluster_relay_plumtree_sent_ihave_total`
    - `cluster_relay_plumtree_received_ihave_total`
    - `cluster_relay_plumtree_sent_graft_total`
    - `cluster_relay_plumtree_received_graft_total`
    - `cluster_relay_plumtree_sent_prune_total`
    - `cluster_relay_plumtree_received_prune_total`
    - `cluster_relay_plumtree_graft_miss_total`
    - `cluster_relay_plumtree_skipped_send_total`
    - `cluster_relay_plumtree_ihave_overflow_total`
    - `cluster_relay_plumtree_ignored_total`
  - @sile
- [ADD] `sora_srtp_sent_sfu_delay_us_total` メトリクスを追加する
  - Sora 2025.1.0 で Sora API の GetStatsReport API に追加される予定のメトリクス
  - @sile
- [UPDATE] Go を 1.24.4 に上げる
  - @tnamao

### misc

- [UPDATE] CI の staticcheck のバージョンを更新する
  - 2024.1.1 => 2025.1.1
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/client_golang 1.20.5 => 1.22.0
  - prometheus/common 0.61.0 => 0.65.0
  - prometheus/exporter-toolkit 0.13.2 => 0.14.0
  - @tnamao

## 2024.7.0

**リリース日**: 2024-12-18

- [CHANGE] クラスターメトリクスを収集する際の `ListClusterNodes` API の呼び出し時にリクエストパラメータの指定を削除する
  - 破壊的変更になるため、バージョンアップの際に注意してください
  - Sora 2024.2.0 での `include_all_known_nodes` パラメータ廃止への対応です
  - Sora 2023.2 以前と Sora 2024.1 以降で、exporter が返すメトリクスの結果が変わります
  - @tnamao
- [ADD] SRTP 統計情報を追加する
  - Sora API の GetStatsReport API から取得可能な SRTP 統計情報を以下のメトリクス名で追加する
    - `sora_srtp_received_packets_total`
    - `sora_srtp_received_bytes_total`
    - `sora_srtp_sent_packets_total`
    - `sora_srtp_sent_bytes_total`
    - `sora_srtp_decrypted_packets_total`
    - `sora_srtp_decrypted_bytes_total`
  - @tnamao
- [ADD] SCTP 統計情報を追加する
  - Sora API の GetStatsReport API から取得可能な SCTP 統計情報を以下のメトリクス名で追加する
    - `sora_sctp_received_packets_total`
    - `sora_sctp_received_bytes_total`
    - `sora_sctp_sent_packets_total`
    - `sora_sctp_sent_bytes_total`
  - @tnamao
- [ADD] 無視されたウェブフック数の統計情報を追加する
  - Sora API の GetStatsReport API から取得可能な無視されたウェブフック数を以下のメトリクス名で追加する
  - 既存の以下のメトリクスの `state` ラベルに `ignored` で値を返す
    - `sora_event_webhook_total`
    - `sora_session_webhook_total`
    - `sora_stats_webhook_total`
  - @tnamao
- [CHANGE] ログライブラリの変更
  - `prometheus/exporter-toolkit` の依存ログライブラリが `go-kit/log` から Go 言語標準ライブラリの `log/slog` に変更されたため、Sora expoter 内で使用しているロガーも `log/slog` に切り替える
  - 同様にテストコードで使用していた `NewNopLogger` は代替として `slog.New(slog.NewTextHandler(io.Discard, nil))` を使用する形に変更する
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - prometheus/client_golang 1.19.1 => 1.20.5
  - prometheus/common 0.54.0 => 0.61.0
  - prometheus/exporter-toolkit 0.11.0 => 0.13.2
  - `prometheus/exporter-toolkit` のログライブラリ切り替えにより `go-kit/log` への依存はなくなりました
  - @tnamao
- [UPDATE] Go を 1.23 に上げる
  - @tnamao

### misc

- [CHANGE] GitHub Actions の ubuntu-latest を ubuntu-24.04 に変更する
  - @voluntas
- [UPDATE] Github Actions のイメージを更新する
  - actions/setup-go v4 => v5
  - dominikh/staticcheck-action v1.3.0 => v1.3.1
  - @tnamao
- [UPDATE] CI で実行する staticcheck のバージョンを更新する
  - 2023.1.6 => 2024.1.1
  - @tnamao
- [ADD] CI のリリースに canary リリースの対応を追加する
  - @tnamao

## 2024.6.0

**リリース日**: 2024-06-20

- [ADD] `sora_cluster_node` のメトリクスに `node_type` を追加する
  - `regular` または `temporary` のいずれかが入ります
  - @tnamao
- [UPDATE] `prometheus/common` の `version.NewCollector` が `prometheus/client_golang` に移動したことに伴う参照関係の修正
  - @tnamao
- [UPDATE] 依存パッケージを更新する
  - alecthomas/kingpin 2.3.2 => 2.4.0
  - prometheus/client_golang 1.16.0 => 1.19.1
  - prometheus/common 0.44.0 => 0.54.0
  - prometheus/exporter-toolkit 0.10.0 => 0.11.0
  - @tnamao

## 2024.5.0

**リリース日**: 2024-06-05

- [ADD] Sora の Stats Webhook の統計情報に対応する
  - `sora_stats_webhook_total` メトリクスを追加し、ラベルに `successful` `failed` を設ける
  - @tnamao
- [UPDATE] CI の `actions/setup-go` を `v5` に上げる
  - @tnamao

## 2024.4.0

- [CHANGE] クラスターリレーのメトリクス名を変更する
  - Prometheus メトリクスの命名規則に沿った名前に変更する
  - 送受信バイト数
    - `sora_cluster_relay_received_bytes` を `sora_cluster_relay_recived_bytes_total` に変更する
    - `sora_cluster_relay_sent_bytes` を `sora_cluster_relay_sent_bytes_total` に変更する
  - 送受信パケット数
    - `sora_cluster_relay_received_packets` を `sora_cluster_relay_recived_packets_total` に変更する
    - `sora_cluster_relay_sent_packets` を `sora_cluster_relay_sent_packets_total` に変更する
  - @tnamao

## 2024.3.0

- [UPDATE] Go を 1.22 に上げる
  - @tnamao
- [ADD] `sora_client` の `obs_studio_whep` に対応する
  - @tnamao
- [ADD] Sora のクラスターリレー機能のメトリクスを追加する
  - GetStatsReport API の `cluster_relay` 以下の統計情報を、起動オプションの `--sora.cluster-metrics` を有効にした時のみ収集する
  - 次のメトリクスを送受信しているノード単位で返す
  - 送受信バイト数
    - `sora_cluster_relay_received_bytes`
    - `sora_cluster_relay_sent_bytes`
  - 送受信パケット数
    - `sora_cluster_relay_received_packets`
    - `sora_cluster_relay_sent_packets`
  - @tnamao

## 2024.2.0

- [ADD] `sora_license_expired_at_timestamp_seconds` メトリクスを追加する
  - Sora のライセンス期限を epoch 秒に変換したものを返す
  - 仮にライセンスの期限が 2024 年 1 月の場合は、`2024-01-31T23:59:59Z` の epoch 秒になる
  - @tnamao
- [ADD] `sora_time_seconds` メトリクスを追加する
  - これは `Node exporter` の `node_time_seconds` と同じもので、exporter が起動しているサーバーのシステム時間を epoch 秒で返す
  - `sora_license_expired_at_timestamp_seconds` と組み合わせてライセンスの期限を監視することを想定している
  - @tnamao

## 2024.1.0

- [FIX] Sora 2023.2.0 で `ListClusterNodes` API の `include_all_known_nodes` のデフォルト値が変更で panic が起こす問題に対応する
  - Sora 2023.2.0 以降で Sora Exporter 2023.5.0 以前のバージョンを使用し、クラスターメトリクスが有効になっている場合に発生する
  - @tnamao
- [CHANGE] Sora の `ListClusterNodes` API を呼び出す際に、API リクエストの `include_all_known_nodes` を `true` にし切断中のノードも含め、接続状態を gauge で返すようにする
  - **破壊的変更** になるため、バージョンアップの際に注意してください
  - gauge の値は 1 が接続、0 が切断を表し `ListClusterNodes` API のレスポンスに含まれる `connected` の値により返す値を切り替えている
  - @tnamao

## 2023.5.0

- [UPDATE] CI の staticcheck のバージョンを 2023.1.6 に上げる
  - @tnamao
- [ADD] `sora_client` の `sora_c_sdk` に対応する
  - @tnamao

## 2023.4.0

- [ADD] `sora_client` の `sora_python_sdk` に対応する
  - @tnamao
- [UPDATE] Go を 1.21 に上げる
  - @tnamao

## 2023.3.0

- [ADD] `sora_client` の `obs_studio_whip` に対応する
  - @voluntas
- [CHANGE] 依存パッケージを更新する
  - `prometheus/client-golang` 1.14.0 => 1.16.0
  - `prometheus/common` 0.41.0 => 0.44.0
  - `prometheus/exporter-toolkit` 0.9.1 => 0.10.0
  - @tnamao

## 2023.2.0

- [CHANGE] kingpin の更新に伴うパッケージ名の変更
  - kingpin のバージョンは `v2.2.6` から `v2.3.2` に更新
  - `gopkg.in/alecthomas/kingpin.v2` から `github.com/alecthomas/kingpin/v2` に変更
  - kingpin に依存している関連パッケージの更新
  - @tnamao
- [CHANGE] Sora exporter がスクレイピングする Sora API のオプション名を変更する
  - コマンドライン引数の `--sora.get-stats-report-url` を `--sora.api-url` に変更する
  - 破壊的変更になるため、バージョンアップの際に注意してください
  - @tnamao
- [ADD] Sora のライセンス情報を返すメトリクスを追加する
  - `sora_license_info` ライセンスのテキスト情報
  - `sora_license_max_connections` ライセンスの同時接続数
  - `sora_license_max_nodes` クラスターライセンスに含まれる最大ノード数
    - GetLicense API のレスポンスに `max_nodes` が含まれる場合のみにメトリクスを返す
  - @tnamao

## 2023.1.0

- [CHANGE] Go 1.20 に上げる
  - @tnamao
- [CHANGE] staticcheck を 2023.1.1 に上げる
  - @tnamao
- [CHANGE] staticcheck-action を 1.3.0 に上げる
  - @tnamao

## 2022.6.1

- [CHANGE] リリース用 Github Actions のワークフローを修正
  - @tnamao

## 2022.6.0

- [ADD] クラスタ機能で使用している Raft 関連のメトリクスを追加
  - 以下の三つのメトリクスを追加する
    - [counter] sora_cluster_raft_commit_index ${INDEX}
    - [counter] sora_cluster_raft_term ${TERM}
    - [gauge] sora_cluster_raft_state { state = "${STATE_NAME}" } 1
  - これらは、以下の条件が満たされた時だけ、結果に含まれる
    - Sora のクラスタ機能が有効になっている
    - sora_exporter が `--sora.cluster-metrics` オプション付きで起動されている
  - @sile

## 2022.5.0

- [ADD] Sora の接続クライアントメトリクスに `flutter_sdk` を追加する
  - @tnamao
- [CHANGE] exporter-toolkit の変更に追従する
  - @tnamao

## 2022.4.0

- [ADD] Sora の Webhook メトリクスに対応する
  - @tnamao
- [CHANGE] Go 1.19 に上げる
  - @tnamao

## 2022.3.0

- [ADD] Sora の接続クライアントメトリクスに `cpp_sdk` と `zakuro` を追加する
  - @tnamao
- [ADD] [Staticcheck](https://staticcheck.io/) の静的解析に対応する
  - @tnamao

## 2022.2.0

- [CHANGE] Sora に関するメトリクスの接頭辞を `sora_exporter` から `sora` に変更する
  - @tnamao
- [CHANGE] 接続数のメトリクス名を `sora_connections_total` に変更し、状態はラベルに変更する
  - @tnamao
- [CHANGE] セッション数のメトリクス名を `sora_session_total` に変更し、状態はラベルに変更する
  - @tnamao
- [CHANGE] 接続エラーのメトリクス名を `sora_connection_error_total` に変更し、エラー理由はラベルに変更する
  - @tnamao
- [CHANGE] 接続クライアントのメトリクス名を `sora_client_type_total` に変更し、クライアント種別と接続結果はラベルに変更する
  - @tnamao
- [CHANGE] `total_received_invalid_turn_tcp_packet` を `received_invalid_turn_tcp_packet_total` に変更する
  - @tnamao
- [ADD] Sora への接続可否を判定するための `sora_up` メトリクスを追加する
  - @tnamao
- [ADD] Sora が認識しているクラスターノードをメトリクスで返す `sora_cluster_node` を追加する
  - @tnamao
- [CHANGE] GitHub リリースのタイトルにタグ名を設定する
  - @tnamao
- [CHANGE] リリース時のアーカイブファイルに対象の OS 名を含める
  - @tnamao

## 2022.1.0

- [CHANGE] `total_ongoing_connections` を counter => gauge に変更する
  - @tnamao
- [ADD] Sora の標準統計情報の `total_received_invalid_turn_tcp_packet` `total_session_created` `total_session_destroyed` に対応する
  - @tnamao
- [ADD] アンドキュメントの Sora 接続クライアントの統計情報に対応する
  - @tnamao
- [ADD] アンドキュメントの Sora 接続エラーの統計情報に対応する
  - @tnamao
- [ADD] アンドキュメントの Erlang VM の統計情報に対応する
  - @tnamao
- [ADD] スクレイプ先 URL の SSL 検証を行わないオプションを追加する
  - @tnamao
- [ADD] `/metrics` を同時呼び出しされた時に Sora の GetStatReport の呼び出しは一度に呼び出さないように mutex で同時実行を抑制する
  - @tnamao
- [ADD] テストコードを追加する
  - @tnamao
