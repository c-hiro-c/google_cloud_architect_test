# Compute Engine

## 何をするサービスか

Google Cloud 上で仮想マシン（VM）を実行する IaaS。OS、マシンタイプ、ディスク、ネットワーク、可用性構成を細かく制御できる一方、ゲストOSやアプリの運用責任は利用者側に残る。

## PCAでの判断軸

- 既存アプリを大きく変えず移行する: Compute Engine が候補。
- OSレベルの制御や特殊ソフトウェアが必要: Compute Engine が候補。
- インフラ管理を最小化したい対応ランタイムのWebアプリ: App Engine や Cloud Run も比較する。
- 複数の同一VMを負荷分散・自動修復・スケールさせる: マネージド インスタンス グループ（MIG）。

## パフォーマンス調査

原因不明の性能低下では、まず Cloud Monitoring と Cloud Logging を使う。主な観測対象は次のとおり。

- CPU使用率
- メモリ使用率（詳細取得には Ops Agent が必要）
- ディスク throughput / IOPS / 使用量
- ネットワーク送受信量、接続数
- アプリケーションログ、OSログ

原因を特定する前に、マシンタイプ変更や再起動、DB復元を行うのは第一手になりにくい。

## Rightsizing Recommender

マシンタイプ推奨（rightsizing recommendation）は、Cloud Monitoring が収集した**過去8日間**のシステムメトリクスを基に、VMのマシンタイプ変更を提案する。

典型的な移行手順:

1. オンプレミスと同等のCPU・メモリで安全に移行する。
2. 通常の業務負荷を流してメトリクスを集める。
3. Recommender の提案を確認する。
4. 季節性、ピーク、SLO、将来需要を加味して変更を判断する。

推奨は自動的な正解ではない。短い観測期間に現れない月次・季節ピークがある場合は特に検証が必要。

## 重要語

- `machine type`: vCPUとメモリ等の組み合わせ
- `instance template`: MIG がVMを作るための不変テンプレート
- `MIG`: 同一構成VM群の自動修復、負荷分散、autoscalingを管理
- `rightsizing`: 実際の利用量に合わせたリソース適正化
- `Recommender`: 利用状況を分析して最適化案を提示する仕組み

## 公式ドキュメント

- [Compute Engine のパフォーマンス問題のトラブルシューティング](https://cloud.google.com/compute/docs/troubleshooting/troubleshooting-performance)
- [VMへのマシンタイプ推奨の適用](https://cloud.google.com/compute/docs/instances/apply-machine-type-recommendations-for-instances)
