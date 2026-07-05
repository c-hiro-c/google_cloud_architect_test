# Cloud Identity / Google Cloud Directory Sync

## ハイブリッドIDの構成

オンプレミス Active Directory（AD）を権威あるIDソースとして維持し、Google Cloudを利用する典型構成は次の2本立て。

1. **ユーザープロビジョニング**: Google Cloud Directory Sync（GCDS）で、ADのユーザーとグループを Cloud Identity / Google Workspace へ同期する。
2. **認証**: SAML SSO を構成し、ログインをAD側のIdP（例: AD FS）へ委任する。

## GCDS

- Google提供の無償ツール。
- 通常は既存のオンプレミス環境で動かす。
- AD → Cloud Identity / Google Workspace の一方向同期。
- ユーザー、グループ、削除等のライフサイクルを同期する。
- パスワードは同期しない。

## SAML SSO

- 認証時にGoogleから外部IdPへ処理を委任する。
- AD側のパスワード、MFA、認証ポリシーを維持できる。
- 事前に対象ユーザーがCloud Identityへプロビジョニングされている必要がある。

## 試験での切り分け

| 要件 | 仕組み |
|---|---|
| ユーザー/グループをGoogle側へ作る・削除する | GCDS |
| ADの資格情報でログインさせる | SAML SSO / AD FS等 |
| Google Cloudリソースへの権限を決める | Cloud IAM |
| Google管理サービスをオンプレミスから非公開利用 | 別のネットワーク設計。GCDSの役割ではない |

ADドメインコントローラーをCompute Engineへ複製するだけでは、Cloud Identityへのユーザー同期やGoogleへのSSOは完成しない。

## 重要語

`Cloud Identity`、`GCDS`、`Active Directory`、`AD FS`、`SAML`、`SSO`、`IdP`、`provisioning`、`federation`、`authoritative source`

## 公式ドキュメント

- [Active Directory と Google Cloud のフェデレーション](https://cloud.google.com/architecture/identity/federating-gcp-with-active-directory-introduction)
