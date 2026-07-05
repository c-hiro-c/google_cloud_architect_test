# App Engine

## 何をするサービスか

WebアプリケーションをデプロイするPaaS。インフラのプロビジョニング、負荷分散、インスタンスの増減などをサービス側へ委ね、アプリケーション開発へ集中できる。

## Standard と Flexible

| 観点 | Standard | Flexible |
|---|---|---|
| 実行環境 | サンドボックス化された対応ランタイム | Compute Engine VM上のDockerコンテナ |
| 起動・スケール | 高速、自動/基本スケーリングでゼロまで縮小可能 | より重く、通常少なくとも1インスタンス |
| カスタマイズ | 制約あり | Dockerfile等で柔軟 |
| 運用負荷 | より小さい | Standardより大きい |

## Standard を選ぶ判断軸

- 対応言語・ランタイムのHTTPアプリ
- トラフィックが予測不能、または無通信時間が長い
- サーバーやクラスタの管理を最小化したい
- OSレベルの特殊なカスタマイズが不要

自動スケーリングはリクエスト率、応答レイテンシ等に応じてインスタンスを増減する。無トラフィック時にゼロまで縮小でき、継続的なアクセスがない小規模アプリの費用を抑えやすい。

## MIGとの比較

Compute Engine MIGもautoscalingと自動修復を提供するが、OSイメージ、インスタンステンプレート、パッチ、起動時間等の管理責任が残る。「運用オーバーヘッドを最小化」が強い要件なら、アプリが制約内に収まる限り App Engine の抽象度が適する。

## 重要語

`PaaS`、`standard environment`、`flexible environment`、`app.yaml`、`automatic scaling`、`basic scaling`、`manual scaling`、`scale to zero`、`sandbox`

## 公式ドキュメント

- [App Engine スタンダード環境](https://cloud.google.com/appengine/docs/standard/overview)
- [App Engine インスタンスの管理](https://cloud.google.com/appengine/docs/standard/how-instances-are-managed)
