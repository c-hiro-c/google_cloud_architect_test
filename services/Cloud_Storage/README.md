# Cloud Storage

## 何をするサービスか

バケットにオブジェクトを保存する、耐久性の高いマネージド**オブジェクトストレージ**。通常のPOSIX共有ファイルシステムとは異なる。

## 429 / 5xx の再試行

`408`、`429`、`5xx`、ソケットタイムアウト等は一時的エラーとして再試行候補になる。

推奨パターン:

1. 指数バックオフで待機時間を増やす。
2. jitter を加えて、多数クライアントの同時再試行を避ける。
3. 最大待機時間・試行回数・全体タイムアウトを設ける。
4. 冪等な操作だけを再試行するか、generation / metageneration の事前条件で安全にする。

認証エラーや不正なリクエストは、設定を直さず再試行しても解決しない。

## 暗号鍵の3分類

| 方式 | 鍵の管理 | ポイント |
|---|---|---|
| Google-managed encryption | Google | 既定。利用者の鍵管理が不要 |
| CMEK | Cloud KMS上の鍵を顧客が管理 | IAM、ローテーション、無効化を制御可能 |
| CSEK | 生のAES-256鍵を顧客がリクエストごとに提供 | Googleは鍵を永続保存しない。紛失すると復号不能 |

### CSEK

- AES-256鍵を標準 Base64 でエンコードして渡す。
- 鍵はアップロード・ダウンロード等、必要な各操作で提供する。
- 鍵そのものではなくハッシュだけが保存される。
- 安全なバックアップとローテーションは利用者責任。
- TLS/HTTPS が必須。

現行CLI例:

```bash
gcloud storage cp local-file gs://BUCKET/OBJECT \
  --encryption-key=BASE64_AES_256_KEY
```

旧問題では `.boto` の `encryption_key` と `gsutil` の組み合わせが正答になる場合がある。`gcloud config` と `gsutil` は別の設定体系なので混同しない。

## gcsfuse と Filestore の違い

Cloud Storage FUSE はバケットをファイルシステムのようにマウントするが、Cloud Storage はあくまでオブジェクトストレージであり、POSIX準拠ではない。共有POSIX/NFSが明示されたら Filestore を優先検討する。

## 重要語

`object`、`bucket`、`CSEK`、`CMEK`、`AES-256`、`Base64`、`exponential backoff`、`jitter`、`idempotency`、`generation-match`

## 公式ドキュメント

- [再試行戦略](https://cloud.google.com/storage/docs/retry-strategy)
- [顧客指定暗号鍵（CSEK）](https://cloud.google.com/storage/docs/encryption/customer-supplied-keys)
- [CSEKを使用する](https://cloud.google.com/storage/docs/encryption/using-customer-supplied-keys)
