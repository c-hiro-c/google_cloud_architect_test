# Cloud Filestore

## 何をするサービスか

Google Cloud のフルマネージド ファイルサーバー。NFSを使い、複数の Compute Engine VM、GKEノード、オンプレミスマシン等から同じファイルシステムへ同時アクセスできる。

## 選択する要件

- POSIX互換のファイル操作が必要
- 複数クライアントで共有マウントしたい
- NFSを使う既存アプリを大きく変更したくない
- ファイルサーバー自体の管理を減らしたい

## ストレージ比較

| 種類 | 代表サービス | 主な用途 |
|---|---|---|
| オブジェクト | Cloud Storage | 非構造化データ、バックアップ、静的コンテンツ |
| ブロック | Persistent Disk / Hyperdisk | VMのOS・データディスク |
| ファイル | Filestore | NFS、共有POSIXファイルシステム |

Cloud Storage FUSEでバケットをマウントしても、Cloud StorageがPOSIXファイルシステムになるわけではない。ファイルロック、名前変更、一貫性、メタデータ等の意味論を要件と照合する。

## ネットワーク

Filestore は、共有VPCを含む同一VPC上のクライアントから接続できる。Cloud VPN / Cloud Interconnect を介したオンプレミス接続も可能。NFSポートやファイアウォール、IP範囲を設計する。

## 重要語

`NFSv3`、`NFSv4.1`、`POSIX`、`shared filesystem`、`file storage`、`multiple readers/writers`、`mount`

## 公式ドキュメント

- [Filestore の概要](https://cloud.google.com/filestore/docs/overview)
