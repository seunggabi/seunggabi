## Data Engineer · CDC, Streaming, Lakehouse

10 years in software, 8+ years in data engineering. I build and run data platforms from CDC and streaming to an Iceberg lakehouse and BI. When the root cause is in open source, I fix it upstream: 150 merged PRs since 2018, 45 of them in Apache Superset.

At scale: CDC for about 200 MySQL tables into Iceberg on a 3-minute commit cycle, about 1.7 million app events a day, 1,200+ Airflow DAGs, and (at NAVER) a log system handling hundreds of millions of events a day.

[![Blog](https://img.shields.io/badge/-Blog-0A66C2?style=flat-square)](https://seunggabi.com/)
[![Portfolio](https://img.shields.io/badge/-Portfolio-2E7D32?style=flat-square)](https://seunggabi.com/portfolio/)
[![Resume](https://img.shields.io/badge/-Resume-555555?style=flat-square)](https://seunggabi.com/resume-en/)
[![Linkedin Badge](https://img.shields.io/badge/-LinkedIn-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/seunggabi)](https://www.linkedin.com/in/seunggabi/)
<a href="mailto:seunggabi@gmail.com"><img src="https://img.shields.io/badge/-seunggabi@gmail.com-333333?style=flat-square&logo=Gmail&logoColor=white"/></a>

### Open source highlights

- **Apache Superset**: proposed and shipped an optional download reason for CSV/XLSX exports ([SIP-230](https://github.com/apache/superset/issues/44512), [#44499](https://github.com/apache/superset/pull/44499)), `epoch_us` time format ([#44500](https://github.com/apache/superset/pull/44500)), `superset doctor` cache check ([#47120](https://github.com/apache/superset/pull/47120))
- **Apache Iceberg**: case-insensitive `id-columns` in Kafka Connect ([#19042](https://github.com/apache/iceberg/pull/19042))
- **Apache Spark**: `SparkSession.builder.config(Map)`, released in 3.4.0 ([#37478](https://github.com/apache/spark/pull/37478))
- **Apache Airflow**: `TableauOperator` template fields ([#29360](https://github.com/apache/airflow/pull/29360))
- **PyAthena**: complex type parsing fix ([#763](https://github.com/pyathena-dev/PyAthena/pull/763))
- **IeumOffice**: median CI time cut from 53 to 27 minutes by splitting the test and e2e suites across parallel runners ([#944](https://github.com/pblsketch/ieumoffice/pull/944))
- **In progress**: stuck DAG runs with `max_active_runs=1` ([Airflow #77604](https://github.com/apache/airflow/pull/77604)), remote job JARs in `flink run` ([Flink #30140](https://github.com/apache/flink/pull/30140), draft)

[More contributions →](https://seunggabi.com/portfolio/)

### Writing

[seunggabi.com](https://seunggabi.com/): posts on CDC, Kafka Connect, Iceberg, Flink and Spark internals, and system design. In Korean, each with a short English summary.

### Side projects

- [agent9s](https://github.com/seunggabi/agent9s) (formerly claude-dashboard): k9s-style TUI for Claude Code and Codex sessions
- [Agent Tabs](https://github.com/seunggabi/jetbrains-agent-tabs): git branch and agent state on JetBrains IDE window tabs
- [agent-kakao](https://github.com/seunggabi/agent-kakao): CLI and MCP server for KakaoTalk desktop
- [mac-ops](https://github.com/seunggabi/mac-ops): macOS cleanup CLI with a 72-hour undo

### AI usage

<a href="https://heatmap.seunggabi.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://heatmap.seunggabi.com/api/heatmap?colorScheme=dark&stats=false&weekday=false&start=2026-01-01&days=365">
    <img alt="Heatmap of my daily AI coding cost over the last year" src="https://heatmap.seunggabi.com/api/heatmap?colorScheme=light&stats=false&weekday=false&start=2026-01-01&days=365" width="100%">
  </picture>
</a>

Daily Claude Code and Codex cost, built with [ai-heatmap](https://github.com/seunggabi/ai-heatmap).
