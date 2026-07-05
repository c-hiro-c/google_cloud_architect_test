# Cloud Logging / Cloud Monitoring

## 役割

- **Cloud Logging**: ログを収集、保存、検索、分析、ルーティングする。
- **Cloud Monitoring**: メトリクス、ダッシュボード、アラート、稼働時間チェック等を扱う。
- **Ops Agent**: Compute Engine VM 内のログとメトリクスを収集する現在推奨のエージェント。

## Cloud Audit Logs

「誰が、何を、どこで、いつ行ったか」を記録する。主な4種類:

| 種類 | 内容 | 基本動作 |
|---|---|---|
| Admin Activity | リソース構成やメタデータを変更する管理操作 | 常時記録、無効化不可 |
| Data Access | データや構成の読み書き | BigQuery等を除き既定で無効の場合がある |
| System Event | Google Cloud システムによるリソース変更 | 常時記録、無効化不可 |
| Policy Denied | セキュリティポリシーによる拒否 | 既定で生成 |

Admin Activity と System Event は `_Required` ログバケットに保存される。問題文の「プロジェクト内の管理アクティビティ」は、通常こちらを指す。

## VMログで迷わない整理

| ログ | 生成場所 | 収集方法 |
|---|---|---|
| APIによるVM作成・IAM変更 | Google Cloud コントロールプレーン | Audit Logs が自動生成 |
| MIG autoscalerによるVM追加・削除 | Google Cloud システム | System Event が自動生成 |
| `/var/log/syslog` 等 | ゲストOS | Ops Agent |
| 独自アプリのファイルログ | ゲストOS | Ops Agent を設定 |

旧教材の **Logging Agent** は legacy agent。新規ワークロードでは、ログとメトリクスを一つで扱う **Ops Agent** を選ぶ。

## トラブルシューティングの型

1. 時刻と影響範囲を定める。
2. CPU・メモリ・ディスク・ネットワークのメトリクスを見る。
3. 同じ時間帯のアプリ・OS・監査ログを確認する。
4. 仮説を立て、小さい変更で検証する。
5. 再発検知用のアラートやダッシュボードを追加する。

## 重要語

`Logs Explorer`、`Metrics Explorer`、`Ops Agent`、`Audit Logs`、`Admin Activity`、`System Event`、`log sink`、`log bucket`、`alerting policy`

## 公式ドキュメント

- [Google Cloud Observability agents](https://cloud.google.com/logging/docs/agent)
- [Cloud Audit Logs の概要](https://cloud.google.com/logging/docs/audit)
- [Ops Agent の概要](https://cloud.google.com/monitoring/agent/ops-agent)
