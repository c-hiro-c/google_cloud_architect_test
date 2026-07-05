# GKE Autoscaling

## スケーリングの層

GKEでは「何を増減するか」を区別する。

| 機能 | 増減対象 | 主な判断材料 |
|---|---|---|
| Horizontal Pod Autoscaler (HPA) | Pod数 | CPU、メモリ、カスタム/外部メトリクス |
| Vertical Pod Autoscaler (VPA) | Podのrequests | 過去・現在の利用量 |
| Cluster Autoscaler | ノード数 | スケジュール不能Podとリソースrequests |
| Node Auto-Provisioning | ノードプール | ワークロード要件 |

## Cluster Autoscaler

Standardクラスタのノードプールを、指定した最小・最大範囲で自動的に増減する。現在の負荷率だけでなく、Podのリソース `requests` とスケジューリング可否を重視するため、requestsを適切に設定することが重要。

既存ノードプールで有効化する一般形:

```bash
gcloud container clusters update CLUSTER_NAME \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10 \
  --node-pool=POOL_NAME \
  --location=LOCATION
```

リージョンクラスタでは `--min-nodes` / `--max-nodes` がゾーン単位として解釈される場合がある。ノードプール全体の値を指定する現行オプションとして `--total-min-nodes` / `--total-max-nodes` もある。

## ひっかけポイント

- `gcloud container clusters resize` は固定サイズへの手動変更で、autoscalingの有効化ではない。
- Compute Engine インスタンスへタグを付けても、GKE Cluster Autoscalerの設定にはならない。
- 既存クラスタを更新できるので、通常は新規クラスタ作成・再デプロイは不要。
- 古い問題の `gcloud alpha` は当時の表記。現行では通常 `gcloud container ...` を使う。
- AutopilotではノードのプロビジョニングをGoogleが管理するため、Standardと同じノード管理は不要。

## 重要語

`Cluster Autoscaler`、`node pool`、`min-nodes`、`max-nodes`、`total-min-nodes`、`total-max-nodes`、`resource requests`、`unschedulable Pod`、`HPA`、`VPA`

## 公式ドキュメント

- [GKEクラスタの自動スケーリング](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-autoscaler)
- [`gcloud container clusters update`](https://cloud.google.com/sdk/gcloud/reference/container/clusters/update)
