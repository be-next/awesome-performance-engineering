# Changelog

Notable changes to this list are documented in this file, grouped by date — the list is continuously curated rather than versioned. Format inspired by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-12-12

Full review of the list: every GitHub-hosted entry was checked against the API (archived flag, repository transfer, last commit on the default branch) and every other URL was requested directly. No repository is archived or has moved since the November maintenance.

### Added

- LLM Inference Benchmarking, a new section under Performance Testing — load testing of model servers measures quantities the existing sections have no home for (time to first token, inter-token latency, token throughput), and three maintained tools now cover it: GuideLLM (vLLM project, 101 contributors), AIPerf (NVIDIA, successor to GenAI-Perf) and Inference Perf (Kubernetes Serving working group).
- OpenTelemetry eBPF Profiler (Profiling & Continuous Performance Analysis) — the whole-system profiler donated to OpenTelemetry by Elastic, distributed as a Collector receiver and implementing the OpenTelemetry profiles signal.
- Grafana MCP Server (AI-Augmented Observability) — official Grafana Labs server exposing dashboards, data source queries, alerts and incidents to AI assistants; 179 contributors, releases several times a month.
- Chrome DevTools MCP (Browser & Frontend Performance) — maintained by the Chrome DevTools team; gives coding agents access to performance traces, network and console of a live browser.
- VectorDBBench (Database Performance Testing & Benchmarking) — benchmark for vector databases with clients for many engines. The description states that Zilliz, a vendor in the category, maintains it.
- kube-burner (System & Infrastructure Benchmarking) — Kubernetes performance and scale test orchestration, CNCF sandbox since December 2023.
- Krkn (Chaos Engineering & Fault Injection) — Kubernetes chaos and resiliency testing, CNCF sandbox since December 2023.
- Apache Otava (Results Analysis & Reporting) — change-point detection for performance results, in the Apache incubator; continues the Hunter project.

### Removed

- Lightstep / ServiceNow Cloud Observability (Observability Platforms (Integrated)) — the product reached end of life on 2026-03-01 and ServiceNow announced no equivalent replacement.

### Changed

- Chronosphere — description now states that the company is part of Palo Alto Networks; the acquisition closed on 2026-01-29 and the product is still sold under its own name.
- Renamed VividCortex / SolarWinds DPM to SolarWinds Database Observability — the linked page now presents the capability under that name inside SolarWinds Observability; the former names are kept in the description for recognition.
- Chaos Monkey — stated the reason for keeping it, as the guidelines require after two years of inactivity: the last commit on the default branch dates from 2024-10-03.
- Added 🟢 to Lighthouse CI — development resumed, with commits and release v0.17.0 in December 2026.
- Removed 🟢 from BenchBase — the last commit on the default branch dates from 2025-12-13 and turns one year old the day after this review.
- Logstash now links to its GitHub repository rather than the product page, as the entry format prefers.
- Aligned four names with their official spelling: OctoPerf, Grafana Cloud k6, Hyperfoil and BenchBase.

## 2026-11-22

### Removed

- Odigos (Profiling & Continuous Performance Analysis) — the `odigos-io/odigos` repository returns 404 and no longer appears among the organization's public repositories, while its satellite repositories stay active and the site still links to the dead URL. The documentation has moved behind authentication: `docs.odigos.io` answers 401, including the quickstart path the site itself links to. The tool can no longer be evaluated from public sources, which the guidelines require.

### Changed

