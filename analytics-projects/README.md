# Data Analytics Portfolio

Two end-to-end data projects.

| Project | Question it answers | Stack |
|---|---|---|
| [Customer 360 and Marketing Attribution](customer-360-attribution) | Which marketing channels actually bring in revenue, and where should budget move? | BigQuery, dbt Core, SQL, Python, Tableau |
| [Retail and Supply Chain Control Tower](supply-chain-control-tower) | Is something about to go wrong with stock or deliveries, and can we act before it costs sales? | PostgreSQL, Airflow, Python, Prophet, Superset, Docker |

Live site: **YOUR-VERCEL-URL**

The site is a Next.js app in `web/`. It shows exported results from both projects. Each project folder has its own README with full setup steps.

## Repository layout

```
customer-360-attribution/            dbt project, export script, tests, screenshots/
supply-chain-control-tower/   docker-compose, Airflow DAGs, pipeline code, tests, screenshots/
web/                                       Next.js site deployed on Vercel
```

## Customer 360 and Marketing Attribution

Takes GA4 web sessions and purchases, links them to a simulated CRM, scores customers with RFM, and compares four attribution models to get channel ROI and cost per order.

How it works:

```mermaid
flowchart LR
  A[GA4 sample events<br/>BigQuery public data] --> B[stg_events]
  B --> C[sessions, orders]
  D[simulated CRM and identity map] --> E[customer_profile]
  C --> E
  C --> F[attribution_touchpoints<br/>30 day lookback]
  F --> G[attribution_long<br/>first, last, linear, time decay]
  G --> H[channel and campaign ROI]
  E --> I[RFM segments]
  H & I --> J[CSV / JSON export]
  J --> K[Tableau and web site]
```

What it does:
- Maps GA4 source and medium to channels (Paid Search, Organic Search, Affiliate, Referral, Direct). Traffic from the store's own domain is labelled Internal and gets no credit. Hidden or missing sources are Unattributed.
- Builds each order's journey from the customer's sessions in the 30 days before purchase.
- Credits revenue four ways: first touch, last touch, linear, and time decay with a 7 day half-life.
- Scores customers on recency, frequency and monetary value, and groups them into Champions, Loyal, Recent, At Risk, Needs Attention and Lost.
- Computes ROI, ROAS and cost per order per channel, and flags channels where last touch gives a very different answer from the other models.
- dbt tests check that every model distributes exactly the total revenue, that credit weights sum to 1 per order, and that keys are unique.

Run it (BigQuery sandbox is enough, no billing account needed):

```
cd customer-360-attribution
pip install -r requirements.txt
gcloud auth application-default login
cp profiles.yml.example ~/.dbt/profiles.yml    # put your project id in it
dbt debug
dbt run
dbt test
```

Export the marts for Tableau and the site: set `GCP_PROJECT`, then `python scripts/export_marts.py`.

## Retail and Supply Chain Control Tower

An hourly pipeline that watches inventory, deliveries and suppliers, flags problems early, and sends alerts.

```mermaid
flowchart LR
  A[DataCo CSV] --> B[(raw)]
  B -->|hourly replay| C[(core)]
  C --> D[KPIs]
  C --> E[anomaly detection]
  C --> F[what-if scenarios]
  C -->|daily| G[Prophet forecast]
  D & E & F & G --> H[(mart)]
  E --> I[Slack alerts]
  H --> J[Superset]
```

What it does:
- Tracks four KPIs: stock-out rate, on-time delivery, supplier lead time (average and p90), and days of inventory.
- Flags unusual supplier delays and category demand spikes with a z-score against the previous 14 runs. A flag needs both z of at least 3 and a practical minimum change, so a flat baseline does not cause false alarms.
- Sends Slack alerts (or logs them if no webhook is set). Each alert key is sent at most once per 24 hours, and a higher severity counts as a new alert.
- Forecasts demand for the biggest categories with Prophet, backtests it on a 14 day holdout, and compares the forecast with current stock to give days of cover.
- Answers "what if supplier X is N days late?" for 0 to 14 days: products at risk, units short and revenue at risk.
- Runs data quality checks on every run, and the run fails if one fails.

Run it (needs Docker, Python 3.10+, and the DataCo CSV from Kaggle saved as `data/DataCoSupplyChainDataset.csv`):

```
cd supply-chain-control-tower
pip install -r requirements.txt
docker compose up -d --build
python scripts/load_dataco.py data/DataCoSupplyChainDataset.csv
python scripts/fast_forward.py --cycles 40
```

Airflow is at http://localhost:8080 and Superset at http://localhost:8088. To see an alert, run `python scripts/inject_delay.py --supplier S03 --days 7`, then `python scripts/fast_forward.py --cycles 2`.

Tests: `pytest` inside the project folder.

## Real and simulated data

| Part | Real or simulated |
|---|---|
| Customer 360: sessions, purchases, revenue, per-session channel | Real (GA4 sample dataset, Nov 2020 to Jan 2021) |
| Customer 360: CRM customers, device-to-customer mapping, ad spend | Simulated, generated in SQL from hashes so reruns match |
| Control Tower: orders, products, sales, scheduled and actual shipping days | Real (DataCo Smart Supply Chain dataset) |
| Control Tower: suppliers, inventory, reorder points, purchase orders | Simulated |
| Control Tower: hourly "live" feed | Simulated: each run replays the next slice of historical orders |

The Control Tower page on the website currently shows demo data from a run on generated orders, with a supplier delay injected on purpose. It is not real company data.

## Limitations

- Customer 360: only about a quarter of buyers touch more than one channel, so for the rest all four attribution models agree. Ad spend is simulated, so ROI figures show the method, not real returns. The data covers three months, so the lookback is cut short for November orders.
- Control Tower: inventory and suppliers are simulated, so absolute numbers are illustrative. The injected delay is a demo control, not a real incident. The forecast is a basic model (trend and weekly seasonality), and its backtest error is stored with it.
- Superset and Airflow run locally, so the submission uses screenshots for them.
