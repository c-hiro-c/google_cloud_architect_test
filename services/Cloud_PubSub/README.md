# Cloud Pub/Sub

## 何をするサービスか

送信側（publisher）と受信側（subscriber）を疎結合にする非同期メッセージングサービス。トピックへ発行し、サブスクリプションから配信・取得する。

## VMからの認証・認可

Compute Engine VM 上のアプリは、VMにアタッチされたサービスアカウントと Application Default Credentials（ADC）を使って Pub/Sub へ認証できる。長期鍵やOAuthトークンをファイルへ保存する必要はない。

発行に必要な代表的ロール:

- `roles/pubsub.publisher`: トピックへのメッセージ発行
- 付与先は対象トピックが最小権限。運用都合に応じプロジェクト等の上位でも付与可能。

認証（誰か）と認可（何ができるか）を区別する。サービスアカウントをVMへ付けただけでは、Pub/Sub権限がなければ発行できない。

## 試験で避ける構成

- アクセストークンを手動生成し Cloud Storage に保存する。
- 単純な発行のためだけに Cloud Functions 等の中継層を増やす。
- APIキーを使う（Pub/Sub はAPIキーを認証方法としてサポートしない）。

## 重要語

`topic`、`subscription`、`publisher`、`subscriber`、`service account`、`ADC`、`roles/pubsub.publisher`、`least privilege`

## 公式ドキュメント

- [Pub/Subへの認証](https://cloud.google.com/pubsub/docs/authentication)
- [Pub/Sub IAMロール](https://cloud.google.com/iam/docs/roles-permissions/pubsub)