- Renamed HyperDX to ClickStack (Observability Platforms (Integrated)) — the repository was transferred from `hyperdxio/hyperdx` to `ClickHouse/ClickStack`, which is now the project's name. Still open source (MIT), 10k stars, pushed the day before this change. The former name is kept in the description for recognition.
- Updated four entries whose URL had become a permanent redirect: MockServer (`mock-server/mockserver` to `mockserver-monorepo`), Pyrra (`pyrra-dev` to `prometheus-community`, now noted in the description), HolmesGPT (`robusta-dev` to the project's own `HolmesGPT` organization), and Grafana Synthetic Monitoring (documentation moved under `observe-and-act`).
- Excluded `https://www.debugbear.com/` from link checking, under its own entry stating the actual cause: an intermittent TLS handshake failure, not the connection reset documented by the neighbouring group. The site answers 200 on a direct check, so the entry itself is unchanged.

## 2026-10-07

### Added

- Gigapipe (Observability Platforms (Integrated)) — ClickHouse-backed observability warehouse whose read path is protocol-compatible, serving one store over LogQL, PromQL, TraceQL and FlameQL. 33 contributors, weekly releases, developed publicly since 2018 under its former name qryn, and listed in the OpenTelemetry registry as a collector exporter. The submitted description was condensed from 294 to 200 characters to match the surrounding entries; its indicators were already correct.

## 2026-10-06

### Removed

- Neosync (Synthetic Data Generation) — repository archived after the project was acquired by Grow Therapy; its README states it is no longer actively maintained.

### Changed

- Redefined ⭐ in the legend from "Widely adopted" to "Category reference". A within-section audit found 32 entries without ⭐ carrying more stars than the lowest-starred ⭐ entry of their own section, which showed the indicator had never tracked adoption magnitude: it marks the default choice for a role, which is why HammerDB carries it at 792 stars and Telegraf does not at 17,850. The legend now says what the tags mean, and `CONTRIBUTING.md` documents the criterion for all five indicators.
- Added ⭐ to the reference profiler for each platform in Profiling & Continuous Performance Analysis: perf (Linux), async-profiler (JVM), py-spy (Python), pprof (Go), bpftrace (ad-hoc eBPF tracing) and bcc (eBPF tool collection). The section previously marked only its two continuous-profiling backends.
- Stated the reason for keeping the five entries inactive for two years or more, which the guidelines require: wrk2, wrk, Clumsy, HdrHistogram and Step CI. Step CI's commit history suggested abandonment, but its site is live and issues are still being filed in 2026 — only development has stalled.
- Audited the 🟢 indicator across all 154 GitHub-hosted entries against the last commit on the default branch rather than GitHub's `pushedAt`, which counts pushes to any branch and overstates activity. Removed 🟢 from Clumsy, HdrHistogram, Step CI, bombardier, sysbench, GoReplay, Lighthouse CI and WebPageTest, none of which had committed in over a year. Added 🟢 to AWS Distributed Load Testing, Graphite, Tsung and Anteon, which are active but carried no such tag.
- Added ⭐ to Puppeteer, Apache Superset and Sentry, where the omission contradicted a direct peer in the same section.

## 2026-10-01

### Changed

- Added the missing indicators to five entries that carried none, applied from verified status: StatsD (⭐ — the line protocol is implemented well beyond the reference daemon, whose last commit is 2025-05-20, so no 🟢), Pinpoint (🟢), Logstash (⭐🟢), mysqlslap (🟢, matching pgbench), and tc (🟢 — shipped by iproute2, last updated 2026-09-21).
- Comcast and Graphite deliberately keep no indicator. Graphite sits in Legacy & Historical, where the absence is the point. Comcast's last commit is 2025-03-20 and its last release 2015, so 🟢 would be wrong and its adoption does not reach the bar the list applies to ⭐; it needs a keep-or-remove decision before it crosses the two-year inactivity rule in March 2027.

## 2026-08-06

### Added

- PageSpeed.ONE (Browser & Frontend Performance) — synthetic speed testing combined with historical CrUX field data; the entry links to the English site since the bare domain serves the Czech locale.

### Fixed

- Restored the Keep (Alerting & Incident Response) and SpeedCurve (Browser & Frontend Performance) entries, which had lost the line break separating them from the preceding entry and no longer rendered as list items. Neither `awesome-lint` nor `markdownlint` reports this defect.

### Changed

- Rewrote the contribution guidelines: the documented entry format no longer matched the one `awesome-lint` enforces, and the guidelines still invited learning resources that the single-file list has no section for. Added a submission policy covering disclosure and bulk cross-list submissions.

## 2026-07-17

### Added

- HyperDX and Axiom (Observability Platforms).
- Odigos (Profiling & Continuous Performance Analysis).
- incident.io (Alerting & Incident Response).
- pganalyze (Database Observability).
- HolmesGPT (AI-Augmented Observability) — CNCF sandbox.
- Goose (Load & Stress Testing).
- autocannon and Criterion.rs (HTTP Benchmarking & Micro-Benchmarking) — Criterion.rs now lives under the `criterion-rs` organization; the original `bheisler` repository is unmaintained.
- NoSQLBench (Database Performance Testing & Benchmarking).
- DebugBear (Browser & Frontend Performance).
- Azure Chaos Studio (Chaos Engineering & Fault Injection).
- CodSpeed (CI/CD Integration & Performance Gates).

## 2026-07-15

### Added

- GreptimeDB (Metrics Collection & Time-Series Storage).
- py-spy, pprof, and JDK Mission Control (Profiling & Continuous Performance Analysis) — sampling and production profilers for Python, Go, and the JVM.
- OpenObserve (Observability Platforms).
- pgBadger (Database Observability).
- K8sGPT (AI-Augmented Observability) — CNCF sandbox.
- Gatus (Synthetic Monitoring).
- Fortio and k6 Studio (Load & Stress Testing).
- JMH and hyperfine (HTTP Benchmarking & Micro-Benchmarking).
- Bruno and Schemathesis (API Testing & Contract Testing).
- Unlighthouse (Browser & Frontend Performance).
- Toxiproxy (Network Simulation & Traffic Shaping).
- Bencher (CI/CD Integration & Performance Gates).

### Changed

- Replaced Grafana Beyla with OpenTelemetry eBPF Instrumentation (OBI) — Grafana Labs donated Beyla to OpenTelemetry in May 2025; `grafana/beyla` is now a downstream distribution of the upstream project.
- Moved Redash from Legacy & Historical back to Visualization & Dashboards — the project was revived as a community-maintained effort with regular releases (v26.3.0, March 2026).
- Dropped the active (🟢) indicator from Chaos Monkey — no commits since October 2024.
- Fixed NeoLoad capitalization.

### Removed

- Dredd — repository archived by its owner in November 2024; last release dates from 2021.
- Grafana OnCall — OSS project entered maintenance mode in March 2025 and was archived on 2026-03-24; superseded by the commercial Grafana Cloud IRM.
- Yellowlab Tools — no maintainer activity since November 2023.
- Moogsoft — absorbed into Dell AIOps following the 2023 acquisition; no longer a standalone product.
