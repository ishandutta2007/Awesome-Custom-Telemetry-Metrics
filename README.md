# Awesome-Custom-Telemetry-Metrics

## Top Custom Telemetry & Metrics Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on High-Scale Time-Series Storage, OpenTelemetry Metrics Pipelines, Prometheus Remote-Write Engines, Cardinality Control & Custom App Instrumentation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Custom Telemetry & Metrics**. These tools ingest, aggregate, downsample, store, and query custom application KPIs, OpenTelemetry histograms/counters/gauges, StatsD streams, and high-cardinality operational metrics across cloud-native and edge infrastructure.



**Examples** include Datadog Custom Metrics, Grafana Cloud (Mimir), Chronosphere, Promscale (Timescale), InfluxDB Cloud, VictoriaMetrics, New Relic, Honeycomb, Lightstep (ServiceNow Cloud Observability), and Axiom (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for high-performance time-series databases (`Prometheus`, `VictoriaMetrics`, `Grafana Mimir`, `Thanos`, `InfluxDB`, `TimescaleDB`, `QuestDB`, `GreptimeDB`), telemetry instrumentation & collection pipelines (`OpenTelemetry Collector`, `Vector`, `Telegraf`, `Grafana Alloy`), and metric aggregation proxies (`StatsD Exporter`, `Carbonapi / Graphite`) — ideal for SREs, observability engineers, and platform architects building scalable custom metrics infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)** | Metric and distributed trace platform correlating custom service metrics directly with deployment changes, SLOs, and upstream/downstream dependencies. | Custom enterprise quote (billed by active time series & ingested GB) | No public self-serve free trial; enterprise PoC/demo via sales (EoL scheduled Mar 2026) | ServiceNow (NYSE: NOW): ~$10B+ revenue / ~$200B+ market cap ($512M Lightstep acquisition) |
| **[Datadog Custom Metrics](https://datadoghq.com)** | Cloud observability platform supporting DogStatsD, OpenTelemetry, and agent-based custom application metrics with real-time distribution percentiles, forecasting, and anomaly alerts. | $15/host/mo (Infra Pro, includes 100 custom metrics/host; overages $5/100 metrics/mo) | Free forever: up to 5 hosts, 1-day metric retention; 14-day full-feature free trial | Datadog (NASDAQ: DDOG): ~$2.6B+ revenue / ~$45B+ market cap |
| **[Grafana Cloud Metrics (Managed Mimir)](https://grafana.com)** | Horizontally scalable, multi-tenant Prometheus and OpenTelemetry metrics service offering long-term object storage retention, adaptive metrics cardinality reduction, and global PromQL. | $19/mo (Pro plan base + usage) | Free forever: 10,000 active metrics series, 50 GB logs, 50 GB traces, 3 users, 14-day retention | Grafana Labs: ~$600M+ ARR / ~$9B valuation |
| **[New Relic Metrics & Events](https://newrelic.com)** | Dimensional metrics platform unifying OpenTelemetry, Prometheus remote-write, and custom event APIs with NRQL querying and automated baseline alerting. | $0.40/GB data ingest + $10/mo first full user ($99/mo additional on Standard) | Free forever: 100 GB/mo data ingest, 1 full platform user, unlimited basic users, 500 synthetic checks/mo | New Relic: ~$930M–$970M revenue / $6.5B take-private valuation |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability platform engineered specifically for massive Prometheus and OpenTelemetry metric scale with real-time control-plane shaping and cardinality management. | Custom enterprise quote (billed on persisted writes / DPPS) | No public self-serve free trial or free tier; targeted enterprise PoC via sales | Chronosphere: ~$150M–$160M+ ARR / $3.4B acquisition by Palo Alto Networks ($1.6B prior valuation) |
| **[Timescale Cloud (Promscale Lineage)](https://timescale.com)** | Cloud-native PostgreSQL time-series and analytical database powering high-ingest telemetry metrics, continuous aggregates, and full SQL + PromQL compatibility. | ~$30/mo (Performance plan compute, billed hourly + ~$0.18/GiB-mo storage) | 30-day free trial on Performance plan (often with $1,000 promotional trial credit) | Timescale: ~$30M+ est. revenue / $1B+ unicorn valuation |
| **[InfluxDB Cloud (InfluxData)](https://influxdata.com)** | Serverless and dedicated cloud time-series database built on Apache Arrow and Parquet supporting SQL, InfluxQL, and Telegraf custom metric ingestion. | Usage-based pay-as-you-go (billed by data ingest, query count, storage, and egress) | Free forever: 5 MB/5-min write rate, 300 MB/5-min query rate, 30-day retention, 2 buckets | InfluxData: ~$30M–$75M est. revenue / ~$250M–$500M est. valuation |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality observability platform combining wide structured events and OpenTelemetry metrics with BubbleUp visual outlier detection. | $150/mo (Pro plan: 50M events & 250M time-series data points/mo) | Free forever: 20M events/mo, 100M time-series data points/mo, 60-day retention | Honeycomb: ~$27M–$44M est. ARR / $480M Series C valuation |
| **[Axiom](https://axiom.co)** | Serverless telemetry and event datastore enabling high-cardinality metric queries, streaming aggregations, and low-cost object-storage retention. | $25/mo platform fee + usage (includes 1 TB/mo ingest, 100 GB storage) | Free forever: 500 GB/mo data ingest, 10 GB-hrs/mo query compute, 25 GB storage, 30-day retention | Axiom: $41.4M total VC funding (Series B) |
| **[VictoriaMetrics Cloud](https://victoriametrics.com)** | Managed single-node and clustered VictoriaMetrics service providing high-compression Prometheus/OTLP metrics storage with predictable ingestion pricing. | ~$190/mo (entry-level managed tier: ~500k active series, ~16.6k datapoints/sec) | Cloud free trial available via sales/onboarding (open-source self-hosted version is free forever with no limits) | VictoriaMetrics: ~$5M–$10M est. ARR (bootstrapped/private) |



## Open-Source GitHub Projects



- **[Prometheus](https://github.com)**  

  CNCF-graduated monitoring system and dimensional time-series database featuring pull-based scraping, OTLP receiver support, PromQL, and multi-language instrumentation SDKs.



- **[VictoriaMetrics](https://github.com)**  

  Fast, cost-effective, Prometheus-compatible open-source time-series database and monitoring solution delivering up to 7x better data compression and lower RAM usage at massive scale.



- **[Grafana Mimir](https://github.com)**  

  Horizontally scalable, multi-tenant open-source time-series database designed for 1B+ active series with object-storage persistence, query sharding, and Prometheus compatibility.



- **[Thanos](https://github.com)**  

  CNCF-incubating highly available Prometheus extension adding global federated querying, unlimited S3/GCS object-storage retention, and automatic metric downsampling.



- **[InfluxDB](https://github.com)**  

  Purpose-built open-source time-series database written in Rust and Go supporting high-throughput custom metrics, IoT sensor streams, and SQL/InfluxQL queries.



- **[TimescaleDB](https://github.com)**  

  Open-source time-series SQL database packaged as a PostgreSQL extension featuring automatic hypertable partitioning, columnar compression, and continuous aggregates.



- **[QuestDB](https://github.com)**  

  Ultra-fast open-source time-series database built in Java/C++ with SIMD acceleration and native InfluxDB Line Protocol (ILP) ingestion for sub-millisecond metric analytics.



- **[GreptimeDB](https://github.com)**  

  Cloud-native, distributed open-source time-series database written in Rust unifying metrics, logs, and events atop S3 object storage with SQL and PromQL support.



- **[OpenTelemetry Collector](https://github.com)**  

  Vendor-neutral telemetry proxy and processing pipeline receiving, aggregating, transforming, and exporting custom OTLP, Prometheus, and StatsD metrics.



- **[Telegraf](https://github.com)**  

  Plugin-driven server agent written in Go with 300+ input and output plugins for collecting custom application, database, hardware, and network metrics.



- **[Vector](https://github.com)**  

  High-performance observability data pipeline written in Rust capable of converting logs into custom metrics (`log_to_metric`), aggregating histograms, and routing to any TSDB.



- **[Grafana Alloy](https://github.com)**  

  OpenTelemetry Collector distribution with native Prometheus scraping, remote-write WAL buffering, and component-based metric relabeling pipelines.



- **[Cortex](https://github.com)**  

  CNCF-incubating horizontally scalable, multi-tenant Prometheus-as-a-Service storage engine supporting high-availability metric ingestion and PromQL evaluation.



- **[OpenTSDB](https://github.com)**  

  Distributed, scalable time-series database built atop Apache HBase and Cassandra engineered to store and serve billions of custom data points per day.



- **[Graphite (Carbon / Whisper)](https://github.com)**  

  Classic, battle-tested open-source enterprise graphing and numeric time-series storage system supporting hierarchical metric paths and rich mathematical functions.



- **[Netdata](https://github.com)**  

  Real-time, per-second telemetry collection and storage engine featuring a custom high-compression database (`dbengine`) and zero-config application metric collectors.



- **[StatsD Exporter (Prometheus)](https://github.com)** & **[Prometheus Pushgateway](https://github.com)**  

  Essential open-source bridges capturing UDP/TCP DogStatsD metrics and ephemeral batch-job custom metrics for scraping into Prometheus-compatible backends.



- **[OpenMetrics](https://github.com)**  

  CNCF standard specification and reference parser for transmitting cloud-native metrics at scale with native exemplar and histogram support.



### Additional Strong Open-Source Options



- **[Grafana](https://github.com)** and **[Perses](https://github.com)** for querying and visualizing custom time-series metrics across Prometheus, Mimir, VictoriaMetrics, and InfluxDB.

- **[ClickHouse](https://github.com)** for storing ultra-high-cardinality custom wide events and dimensional metrics with sub-second SQL aggregations.

- **[OpenTelemetry SDKs (Go, Python, Java, Rust, Node.js, .NET)](https://github.com)** for instrumenting custom counters, gauges, and exponential histograms directly inside application code.

- **[Sloth](https://github.com)** and **[Pyrra](https://github.com)** for generating multi-window, multi-burn-rate SLO recording rules from custom SLI metrics.

- Many community **VictoriaMetrics `vmagent` & Prometheus Relabeling** configs for dropping noisy high-cardinality labels before storage ingestion.



**Frameworks for building custom systems**: Combine **OpenTelemetry SDKs + Collector** (instrumentation & aggregation), **VictoriaMetrics / Grafana Mimir / GreptimeDB** (high-scale time-series storage), **Grafana / Perses** (visualization & alerting), and **Pyrra / Sloth** (SLO tracking) for a sovereign Custom Telemetry & Metrics stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer
