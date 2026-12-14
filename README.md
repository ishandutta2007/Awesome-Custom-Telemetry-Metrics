<p align="center">
  <img src="assets/banner.svg" alt="Awesome Custom Telemetry & Metrics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/OpenTelemetry-Compatible-blueviolet?style=flat-square&logo=opentelemetry" alt="OpenTelemetry Compatible" />
  <img src="https://img.shields.io/badge/Prometheus-Ecosystem-E6522C?style=flat-square&logo=prometheus" alt="Prometheus Ecosystem" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Custom Telemetry & Metrics

## 📈 Top Custom Telemetry, Time-Series Databases & Observability Metrics Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  

*Focused on High-Scale Time-Series Storage, OpenTelemetry Metrics Pipelines, Prometheus Remote-Write Engines, Cardinality Control & Custom Application Instrumentation*  

**Last updated: December 2026**

This repository tracks notable **SaaS observability platforms** and **open-source time-series projects** for **Custom Telemetry & Metrics**. These tools ingest, aggregate, downsample, store, and query custom application KPIs, OpenTelemetry histograms/counters/gauges, StatsD streams, and high-cardinality operational metrics across cloud-native, Kubernetes, and edge infrastructure.

Whether you are an SRE, observability engineer, or platform architect evaluating **Datadog**, **Grafana Cloud**, **Chronosphere**, **New Relic**, or self-hosted **Prometheus**, **VictoriaMetrics**, **Netdata**, and **ClickHouse**, this guide helps you compare pricing, free-tier limits, company scale, and GitHub community adoption.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global observability, APM, and custom telemetry metrics market is estimated at **$25B–$30B+ annually** (growing at ~12–15% CAGR), driven by cloud-native microservices, Kubernetes adoption, and AI/LLM infrastructure monitoring. The sector is **moderately fragmented**: while public giants (ServiceNow, Datadog, Dynatrace, New Relic) command significant enterprise share, open-source standards (**OpenTelemetry**, **Prometheus**) and specialized high-cardinality challengers (**Grafana Labs**, **VictoriaMetrics**, **Chronosphere**, **ClickHouse**) prevent a winner-take-all monopoly.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, per-second telemetry collection and storage engine featuring a custom high-compression database (`dbengine`) and zero-config application metric collectors.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  The open-source analytics and interactive visualization platform for querying custom time-series metrics across Prometheus, Mimir, VictoriaMetrics, InfluxDB, and ClickHouse.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  CNCF-graduated monitoring system and dimensional time-series database featuring pull-based scraping, OTLP receiver support, PromQL, and multi-language instrumentation SDKs.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Column-oriented OLAP database widely used for storing ultra-high-cardinality custom wide events, logs, and dimensional metrics with sub-second SQL aggregations.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native observability platform built on ClickHouse unifying custom metrics, distributed traces, and logs in a single self-hosted or cloud interface.

- **[InfluxDB](https://github.com/influxdata/influxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers)  
  Purpose-built open-source time-series database written in Rust and Go supporting high-throughput custom metrics, IoT sensor streams, and SQL/InfluxQL queries.

- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Application performance monitor and observability analysis platform for distributed systems, supporting OpenTelemetry metrics, service mesh telemetry, and custom MAL/LAL pipelines.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series SQL database packaged as a PostgreSQL extension featuring automatic hypertable partitioning, columnar compression, and continuous aggregates.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native observability platform written in Rust for logs, metrics, and traces with S3-backed Parquet storage and PromQL/SQL querying.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance observability data pipeline written in Rust capable of converting logs into custom metrics (`log_to_metric`), aggregating histograms, and routing to any TSDB.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective, Prometheus-compatible open-source time-series database and monitoring solution delivering up to 7x better data compression and lower RAM usage at massive scale.

- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  Plugin-driven server agent written in Go with 300+ input and output plugins for collecting custom application, database, hardware, and network metrics.

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  Ultra-fast open-source time-series database built in Java/C++ with SIMD acceleration and native InfluxDB Line Protocol (ILP) ingestion for sub-millisecond metric analytics.

- **[Thanos](https://github.com/thanos-io/thanos)** [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)  
  CNCF-incubating highly available Prometheus extension adding global federated querying, unlimited S3/GCS object-storage retention, and automatic metric downsampling.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-neutral telemetry proxy and processing pipeline receiving, aggregating, transforming, and exporting custom OTLP, Prometheus, and StatsD metrics.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![GitHub_Stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white)](https://github.com/GreptimeTeam/greptimedb/stargazers)  
  Cloud-native, distributed open-source time-series database written in Rust unifying metrics, logs, and events atop S3 object storage with SQL and PromQL support.

- **[Graphite (Graphite-Web)](https://github.com/graphite-project/graphite-web)** [![GitHub_Stars](https://img.shields.io/github/stars/graphite-project/graphite-web?style=social&color=white)](https://github.com/graphite-project/graphite-web/stargazers)  
  Classic, battle-tested open-source enterprise graphing and numeric time-series storage system supporting hierarchical metric paths and rich mathematical functions.

- **[Cortex](https://github.com/cortexproject/cortex)** [![GitHub_Stars](https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white)](https://github.com/cortexproject/cortex/stargazers)  
  CNCF-incubating horizontally scalable, multi-tenant Prometheus-as-a-Service storage engine supporting high-availability metric ingestion and PromQL evaluation.

- **[Grafana Mimir](https://github.com/grafana/mimir)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/mimir?style=social&color=white)](https://github.com/grafana/mimir/stargazers)  
  Horizontally scalable, multi-tenant open-source time-series database designed for 1B+ active series with object-storage persistence, query sharding, and Prometheus compatibility.

- **[OpenTSDB](https://github.com/OpenTSDB/opentsdb)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenTSDB/opentsdb?style=social&color=white)](https://github.com/OpenTSDB/opentsdb/stargazers)  
  Distributed, scalable time-series database built atop Apache HBase and Cassandra engineered to store and serve billions of custom data points per day.

- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  OpenTelemetry-native APM and metrics tool backed by ClickHouse for querying custom metrics, traces, and logs with low storage overhead.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  OpenTelemetry Collector distribution with native Prometheus scraping, remote-write WAL buffering, and component-based metric relabeling pipelines.

- **[Prometheus Pushgateway](https://github.com/prometheus/pushgateway)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/pushgateway?style=social&color=white)](https://github.com/prometheus/pushgateway/stargazers)  
  Essential open-source bridge allowing ephemeral and batch jobs to expose custom metrics to Prometheus.

- **[Sloth](https://github.com/slok/sloth)** [![GitHub_Stars](https://img.shields.io/github/stars/slok/sloth?style=social&color=white)](https://github.com/slok/sloth/stargazers)  
  Easy-to-use Prometheus SLO generator creating multi-window, multi-burn-rate recording and alerting rules from custom SLI metrics.

- **[Perses](https://github.com/perses/perses)** [![GitHub_Stars](https://img.shields.io/github/stars/perses/perses?style=social&color=white)](https://github.com/perses/perses/stargazers)  
  CNCF-sandboxed, GitOps-friendly open-source dashboarding and visualization tool for Prometheus and custom telemetry metrics.

- **[OpenMetrics](https://github.com/OpenObservability/OpenMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenObservability/OpenMetrics?style=social&color=white)](https://github.com/OpenObservability/OpenMetrics/stargazers)  
  CNCF standard specification and reference parser for transmitting cloud-native metrics at scale with native exemplar and histogram support.

- **[Pyrra](https://github.com/pyrra-dev/pyrra)** [![GitHub_Stars](https://img.shields.io/github/stars/pyrra-dev/pyrra?style=social&color=white)](https://github.com/pyrra-dev/pyrra/stargazers)  
  Kubernetes-native SLO management tool for Prometheus that automates error-budget tracking and burn-rate alerts from custom SLIs.

- **[StatsD Exporter (Prometheus)](https://github.com/prometheus/statsd_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/statsd_exporter?style=social&color=white)](https://github.com/prometheus/statsd_exporter/stargazers)  
  Open-source bridge capturing UDP/TCP StatsD & DogStatsD custom metrics and exposing them for Prometheus scraping.

### 🧩 Frameworks for Building Custom Systems

Combine **OpenTelemetry SDKs + Collector** (instrumentation & aggregation), **VictoriaMetrics / Grafana Mimir / GreptimeDB** (high-scale time-series storage), **Grafana / Perses** (visualization & alerting), and **Pyrra / Sloth** (SLO tracking) for a sovereign Custom Telemetry & Metrics stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Custom-Telemetry-Metrics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Custom-Telemetry-Metrics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Custom Telemetry & Metrics**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and sharing it with your team or community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free-tier limits, company valuations, and GitHub Stars_Counts are point-in-time estimates and may change. Always verify current details on the official vendor or project pages.
