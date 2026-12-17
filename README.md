# Awesome Performance Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="https://github.com/be-next/awesome-performance-engineering">
    <img src="media/logo.svg" alt="Awesome Performance Engineering" width="400">
  </a>
</p>

> The discipline that ensures systems deliver fast, reliable, and cost-efficient experiences at any scale, combining observability and performance testing.

## Contents

- [Observability](#observability)
  - [Metrics Collection & Time-Series Storage](#metrics-collection--time-series-storage)
  - [Distributed Tracing](#distributed-tracing)
  - [Log Management & Log Pipelines](#log-management--log-pipelines)
  - [Observability Pipelines and Telemetry Processing](#observability-pipelines-and-telemetry-processing)
  - [Visualization & Dashboards](#visualization--dashboards)
  - [Profiling & Continuous Performance Analysis](#profiling--continuous-performance-analysis)
  - [Alerting & Incident Response](#alerting--incident-response)
  - [Observability Platforms (Integrated)](#observability-platforms-integrated)
  - [Monitoring Suites (Operations-Oriented)](#monitoring-suites-operations-oriented)
  - [Service Mesh Observability](#service-mesh-observability)
  - [Database Observability](#database-observability)
  - [Real User Monitoring (RUM) & Frontend Observability](#real-user-monitoring-rum--frontend-observability)
  - [AI-Augmented Observability](#ai-augmented-observability)
  - [SLO Management](#slo-management)
  - [Synthetic Monitoring](#synthetic-monitoring)
  - [Legacy & Historical](#legacy--historical)
- [Performance Testing](#performance-testing)
  - [Load & Stress Testing](#load--stress-testing)
  - [HTTP Benchmarking & Micro-Benchmarking](#http-benchmarking--micro-benchmarking)
  - [API Testing & Contract Testing](#api-testing--contract-testing)
  - [gRPC & Protocol-Specific Testing](#grpc--protocol-specific-testing)
  - [LLM Inference Benchmarking](#llm-inference-benchmarking)
  - [Browser & Frontend Performance](#browser--frontend-performance)
  - [Service Virtualization and Mocking](#service-virtualization-and-mocking)
  - [Synthetic Data Generation](#synthetic-data-generation)
  - [Database Performance Testing & Benchmarking](#database-performance-testing--benchmarking)
  - [System & Infrastructure Benchmarking](#system--infrastructure-benchmarking)
  - [Chaos Engineering & Fault Injection](#chaos-engineering--fault-injection)
  - [Network Simulation & Traffic Shaping](#network-simulation--traffic-shaping)
  - [CI/CD Integration & Performance Gates](#cicd-integration--performance-gates)
  - [Results Analysis & Reporting](#results-analysis--reporting)
  - [Managed Load Testing Platforms](#managed-load-testing-platforms)
- [Related](#related)

Indicators: ⭐ Category reference · 🟢 Active · 🔵 Cloud-native · 🟠 Commercial · 🚀 High performance

## Observability

### Metrics Collection & Time-Series Storage

- [Prometheus](https://github.com/prometheus/prometheus) - ⭐🟢🔵 Pull-based cloud-native metrics platform with dimensional data model and PromQL query language.
- [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) - ⭐🟢🚀 High-performance, cost-efficient Prometheus-compatible TSDB with high-cardinality and long-retention support.
- [Thanos](https://github.com/thanos-io/thanos) - ⭐🟢🔵 Long-term storage, global query view, and high availability layer for Prometheus via sidecar architecture.
- [Mimir](https://github.com/grafana/mimir) - ⭐🟢🔵🚀 Horizontally scalable, multi-tenant Prometheus-compatible TSDB from Grafana Labs.
- [InfluxDB](https://github.com/influxdata/influxdb) - 🟢🟠 Purpose-built time-series database with high write throughput and a Rust-based engine (v3).
- [Grafana Alloy](https://github.com/grafana/alloy) - ⭐🟢🔵 OpenTelemetry-native telemetry collector supporting metrics, logs, traces, and profiles.
- [Telegraf](https://github.com/influxdata/telegraf) - 🟢 Plugin-driven agent for collecting and reporting metrics with 300+ input plugins.
- [StatsD](https://github.com/statsd/statsd) - ⭐ Lightweight, UDP-based metrics aggregation daemon with broad application support.
- [Netdata](https://github.com/netdata/netdata) - ⭐🟢🚀 Real-time per-second monitoring with built-in anomaly detection and zero-configuration agent.
- [TimescaleDB](https://github.com/timescale/timescaledb) - ⭐🟢🟠 PostgreSQL extension for time-series workloads with automatic partitioning, columnar compression, and continuous aggregates.
- [QuestDB](https://github.com/questdb/questdb) - 🟢🚀 High-performance time-series database with SQL queries and InfluxDB line protocol ingestion.
- [ClickHouse](https://github.com/ClickHouse/ClickHouse) - ⭐🟢🚀 Columnar OLAP database powering many observability backends with fast analytical queries over telemetry at scale.
- [GreptimeDB](https://github.com/GreptimeTeam/greptimedb) - 🟢🔵🚀 Rust-based cloud-native time-series database unifying metrics, logs, and traces with both SQL and PromQL support.

### Distributed Tracing

- [OpenTelemetry](https://github.com/open-telemetry) - ⭐🟢🔵 Open standard for distributed tracing, metrics, and logs with language-specific SDKs and auto-instrumentation.
- [Jaeger](https://github.com/jaegertracing/jaeger) - ⭐🟢🔵 CNCF graduated distributed tracing backend and UI, originally from Uber.
- [Grafana Tempo](https://github.com/grafana/tempo) - ⭐🟢🔵 High-scale tracing backend requiring only object storage, with native Grafana integration.
- [Zipkin](https://github.com/openzipkin/zipkin) - 🟢 Pioneering distributed tracing system (Twitter, 2012) with a simple architecture.
- [Apache SkyWalking](https://github.com/apache/skywalking) - ⭐🟢🔵 Observability platform with bytecode-injection-based tracing, popular in the Java ecosystem.
- [SigNoz](https://github.com/SigNoz/signoz) - 🟢🔵 Open-source OpenTelemetry-native observability platform with unified metrics, traces, and logs.
- [Pinpoint](https://github.com/pinpoint-apm/pinpoint) - 🟢 Bytecode-instrumentation-based APM and tracing for Java and PHP with zero-code-change approach.

### Log Management & Log Pipelines

- [Grafana Loki](https://github.com/grafana/loki) - ⭐🟢🔵 Label-based log aggregation that indexes metadata instead of content for cost-efficient storage at scale.
- [Fluent Bit](https://github.com/fluent/fluent-bit) - ⭐🟢🔵🚀 Lightweight, high-performance log processor and forwarder for edge and containerized environments.
- [Fluentd](https://github.com/fluent/fluentd) - 🟢🔵 CNCF graduated unified logging layer with 1000+ plugins for complex routing.
- [Elasticsearch](https://github.com/elastic/elasticsearch) - ⭐🟢🟠 Distributed search and analytics engine with powerful full-text search capabilities.
- [OpenSearch](https://github.com/opensearch-project/OpenSearch) - 🟢🔵 Community-driven, Apache-2.0-licensed fork of Elasticsearch, backed by AWS.
- [Graylog](https://github.com/Graylog2/graylog2-server) - 🟢🟠 Centralized log management with built-in alerting and dashboards.
- [rsyslog](https://github.com/rsyslog/rsyslog) - 🟢🚀 High-performance system logging daemon handling millions of messages per second.
- [VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs) - 🟢🚀 Resource-efficient log database from VictoriaMetrics with full-text search and LogsQL query language.

### Observability Pipelines and Telemetry Processing

- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) - ⭐🟢🔵 Standard telemetry processing pipeline with receivers, processors, and exporters for any signal.
- [Vector](https://github.com/vectordotdev/vector) - 🟢🚀 End-to-end observability data routing and transformation with programmable VRL transforms.
- [Logstash](https://github.com/elastic/logstash) - ⭐🟢 ETL-style processing for observability data with powerful filter plugins.
- [Cribl Stream](https://cribl.io/) - 🟠🚀 Commercial observability pipeline for routing, reducing, and enriching telemetry data.

### Visualization & Dashboards

- [Grafana](https://github.com/grafana/grafana) - ⭐🟢 Open-source observability dashboard platform supporting 100+ data sources with alerting and annotations.
- [Kibana](https://github.com/elastic/kibana) - 🟢🟠 Visualization and log exploration for Elasticsearch and OpenSearch data.
- [OpenSearch Dashboards](https://github.com/opensearch-project/OpenSearch-Dashboards) - 🟢🔵 Open-source fork of Kibana for OpenSearch.
- [Apache Superset](https://github.com/apache/superset) - ⭐🟢 SQL-first analytics and dashboarding platform for ad-hoc data exploration.
- [Perses](https://github.com/perses/perses) - 🟢🔵 CNCF sandbox dashboards-as-code project with native PromQL and TraceQL support.
- [Redash](https://github.com/getredash/redash) - 🟢 SQL-first data visualization and collaboration connecting to many data sources, maintained by the community with regular releases.

### Profiling & Continuous Performance Analysis

- [Parca](https://github.com/parca-dev/parca) - ⭐🟢🔵 eBPF-based continuous profiling platform with zero-instrumentation and differential flame graphs (CNCF sandbox).
- [Grafana Pyroscope](https://github.com/grafana/pyroscope) - ⭐🟢🔵 Continuous profiling with flame graph visualization and multi-language support.
- [async-profiler](https://github.com/async-profiler/async-profiler) - ⭐🟢🚀 Low-overhead JVM sampling profiler capturing CPU, allocation, and lock contention profiles.
- [perf](https://perfwiki.github.io/) - ⭐🚀 Linux kernel performance analysis tool with hardware counters, tracepoints, and sampling.
- [bpftrace](https://github.com/bpftrace/bpftrace) - ⭐🟢🚀 High-level tracing language for Linux eBPF with dynamic kernel and user-space tracing.
- [bcc (BPF Compiler Collection)](https://github.com/iovisor/bcc) - ⭐🟢🚀 Toolkit for creating eBPF-based tracing programs with dozens of ready-to-use tools.
- [OpenTelemetry eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) - 🟢🔵🚀 eBPF-based zero-code auto-instrumentation generating RED metrics and distributed traces, donated to OpenTelemetry by Grafana Labs (formerly Beyla).
- [Perfetto](https://github.com/google/perfetto) - 🟢 System-wide tracing and profiling toolkit from Google for Android, Chrome, and general system analysis.
- [Pixie](https://github.com/pixie-io/pixie) - 🟢🔵🚀 eBPF-based Kubernetes observability capturing requests, metrics, and traces without manual instrumentation (CNCF sandbox).
- [py-spy](https://github.com/benfred/py-spy) - ⭐🟢🚀 Sampling profiler for Python that attaches to running processes without code changes or restarts.
- [pprof](https://github.com/google/pprof) - ⭐🟢 Profile visualization and analysis tool for the profile.proto format, standard across the Go ecosystem.
- [JDK Mission Control](https://github.com/openjdk/jmc) - 🟢 Production-time JVM profiling and diagnostics suite for visualizing JDK Flight Recorder data.
- [OpenTelemetry eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) - 🟢🚀 Whole-system, multi-language continuous profiler for Linux that unwinds native and interpreted stacks without debug symbols, shipped as an OpenTelemetry Collector receiver (donated by Elastic).

### Alerting & Incident Response

- [Alertmanager](https://github.com/prometheus/alertmanager) - ⭐🟢 Prometheus-native alert handling with grouping, silencing, inhibition, and routing.
- [Keep](https://github.com/keephq/keep) - 🟢🔵 Open-source alert management platform consolidating alerts from multiple sources.
- [Alerta](https://github.com/alerta/alerta) - 🟢 Unified alert correlation and management across multiple monitoring systems.
- [PagerDuty](https://www.pagerduty.com/) - 🟠 Industry-standard incident response and on-call management platform.
- [Rootly](https://rootly.com/) - 🟠 AI-assisted incident management with automated timelines and postmortem generation.
- [incident.io](https://incident.io/) - 🟠 Incident management platform with on-call scheduling, Slack/Teams-native response workflows, and status pages.

### Observability Platforms (Integrated)

- [Datadog](https://www.datadoghq.com/) - 🟠 SaaS observability platform with AI-powered anomaly detection and root-cause analysis.
- [Dynatrace](https://www.dynatrace.com/) - 🟠 AI-driven observability with automatic topology discovery and root-cause analysis (Davis AI).
- [New Relic](https://newrelic.com/) - 🟠 Developer-centric observability platform with NRQL query language and a generous free tier.
- [Splunk Observability](https://www.splunk.com/en_us/products/observability.html) - 🟠 Observability built on Splunk's machine data analytics platform.
- [Elastic Observability](https://www.elastic.co/observability) - 🟠 Observability solution built on the Elastic Stack with self-managed and cloud options.
- [Honeycomb](https://www.honeycomb.io/) - 🟠 Observability platform for high-cardinality event data with BubbleUp automated correlation.
- [Grafana Cloud](https://grafana.com/products/cloud/) - 🟠 Managed Grafana stack (Mimir, Loki, Tempo, Pyroscope) with a generous free tier.
- [Instana (IBM)](https://www.ibm.com/products/instana) - 🟠 Automatic infrastructure and application discovery with real-time observability.
- [AppDynamics (Splunk/Cisco)](https://www.splunk.com/en_us/products/splunk-appdynamics.html) - 🟠 Enterprise APM with business transaction monitoring and code-level diagnostics.
- [Chronosphere](https://chronosphere.io/) - 🟠 Cloud-native observability platform focused on metrics at scale with cost control, part of Palo Alto Networks since January 2026.
- [Sematext](https://sematext.com/) - 🟢🟠 SaaS observability platform with OpenTelemetry-native support and topology discovery.
- [OpenObserve](https://github.com/openobserve/openobserve) - 🟢🔵🚀 Rust-based all-in-one observability platform for logs, metrics, and traces with object-storage-first design.
- [ClickStack](https://github.com/ClickHouse/ClickStack) - 🟢🔵 Open-source observability platform unifying logs, metrics, traces, and session replay on ClickHouse, formerly released as HyperDX.
- [Axiom](https://axiom.co/) - 🟠 Telemetry data platform for logs and events with OpenTelemetry-native ingestion and usage-based pricing.
- [Gigapipe](https://github.com/metrico/gigapipe) - 🟢🔵🟠 ClickHouse-backed observability warehouse for logs, metrics, traces, and profiles, serving the same stored data over LogQL, PromQL, TraceQL, and FlameQL so existing Grafana dashboards work unmodified.

### Monitoring Suites (Operations-Oriented)

- [Zabbix](https://github.com/zabbix/zabbix) - 🟢 Enterprise-grade monitoring platform with agent-based and agentless monitoring.
- [Nagios](https://github.com/NagiosEnterprises/nagioscore) - 🟢 Pioneering open-source check-based monitoring with an enormous plugin ecosystem.
- [Icinga](https://github.com/Icinga/icinga2) - 🟢 Modern evolution of Nagios with improved APIs, configuration management, and scalability.
- [Checkmk](https://github.com/Checkmk/checkmk) - 🟢🟠 Infrastructure and application monitoring with auto-discovery for large environments.

### Service Mesh Observability

- [Kiali](https://github.com/kiali/kiali) - 🟢🔵 Observability console for Istio with topology visualization and traffic flow analysis.
- [Linkerd Viz](https://github.com/linkerd/linkerd2) - 🟢🔵 Built-in telemetry and dashboard for Linkerd service mesh.
- [Hubble](https://github.com/cilium/hubble) - 🟢🔵🚀 eBPF-powered network observability for Cilium with L3/L4/L7 flow visibility.

### Database Observability

- [PMM (Percona Monitoring and Management)](https://github.com/percona/pmm) - 🟢 Open-source database performance monitoring for MySQL, PostgreSQL, and MongoDB.
- [pgwatch](https://github.com/cybertec-postgresql/pgwatch) - 🟢 PostgreSQL-specific monitoring and metrics collection.
- [pg_stat_monitor](https://github.com/percona/pg_stat_monitor) - 🟢 PostgreSQL extension for enhanced query performance monitoring.
- [SolarWinds Database Observability](https://www.solarwinds.com/solarwinds-observability/use-cases/system-performance) - 🟠 SaaS query-level database performance monitoring within SolarWinds Observability, successor to Database Performance Monitor (formerly VividCortex).
- [pgBadger](https://github.com/darold/pgbadger) - 🟢 Fast PostgreSQL log analyzer producing detailed performance reports on queries, locks, and vacuum activity.
- [pganalyze](https://pganalyze.com/) - 🟠 PostgreSQL performance monitoring with query analysis, EXPLAIN visualization, and automated index recommendations.

### Real User Monitoring (RUM) & Frontend Observability

- [Sentry](https://github.com/getsentry/sentry) - ⭐🟢 Error tracking and performance monitoring with session replay and Web Vitals.
- [Grafana Faro](https://github.com/grafana/faro-web-sdk) - 🟢🔵 Open-source frontend observability SDK capturing errors, performance, and user events.
- [OpenTelemetry Browser SDK](https://opentelemetry.io/docs/languages/js/getting-started/browser/) - 🟢 OTel instrumentation for web applications capturing page loads and resource timings.
- [LogRocket](https://logrocket.com/) - 🟠 Session replay combined with frontend performance monitoring.

### AI-Augmented Observability

- [Coroot](https://github.com/coroot/coroot) - 🟢🔵 Open-source eBPF-powered observability with automated service map discovery.
- [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) - 🟢🔵 CNCF sandbox tool scanning Kubernetes clusters and explaining detected issues in plain language through LLM backends.
- [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) - 🟢🔵 CNCF sandbox AI agent investigating alerts and performing root-cause analysis from observability data.
- [Grafana MCP Server](https://github.com/grafana/mcp-grafana) - 🟢 Model Context Protocol server giving AI assistants access to a Grafana instance: dashboards, data source queries (Prometheus, Loki, and others), alerts, and incidents.

### SLO Management

- [Sloth](https://github.com/slok/sloth) - 🟢🔵 SLO generation for Prometheus with YAML definitions and multi-window multi-burn-rate alerts.
- [Pyrra](https://github.com/prometheus-community/pyrra) - 🟢🔵 Kubernetes-native SLO management generating Prometheus recording rules and alerts, maintained under the Prometheus community organization.
- [OpenSLO](https://github.com/OpenSLO/OpenSLO) - 🟢 Open, vendor-neutral specification for defining SLOs as code.
- [Nobl9](https://www.nobl9.com/) - 🟠 Enterprise SLO platform with unified tracking and error budget management.

### Synthetic Monitoring

- [Checkly](https://github.com/checkly/checkly-cli) - 🟢🔵 Monitoring as code for APIs and browsers with Playwright-based synthetic checks.
- [Grafana Synthetic Monitoring](https://grafana.com/docs/grafana-cloud/observe-and-act/testing/synthetic-monitoring/) - 🟢🔵 Probe-based multi-location synthetic monitoring integrated into Grafana Cloud.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - ⭐🟢 Self-hosted monitoring tool with HTTP, TCP, DNS, and keyword checks.
- [Gatus](https://github.com/TwiN/gatus) - 🟢 Self-hosted health dashboard with HTTP, TCP, ICMP, and DNS checks defined as code and multi-channel alerting.

### Legacy & Historical

- [Graphite](https://github.com/graphite-project/graphite-web) - 🟢 Pioneering time-series storage and graphing system with Whisper backend and Carbon collector.

## Performance Testing

### Load & Stress Testing

- [k6](https://github.com/grafana/k6) - ⭐🟢🔵 Modern load testing tool with JavaScript ES6 scripting and native Prometheus/Grafana integration.
- [Gatling](https://github.com/gatling/gatling) - ⭐🟢🚀 High-performance load testing framework with Scala/Java/Kotlin DSL and detailed HTML reports.
- [Locust](https://github.com/locustio/locust) - ⭐🟢 Python-based load testing framework defining user behavior in plain Python code.
- [Apache JMeter](https://github.com/apache/jmeter) - ⭐🟢 Load testing tool with GUI and extensive protocol support (HTTP, JDBC, JMS, LDAP, SOAP).
- [Artillery](https://github.com/artilleryio/artillery) - 🟢🔵 Node.js-based load testing toolkit with YAML scenarios supporting HTTP, WebSocket, and Socket.io.
- [NBomber](https://github.com/PragmaticFlow/NBomber) - 🟢 Load testing framework for .NET with C#/F# scripting.
- [Tsung](https://github.com/processone/tsung) - 🟢🚀 Erlang-based distributed load testing tool handling massive concurrent connections across multiple protocols.
- [GoReplay (gor)](https://github.com/probelabs/goreplay) - 🚀 Capture and replay production HTTP traffic for load testing with real traffic patterns.
- [Anteon (formerly Ddosify)](https://github.com/getanteon/anteon) - 🟢🔵 eBPF-based Kubernetes performance testing platform with distributed load generation.
- [NeoLoad](https://www.tricentis.com/products/performance-testing-neoload) - 🟠 Enterprise performance testing platform with codeless and as-code options.
- [LoadRunner / OpenText](https://www.opentext.com/products/professional-performance-engineering) - 🟠 Enterprise performance testing platform with broad protocol support.
- [Fortio](https://github.com/fortio/fortio) - 🟢🚀 HTTP and gRPC load testing tool from the Istio ecosystem running at fixed query rates with latency histograms.
- [k6 Studio](https://github.com/grafana/k6-studio) - 🟢 Desktop application recording browser traffic and generating k6 test scripts.
- [Goose](https://github.com/tag1consulting/goose) - 🟢🚀 Rust load testing framework inspired by Locust, defining user behavior in code with high per-core throughput.

### HTTP Benchmarking & Micro-Benchmarking

- [wrk2](https://github.com/giltene/wrk2) - 🚀 Constant-throughput HTTP benchmarking with accurate latency histograms that avoids coordinated omission. Unmaintained since 2019, still the common reference for coordinated-omission-free measurement.
- [wrk](https://github.com/wg/wrk) - 🚀 HTTP benchmarking tool with Lua scripting for quick relative performance comparisons. Unmaintained since 2021, still widely used as a throughput baseline.
- [Vegeta](https://github.com/tsenart/vegeta) - 🟢🚀 HTTP load testing tool with constant request rate mode and built-in plotting.
- [hey](https://github.com/rakyll/hey) - 🟢 Simple HTTP load generator, successor to Apache Bench (ab).
- [oha](https://github.com/hatoo/oha) - 🟢🚀 Rust-based HTTP load generator with real-time TUI.
- [bombardier](https://github.com/codesenberg/bombardier) - 🚀 Fast, cross-platform HTTP benchmarking tool with detailed latency reporting.
- [Hyperfoil](https://github.com/Hyperfoil/Hyperfoil) - 🟢🔵🚀 Distributed benchmarking framework designed to avoid coordinated omission.
- [JMH (Java Microbenchmark Harness)](https://github.com/openjdk/jmh) - ⭐🟢 Reference microbenchmark harness for the JVM handling warmup, dead-code elimination, and statistical analysis.
- [hyperfine](https://github.com/sharkdp/hyperfine) - ⭐🟢 Command-line benchmarking tool with statistical analysis, warmup runs, and outlier detection.
- [autocannon](https://github.com/mcollina/autocannon) - 🟢 HTTP benchmarking tool written in Node.js with support for pipelining and detailed latency percentiles.
- [Criterion.rs](https://github.com/criterion-rs/criterion.rs) - 🟢 Statistics-driven micro-benchmarking library for Rust with regression detection and detailed reports.

### API Testing & Contract Testing

- [Hurl](https://github.com/Orange-OpenSource/hurl) - 🟢 Plain-text HTTP request runner for API testing in CI with assertions and chaining.
- [Postman](https://www.postman.com/) - ⭐🟢🟠 API development and testing platform with Newman CLI for CI/CD integration.
- [REST-assured](https://github.com/rest-assured/rest-assured) - 🟢 Java DSL for testing REST APIs with fluent syntax and JUnit/TestNG integration.
- [Karate](https://github.com/karatelabs/karate) - 🟢 BDD-style API testing framework combining API testing, mocking, and performance testing.
- [Step CI](https://github.com/stepci/stepci) - Open-source YAML-based API testing and monitoring framework for CI/CD. Development stalled since 2024, though the project is still distributed and in use.
- [Pact](https://github.com/pact-foundation) - 🟢 Contract testing framework ensuring provider-consumer compatibility for HTTP APIs and messaging.
- [Bruno](https://github.com/usebruno/bruno) - ⭐🟢 Open-source API client storing collections as plain text files in Git repositories, with a CLI for CI runs.
- [Schemathesis](https://github.com/schemathesis/schemathesis) - 🟢 Property-based API testing generating test cases from OpenAPI and GraphQL schemas to find crashes and spec violations.
- [Keploy](https://github.com/keploy/keploy) - 🟢🔵🟠 Records live API calls with eBPF on Linux and replays them as regression tests, capturing database, queue and downstream HTTP calls as mocks so the replay runs without live dependencies.

### gRPC & Protocol-Specific Testing

- [ghz](https://github.com/bojand/ghz) - 🟢🚀 gRPC benchmarking and load testing tool supporting unary and streaming RPCs.
- [k6 gRPC](https://grafana.com/docs/k6/latest/javascript-api/k6-net-grpc/) - 🟢🔵 Native k6 gRPC support for scriptable unary and streaming load testing scenarios.
- [k6 + xk6-kafka](https://github.com/mostafa/xk6-kafka) - 🟢🔵 k6 extension for Apache Kafka load testing at scale.
- [kafka-producer-perf-test / kafka-consumer-perf-test](https://kafka.apache.org/documentation/#basic_ops_producer_consumer_perf) - 🟢 Built-in Kafka benchmarking tools for producer and consumer throughput.
- [RabbitMQ PerfTest](https://github.com/rabbitmq/rabbitmq-perf-test) - 🟢 Official RabbitMQ benchmarking tool for throughput and latency measurement.
- [k6 WebSockets](https://grafana.com/docs/k6/latest/javascript-api/k6-websockets/) - 🟢🔵 Built-in k6 WebSocket support for testing real-time and bidirectional protocols.

### LLM Inference Benchmarking

- [GuideLLM](https://github.com/vllm-project/guidellm) - 🟢 Benchmarking tool from the vLLM project that sends synthetic or dataset-driven workloads to OpenAI-compatible servers and reports time to first token, inter-token latency, and throughput across rate sweeps.
- [AIPerf](https://github.com/ai-dynamo/aiperf) - 🟢 NVIDIA's generative AI benchmarking client, successor to GenAI-Perf, with a multiprocess load generator measuring token-level latency and throughput of model servers.
- [Inference Perf](https://github.com/kubernetes-sigs/inference-perf) - 🟢 Model-server-agnostic GenAI inference benchmark from the Kubernetes Serving working group, with constant, Poisson, and multi-stage load patterns, trace replay, and goodput measured against SLOs.

### Browser & Frontend Performance

- [Lighthouse](https://github.com/GoogleChrome/lighthouse) - ⭐🟢 Google's auditing tool for performance, accessibility, and SEO with actionable scores.
- [WebPageTest](https://github.com/catchpoint/WebPageTest) - ⭐ Web performance analysis with filmstrip views, waterfall charts, and multi-location testing.
- [Playwright](https://github.com/microsoft/playwright) - ⭐🟢 Browser automation framework with built-in performance timing APIs for Chromium, Firefox, and WebKit.
- [Sitespeed.io](https://github.com/sitespeedio/sitespeed.io) - 🟢 Open-source web performance monitoring integrating Lighthouse, WebPageTest, and Grafana dashboards.
- [Puppeteer](https://github.com/puppeteer/puppeteer) - ⭐🟢 Chrome DevTools Protocol API enabling programmatic access to performance traces and network interception.
- [SpeedCurve](https://www.speedcurve.com/) - 🟠 Continuous frontend performance monitoring with Core Web Vitals tracking and competitive benchmarking.
- [Unlighthouse](https://github.com/harlan-zw/unlighthouse) - 🟢 Site-wide Lighthouse scanning that crawls and audits every page of a site with a unified UI.
- [DebugBear](https://www.debugbear.com/) - 🟠 Web performance monitoring with scheduled Lighthouse tests, Core Web Vitals tracking, and regression alerts.
- [PageSpeed.ONE](https://pagespeed.one/en) - 🟠 Daily synthetic speed tests paired with historical CrUX field data for tracking Core Web Vitals trends.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - 🟢 MCP server and CLI from the Chrome DevTools team letting coding agents drive a live Chrome instance to record performance traces, inspect network requests, and read console output.

### Service Virtualization and Mocking

- [WireMock](https://github.com/wiremock/wiremock) - ⭐🟢🔵 HTTP mock server with request matching, stateful behavior, response templating, and fault injection.
- [Mountebank](https://github.com/mountebank-testing/mountebank) - 🟢 Multi-protocol service virtualization supporting HTTP, HTTPS, TCP, and SMTP.
- [Hoverfly](https://github.com/SpectoLabs/hoverfly) - 🟢🔵 Lightweight service virtualization with capture-and-replay mode for API simulation.
- [MockServer](https://github.com/mock-server/mockserver-monorepo) - 🟢 HTTP/HTTPS mock server with expectation-based matching and callback actions.
- [Microcks](https://github.com/microcks/microcks) - 🟢🔵 Kubernetes-native API mocking and testing importing OpenAPI, AsyncAPI, gRPC, and GraphQL contracts.

### Synthetic Data Generation

- [Faker](https://github.com/faker-js/faker) - ⭐🟢 Realistic fake data generation for JavaScript/TypeScript with massive locale support.
- [DataFaker](https://github.com/datafaker-net/datafaker) - 🟢 Modern Java data generation library with expression-based generation.
- [Mimesis](https://github.com/lk-geimfari/mimesis) - 🟢🚀 High-performance fake data generator for Python with strong locale support.

### Database Performance Testing & Benchmarking

- [HammerDB](https://github.com/TPC-Council/HammerDB) - ⭐🟢 Open-source database benchmarking tool supporting TPC-C and TPC-H workloads across major databases.
- [sysbench](https://github.com/akopytov/sysbench) - ⭐🚀 Scriptable multi-threaded benchmark tool for OLTP, CPU, memory, and I/O tests.
- [pgbench](https://www.postgresql.org/docs/current/pgbench.html) - 🟢 PostgreSQL built-in benchmarking tool with custom scripts for workload simulation.
- [YCSB (Yahoo! Cloud Serving Benchmark)](https://github.com/brianfrankcooper/YCSB) - ⭐🟢 Framework for benchmarking NoSQL and NewSQL databases with standard workloads.
- [BenchBase (formerly OLTPBench)](https://github.com/cmu-db/benchbase) - Multi-DBMS benchmarking framework supporting TPC-C, TPC-H, and YCSB workloads.
- [mysqlslap](https://dev.mysql.com/doc/refman/en/mysqlslap.html) - 🟢 MySQL built-in load emulation client for quick benchmarks.
- [NoSQLBench](https://github.com/nosqlbench/nosqlbench) - 🟢 Extensible benchmarking suite for NoSQL databases with workload modeling for Cassandra, DynamoDB, and more.
- [VectorDBBench](https://github.com/zilliztech/VectorDBBench) - 🟢 Benchmark tool for vector databases covering insertion, vector search, and filtered search on public embedding datasets, with clients for many engines. Maintained by Zilliz, the company behind Milvus.

### System & Infrastructure Benchmarking

- [fio](https://github.com/axboe/fio) - ⭐🟢🚀 Reference I/O benchmarking tool with configurable workloads and multiple engines (libaio, io_uring).
- [stress-ng](https://github.com/ColinIanKing/stress-ng) - 🟢🚀 System stress testing tool with 300+ methods covering CPU, memory, I/O, and network.
- [Phoronix Test Suite](https://github.com/phoronix-test-suite/phoronix-test-suite) - 🟢 Comprehensive benchmarking platform with 500+ test profiles and result comparison.
- [iperf3](https://github.com/esnet/iperf) - ⭐🟢🚀 Network bandwidth measurement tool for TCP/UDP throughput testing.
- [kube-burner](https://github.com/kube-burner/kube-burner) - 🟢🔵 Kubernetes performance and scale test orchestrator creating, patching, and deleting resources at scale while collecting Prometheus metrics and latency measurements (CNCF sandbox).

### Chaos Engineering & Fault Injection

- [Litmus](https://github.com/litmuschaos/litmus) - ⭐🟢🔵 CNCF incubating Kubernetes chaos engineering platform with extensive experiment library.
- [Chaos Mesh](https://github.com/chaos-mesh/chaos-mesh) - ⭐🟢🔵 CNCF incubating Kubernetes-native chaos platform with pod, network, and I/O fault injection.
- [Gremlin](https://www.gremlin.com/) - 🟠 Enterprise chaos engineering platform with managed experiments and safety controls.
- [Chaos Monkey](https://github.com/Netflix/chaosmonkey) - ⭐ Netflix's pioneering chaos tool that randomly terminates instances in production. Inactive since 2024, kept as the tool that started the practice.
- [Pumba](https://github.com/alexei-led/pumba) - 🟢🔵 Chaos testing for Docker containers with network delay and packet loss injection.
- [Steadybit](https://steadybit.com/) - 🟠🔵 Enterprise reliability platform combining chaos engineering with resilience validation.
- [AWS Fault Injection Service](https://aws.amazon.com/fis/) - 🟠🔵 Managed fault injection for AWS resources with native service integration.
- [Azure Chaos Studio](https://azure.microsoft.com/en-us/products/chaos-studio/) - 🟠🔵 Managed fault injection for Azure resources with experiment orchestration and safety guardrails.
- [Krkn](https://github.com/krkn-chaos/krkn) - 🟢🔵 Chaos and resiliency testing tool for Kubernetes, also known as Kraken, injecting pod, node, and network failures and checking cluster recovery (CNCF sandbox).

### Network Simulation & Traffic Shaping

- [tc (Traffic Control)](https://man7.org/linux/man-pages/man8/tc.8.html) - 🟢 Linux kernel traffic shaping with netem qdisc for network emulation.
- [Comcast](https://github.com/tylertreat/comcast) - CLI tool for simulating bad network conditions wrapping tc/pfctl.
- [Clumsy](https://github.com/jagt/clumsy) - Windows network condition simulator for packet drop, lag, throttle, and reordering. Unmaintained since 2022, with no comparable Windows alternative.
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - ⭐🟢 TCP proxy from Shopify injecting latency, bandwidth limits, and connection failures for resilience testing.

### CI/CD Integration & Performance Gates

- [Gatling Enterprise](https://gatling.io/platform) - 🟠 Managed Gatling execution with CI/CD integrations and historical comparison.
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) - 🟢 Run Lighthouse in CI with performance budgets, baseline comparison, and trend tracking.
- [Taurus](https://github.com/Blazemeter/taurus) - 🟢 YAML-based automation wrapper for JMeter, Gatling, Locust with unified reporting.
- [Bencher](https://github.com/bencherdev/bencher) - 🟢 Continuous benchmarking suite tracking results over time and catching performance regressions in CI.
- [CodSpeed](https://codspeed.io/) - 🟠 Continuous benchmarking service for CI with low-variance instrumented measurements and flame graphs on pull requests.

### Results Analysis & Reporting

- [k6 HTML Report](https://github.com/benc-uk/k6-reporter) - 🟢 Standalone HTML report generator for k6 test results.
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram) - 🚀 High Dynamic Range Histogram for accurate latency measurement capturing the full distribution. Feature-complete since 2024 and vendored by many load testing tools.
- [Apache JMeter Dashboard](https://jmeter.apache.org/usermanual/generating-dashboard.html) - 🟢 Built-in HTML dashboard generating APDEX scores and response time distributions.
- [Taurus Reporting](https://gettaurus.org/docs/Reporting/) - 🟢 Unified reporting across multiple load testing engines with BlazeMeter integration.
- [Apache Otava](https://github.com/apache/otava) - 🟢 Change-point detection for performance test results stored in CSV, PostgreSQL, BigQuery, InfluxDB, or Graphite, flagging persistent regressions without fixed thresholds (Apache incubating, formerly Hunter).

### Managed Load Testing Platforms

- [Azure App Testing](https://azure.microsoft.com/en-us/products/app-testing/) - 🟠🔵 Microsoft's managed load testing service supporting JMeter and Locust with multi-region simulation.
- [AWS Distributed Load Testing](https://github.com/aws-solutions/distributed-load-testing-on-aws) - 🟠🔵🟢 Distributed load testing architecture on AWS via CloudFormation supporting JMeter, k6, and Locust.
- [Grafana Cloud k6](https://grafana.com/products/cloud/performance-load-testing-k6/) - 🟠 Managed k6 execution with multi-region load zones and real-time Grafana visualization.
- [OctoPerf](https://octoperf.com/) - 🟠 SaaS performance testing platform built on JMeter with distributed load generation.
- [BlazeMeter](https://www.blazemeter.com/) - 🟠 Cloud performance testing platform supporting JMeter, Gatling, Locust, Selenium, and Playwright.

## Related

- [awesome-sre-tools](https://github.com/SquadcastHub/awesome-sre-tools) - SRE and production engineering tools.
- [sre-learning-resources](https://github.com/flanksource/sre-learning-resources) - Learning paths for modern SRE skills.
- [awesome-monitoring](https://github.com/Enapiuz/awesome-monitoring) - Monitoring and observability tools.
- [awesome-testing](https://github.com/TheJambo/awesome-testing) - Software testing methodologies and frameworks.
- [awesome-chaos-engineering](https://github.com/dastergon/awesome-chaos-engineering) - Chaos engineering platforms and resources.
- [awesome-kubernetes](https://github.com/run-x/awesome-kubernetes) - Kubernetes tooling and cloud-native patterns.
- [awesome-k8s-security](https://github.com/magnologan/awesome-k8s-security) - Kubernetes security and hardening.
- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) - Scalability patterns and architectures.
