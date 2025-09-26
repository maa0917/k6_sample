# k6 + InfluxDB + Grafana ローカル環境

## セットアップ

```bash
docker compose up -d
```

## アクセス先

- **Grafana** → http://localhost:3000
  - ID: admin / PW: admin
- **InfluxDB** → http://localhost:8086

## k6 の実行

```bash
k6 run --out influxdb=http://localhost:8086/k6 script.js
```

## Grafana の設定

1. Grafana にログイン
2. Connections → Data sources → Add data source → InfluxDB を選択
3. 以下の設定を入力：
   - URL: `http://influxdb:8086`
   - Database: `k6`
4. Save & Test が成功すればOK
5. Dashboards → Import から公式 k6 ダッシュボード (ID: 2587) を読み込み
6. Data source に InfluxDB を選んで Import

## 確認

k6 を実行すると InfluxDB に結果が保存される。  
