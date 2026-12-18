## Data Engineer · CDC, Streaming, Lakehouse

10 years in software, 8+ years in data engineering. I build and run data platforms from CDC and streaming to an Iceberg lakehouse and BI. When the root cause is in open source, I fix it upstream: 235 PRs to 134 repositories since 2018, 103 merged.

At scale: CDC for about 200 MySQL tables into Iceberg on a 3-minute commit cycle, millions of app events a day, 1,300+ Airflow DAGs, and a log system handling hundreds of millions of events a day.

[![Blog](https://img.shields.io/badge/-Blog-0A66C2?style=flat-square)](https://seunggabi.github.io/)
[![Portfolio](https://img.shields.io/badge/-Portfolio-2E7D32?style=flat-square)](https://seunggabi.github.io/portfolio/)
[![Resume](https://img.shields.io/badge/-Resume-555555?style=flat-square)](https://seunggabi.github.io/resume-en/)
[![Linkedin Badge](https://img.shields.io/badge/-LinkedIn-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/seunggabi)](https://www.linkedin.com/in/seunggabi/)
<a href="mailto:seunggabi@gmail.com"><img src="https://img.shields.io/badge/-seunggabi@gmail.com-333333?style=flat-square&logo=Gmail&logoColor=white"/></a>

### Merged open source

- **Apache Superset**: optional download reason for CSV/XLSX exports, logged to the Action Log, after [SIP-230](https://github.com/apache/superset/issues/44512) passed its vote ([#44499](https://github.com/apache/superset/pull/44499)), `epoch_us` dataset time format ([#44500](https://github.com/apache/superset/pull/44500)), MCP API key scope limits ([#45272](https://github.com/apache/superset/pull/45272)), dropdowns no longer cover modal buttons ([#46572](https://github.com/apache/superset/pull/46572)), a Done action to close multi-select dropdowns inside modals ([#46717](https://github.com/apache/superset/pull/46717)), long tag chips ellipsize without clipping the close icon ([#46631](https://github.com/apache/superset/pull/46631)), resizable list columns ([#46632](https://github.com/apache/superset/pull/46632)), multi-select tag filter ([#46630](https://github.com/apache/superset/pull/46630)), viewers and last modified on the tag entities page ([#47049](https://github.com/apache/superset/pull/47049)), keep viewers when saving a dashboard from edit mode ([#46239](https://github.com/apache/superset/pull/46239)), cached chart expiry time ([#47099](https://github.com/apache/superset/pull/47099)), cache timeout 0 and -1 help ([#47100](https://github.com/apache/superset/pull/47100)), dashboard header shows how old cached chart data is ([#47101](https://github.com/apache/superset/pull/47101)), IN filter value order no longer splits cache entries ([#47102](https://github.com/apache/superset/pull/47102)), `superset doctor` cache configuration check ([#47120](https://github.com/apache/superset/pull/47120)), async chart-data read-back marked in the event log ([#47176](https://github.com/apache/superset/pull/47176)), async chart query latency logged to the event logger ([#47178](https://github.com/apache/superset/pull/47178)), DB engine, cache age, query time and row count on chart data requests in the event log ([#47121](https://github.com/apache/superset/pull/47121)), opt-in `chart_id` tags on chart cache and query metrics ([#47177](https://github.com/apache/superset/pull/47177)), in-app native filter updates for Markdown links to the same dashboard ([#47263](https://github.com/apache/superset/pull/47263)), MCP `get_chart_performance` tool reporting a chart's effective cache timeout and its source ([#47185](https://github.com/apache/superset/pull/47185)), CI and test fixes ([#47095](https://github.com/apache/superset/pull/47095), [#47110](https://github.com/apache/superset/pull/47110), [#44513](https://github.com/apache/superset/pull/44513), [#46582](https://github.com/apache/superset/pull/46582), [#46633](https://github.com/apache/superset/pull/46633), [#46647](https://github.com/apache/superset/pull/46647), [#46669](https://github.com/apache/superset/pull/46669)), flaky test fixes ([#47237](https://github.com/apache/superset/pull/47237), [#47253](https://github.com/apache/superset/pull/47253), [#47260](https://github.com/apache/superset/pull/47260), [#47326](https://github.com/apache/superset/pull/47326))
- **Apache Spark**: `SparkSession.builder.config(Map)`, shipped in 3.4.0 ([#37478](https://github.com/apache/spark/pull/37478))
- **Apache Airflow**: long task names stay readable in the grid and graph · auto-refresh on the Pools page ([#78609](https://github.com/apache/airflow/pull/78609)) · `TableauOperator` template fields ([#29360](https://github.com/apache/airflow/pull/29360)) · Airflow Helm chart release name fix ([#589](https://github.com/airflow-helm/charts/pull/589))
- **PyAthena**: complex type parsing fix ([#763](https://github.com/pyathena-dev/PyAthena/pull/763))
- **Apache Pinot**: fixed the master `pinot-core` test compile break ([#20543](https://github.com/apache/pinot/pull/20543))
- **Apache Pinot**: fixed `Sum0AggregationFunctionTest` compilation after the `SegmentIndexCreationDriver` rename, a master test compile break from a merge race ([#20562](https://github.com/apache/pinot/pull/20562))
- **Apache Paimon**: fixed a flaky pypaimon concurrency test by replacing a sleep with a barrier ([#11848](https://github.com/apache/paimon/pull/11848)), split the slowest Spark 3 and Spark 4 Java CI suites into two jobs each ([#11860](https://github.com/apache/paimon/pull/11860))
- **Roboflow Supervision**: stopped `pull_request` runs from saving uv caches, so PR-scoped caches stop filling the 10 GB cache quota ([#3286](https://github.com/roboflow/supervision/pull/3286))
- **audb**: fixed stream shuffle losing rows with duplicated index entries ([#610](https://github.com/audeering/audb/pull/610))
- **oh-my-claudecode**: moved the lint and path-gate CI jobs from Node 20 to Node 24, where `npm ci` takes under 10 s instead of ~60 s despite a cache hit ([#5353](https://github.com/Yeachan-Heo/oh-my-claudecode/pull/5353))
- **Orca**: dropped a mobile web bundle CI cache that never got a hit ([#67611](https://github.com/stablyai/orca/pull/67611))
- **Apache Hop**: restored the Maven cache on PR builds and saved it only on pushes, so PR runs stop filling the 10 GB Actions cache quota ([#10062](https://github.com/apache/hop/pull/10062))
- **ast-grep**: keyed the clippy CI cache on `Cargo.lock` and saved it only on main, so PR runs stop filling the 10 GB cache quota ([#3185](https://github.com/ast-grep/ast-grep/pull/3185))
- **Faiss**: saved the CI ccache only on main, so PR-scoped caches (about half of the 10 GB quota) stop piling up ([#6091](https://github.com/facebookresearch/faiss/commit/3634d63b734440a1bc3895bae9e2293c69799fe2))
- **Pinpoint**: saved the maven workflow's m2 (about 2.4 GB) and node_install caches only on push, so PR runs stop saving their own caches ([#14896](https://github.com/pinpoint-apm/pinpoint/pull/14896))
- **Apache OpenDAL**: stopped caching JDKs and the Dart binding target directory, freeing 5.8 GB of an 11.59 GB Actions cache that was over the 10 GB limit ([#9808](https://github.com/apache/opendal/pull/9808))
- **Apache OpenDAL**: fixed dead documentation links in four integration READMEs and the Lua README ([#9827](https://github.com/apache/opendal/pull/9827))
- **Apache XTable**: saved the Spark validation workflow's Maven cache only on main, so PR runs stop filling the 10 GB Actions cache quota ([#1074](https://github.com/apache/incubator-xtable/pull/1074))
- **Apache Beam**: saved the Gradle, Cargo and tox caches only on push and schedule runs (PRs and re-runs only restore), so PR runs stop filling the 10 GB Actions cache quota ([#42262](https://github.com/apache/beam/pull/42262))
- **Apache Kafka**: fixed the failing ASF Allowlist Check on trunk by moving the docker setup-qemu and setup-buildx actions to allowlisted versions ([#24680](https://github.com/apache/kafka/pull/24680))
- **Apache ShardingSphere ElasticJob**: restored the Maven cache without saving it on pull requests (setup-java v6 `cache-read-only`), so PR runs stop filling the 10 GB Actions cache quota ([#2652](https://github.com/apache/shardingsphere-elasticjob/pull/2652))
- **Rollup**: fixed a React issue link in the docs and a source comment that 404ed after the repository moved ([#6748](https://github.com/rollup/rollup/pull/6748))
- **Rollup**: added three config-file flags (`--bundleConfigAsCjs`, `--configPlugin`, `--configImportAttributesKey`) missing from `rollup --help` ([#6772](https://github.com/rollup/rollup/pull/6772))
- **Apache Hudi (hudi-rs)**: pinned a DataFusion link in the `avro_to_arrow` README that 404ed to tag 53.1.0, the last release that still has that directory ([#1304](https://github.com/apache/hudi-rs/pull/1304))
- **Starship**: saved the CI rust-cache only on pushes to `main` and `v1-main` (`save-if`), so PR runs stop filling the 10 GB Actions cache quota ([#7978](https://github.com/starship/starship/pull/7978))
- **IeumOffice**: split the CI test and e2e jobs over parallel runners (a separate check job, 4 unit-test slices, 3 Playwright shards), cutting wall time on a fork run from 66 to 25 minutes ([#944](https://github.com/pblsketch/ieumoffice/pull/944))
- **Apache GraphAr (incubating)**: replaced the Acero docs link in the README benchmark notes that returned 404 with the moved `acero/overview.html` ([#1080](https://github.com/apache/incubator-graphar/pull/1080))
- **Apache GraphAr (incubating)**: saved the C++ ccache only on pushes to main instead of on every PR run; PR-scoped caches held 6.5 GB of the 10 GB limit ([#1079](https://github.com/apache/incubator-graphar/pull/1079))
- **UnoCSS**: fixed the license link in the `reset` preset README that pointed at a missing `./LICENSE`, now `LICENSE.md` ([#5581](https://github.com/unocss/unocss/pull/5581))
- **Mermaid**: fixed the README logo, book banner image and doc links that 404ed after the docs moved, pointing them at `packages/docs` and removing links with no replacement page ([#9431](https://github.com/mermaid-js/mermaid/pull/9431))
- **Apache IoTDB**: replaced the two CI badges at the top of `README_ZH.md` that pointed at deleted workflows (404) with the `Unit-Test` and `codecov` badges `README.md` already uses ([#19697](https://github.com/apache/iotdb/pull/19697))
- **Apache SkyWalking**: fixed two 404 links in the trace data protocol doc by pointing them at their current locations ([#14327](https://github.com/apache/skywalking/pull/14327))
- **Apache brpc**: replaced the HTTP/2 spec link in the overview docs that returned 404 with the RFC 9113 page ([#3823](https://github.com/apache/brpc/pull/3823)), and made CI build caches save only on master push and restore-only on pull requests ([#3822](https://github.com/apache/brpc/pull/3822))
- **Apache Druid**: fixed three dead README links: removed the CodeQL Config badge row for a deleted workflow, and repointed the 404 querying docs link and the website-src `_data` path ([#21222](https://github.com/apache/druid/pull/21222))
- **Bacon**: fixed the README example that used the removed `--path` option, now `--project` ([#476](https://github.com/Canop/bacon/pull/476))
- **delta-rs**: fixed Python docs that called methods `DeltaTable` does not have, using the real public ones ([#5231](https://github.com/delta-io/delta-rs/pull/5231))
- **Apache Camel**: fixed the dead A2A protocol and Camel Karaf links in the README ([#32138](https://github.com/apache/camel/pull/32138))
- **Oxc**: pointed the `MAINTENANCE.md` Oxlint ecosystem CI link at `oxlint-ci.yml` instead of the removed `ci.yml` that returned 404 ([#31591](https://github.com/oxc-project/oxc/pull/31591))
- **Apache Paimon Rust**: fixed five dead links in the READMEs and the DataFusion crate homepage ([#1708](https://github.com/apache/paimon-rust/pull/1708))
- **Apache Paimon Rust**: saved the integration CI caches only on push so PR caches stop evicting the main ones ([#1707](https://github.com/apache/paimon-rust/pull/1707))

### In review

- **Apache Flink**: let `flink run` fetch and cache the job JAR from `s3://`, `hdfs://` and other URIs, for [FLINK-6405](https://issues.apache.org/jira/browse/FLINK-6405), open since 2017 ([#30140](https://github.com/apache/flink/pull/30140), draft, in dev@ discussion)
- **Apache Airflow**: fix DAG runs stuck with `max_active_runs=1` ([#77603](https://github.com/apache/airflow/pull/77603), [#77604](https://github.com/apache/airflow/pull/77604)) · exclude DAGs by tag and by `-term` search in the DAG list ([#77622](https://github.com/apache/airflow/pull/77622))
- **Apache Iceberg**: Kafka Connect, case-insensitive `id-columns` lookup ([#19042](https://github.com/apache/iceberg/pull/19042))
- **Apache Superset**: cache series: usage stats ([#47103](https://github.com/apache/superset/pull/47103)) · `superset doctor` extensions (SIP [#47258](https://github.com/apache/superset/issues/47258), under vote; [#47181](https://github.com/apache/superset/pull/47181), [#47182](https://github.com/apache/superset/pull/47182), [#47183](https://github.com/apache/superset/pull/47183), [#47184](https://github.com/apache/superset/pull/47184), [#47188](https://github.com/apache/superset/pull/47188), [#47202](https://github.com/apache/superset/pull/47202)) · Snowflake query cost estimation ([#47179](https://github.com/apache/superset/pull/47179))

### Writing

[seunggabi.github.io](https://seunggabi.github.io/): 100+ posts on CDC, Kafka Connect, Iceberg, Flink and Spark internals, system design, and notes from production. Recent:

- [When long task names all look the same in the Airflow grid](https://seunggabi.github.io/posts/airflow-long-task-names/)
- [Fetching the job JAR from S3 in `flink run` (FLINK-6405)](https://seunggabi.github.io/posts/flink-cli-remote-jar/)
- [Why `max_active_runs=1` DAGs stall in Airflow](https://seunggabi.github.io/posts/airflow-max-active-runs-deadlock/)
- [Excluding DAGs by tag and name in the Airflow DAG list](https://seunggabi.github.io/posts/airflow-dag-list-exclude/)

(Posts are in Korean, each with a short English summary.)

### Side projects

- [claude-dashboard](https://github.com/seunggabi/claude-dashboard): k9s-style TUI for Claude Code sessions (Go, Bubble Tea, tmux)
- [jetbrains-agent-tabs](https://github.com/seunggabi/jetbrains-agent-tabs): JetBrains IDE plugin that shows each project's branch and agent state (⏳/❓/✓) on its tab, paired with claude-dashboard · [Marketplace](https://plugins.jetbrains.com/plugin/37068-agent-tabs)
- [jetbrains-index-ignore](https://github.com/seunggabi/jetbrains-index-ignore): JetBrains IDE plugin that excludes folders from indexing with a `.indexignore` file in `.gitignore` syntax · [Marketplace](https://plugins.jetbrains.com/plugin/37071-index-ignore)
- [agent-kakao](https://github.com/seunggabi/agent-kakao): CLI and MCP server that lets AI agents read and send KakaoTalk messages through the desktop app (Windows, macOS)
- [mac-ops](https://github.com/seunggabi/mac-ops): macOS cleanup CLI that keeps removed files for 72 hours so they can be restored, with [mac-optimize](https://github.com/seunggabi/mac-optimize), a Claude Code skill that checks the Mac with parallel agents
- [cron-manager](https://github.com/seunggabi/cron-manager): crontab GUI desktop app (Electron)
- Three Whale browser extensions (auto-skip, auto-refresh, clip-history): 60,000+ users in total (as of Nov 2024)

[![Stars](https://img.shields.io/github/stars/seunggabi/jetbrains-agent-tabs?style=social)](https://github.com/seunggabi/jetbrains-agent-tabs/stargazers)
