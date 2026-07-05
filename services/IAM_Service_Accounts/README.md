# IAM / サービスアカウント

## 基本モデル

IAMは「誰（principal）が、どのリソースに対して、何（roleに含まれるpermission）をできるか」を制御する。

- **Principal**: ユーザー、グループ、サービスアカウント等
- **Role**: permission の集合
- **Policy**: principal と role の結び付け
- **Resource hierarchy**: organization → folder → project → individual resource

## サービスアカウント

人ではなくワークロードのID。Compute Engine VM等にアタッチすると、アプリはメタデータサーバー経由で短命な認証情報を取得できる。

推奨:

- ワークロードごとに専用サービスアカウントを使う。
- 必要な最小ロールを、可能な限り狭いリソースに付与する。
- サービスアカウントキーの作成・配布を避ける。
- Google Cloud 上では ADC とアタッチ済みサービスアカウントを利用する。

## よくある混同

- サービスアカウントにリソース権限を与えることと、ユーザーにそのサービスアカウントを使用する権限（`iam.serviceAccounts.actAs`）を与えることは別。
- OAuthスコープは旧来の追加制限として登場することがあるが、最終的なアクセスにはIAM権限が必要。新しい設計では広いスコープ＋IAM最小権限が一般的。

## 重要語

`principal`、`role`、`permission`、`policy`、`service account`、`ADC`、`short-lived credentials`、`least privilege`、`iam.serviceAccounts.actAs`

## 公式ドキュメント

- [Compute Engine のサービスアカウント](https://cloud.google.com/compute/docs/access/service-accounts)
- [Google Cloud の認証](https://cloud.google.com/docs/authentication)
