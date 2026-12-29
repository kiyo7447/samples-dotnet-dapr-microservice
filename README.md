> [!IMPORTANT]
> このリポジトリは [samples-dotnet](https://github.com/kiyo7447/samples-dotnet/tree/main/dapr-microservice) に統合しました。今後の更新は統合先で行います。

# .NET マイクロサービスのサンプル（Dapr / Kubernetes）

.NETで作る、シンプルなマイクロサービスのサンプルです。

## 構成

| フォルダ | 内容 |
|---|---|
| [`SimpleAPI`](./SimpleAPI/SimpleAPI) | Minimal APIによる最小構成のWeb API |
| `SimpleDaprAPI` | Daprを使ったフロントエンドとバックエンド。Tyeで起動する構成 |
| `SimpleDaprKubernetesAPI` | `SimpleDaprAPI` のKubernetes向けの構成 |
| `ReactAnd.NETCore6.0WebAPISample` | Reactから呼び出すことを想定したWeb API（`MoviesAPI`）。SQL Serverを使用 |

`SimpleDaprAPI` と `SimpleDaprKubernetesAPI` の `components/` には、Daprのpub/subと状態ストアの設定があります。

## 環境

- .NET 6 / .NET 7
- Docker、Dapr、Project Tye（使用するサンプルによります）
