<h1 align="center">Guillaume Marty</h1>

<p align="center">
  <b>AI &amp; Python Automation Developer</b> — La Rochelle, France<br>
  I build tools that find <b>real, reproducible bugs</b> in large open-source projects — and I fix them upstream.
</p>

<p align="center">
  <a href="https://lemoncondor.github.io/guillaume-marty/">🌐 Website</a> ·
  <a href="https://linkedin.com/in/guillaumemarty">💼 LinkedIn</a> ·
  <a href="https://github.com/LemonCondor/github-security-researcher">🔎 GSR tool</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/upstream_PRs-merged-2ea44f?style=for-the-badge" alt="merged upstream PRs">
  <img src="https://img.shields.io/badge/automated_tests-500%2B-0a7bbb?style=for-the-badge" alt="500+ tests">
  <img src="https://img.shields.io/badge/languages-Python_·_Go_·_JS-444?style=for-the-badge" alt="languages">
</p>

<p align="center"><i>Fixes merged by the maintainers of:</i></p>
<p align="center">
  <img src="https://img.shields.io/badge/Google-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/NASA-0B3D91?style=flat-square&logo=nasa&logoColor=white" alt="NASA">
  <img src="https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry">
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery">
  <img src="https://img.shields.io/badge/Pillow-11557C?style=flat-square&logo=python&logoColor=white" alt="Pillow">
  <img src="https://img.shields.io/badge/GoReleaser-00ADD8?style=flat-square&logo=go&logoColor=white" alt="GoReleaser">
  <img src="https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white" alt="Home Assistant">
</p>

---

### 🔎 [GitHub Security Researcher (GSR)](https://github.com/LemonCondor/github-security-researcher)

A Python tool I built to find real bugs in large open-source codebases — and to **never mistake an alert for a confirmed result**:

- static detectors for Go code (tree-sitter), plus logic-bug hunting driven by an LLM that is **kept honest by code**;
- every candidate is **reproduced by a failing test** on a clean checkout, then fixed with a regression test that is **red without the fix, green with it** — the verdict is always decided by code, never by the model;
- a deterministic decision engine: **LLM analysis alone can never confirm a finding**;
- 500+ automated tests · Apache-2.0.

On a blind replay against AWS Powertools, the hunter re-discovered two known bugs on its own and proved each fix (red→green) in about five minutes.

### 🧩 Bugs I found and fixed in open-source projects

| Project | Fix | Status |
|---|---|---|
| **Apache** Arrow Go | checked division `min / -1` returned a wrong value instead of an overflow error — [#1680](https://github.com/apache/arrow-go/pull/1680); Flight SQL driver could not read unsigned, large or view string/binary columns — [#1687](https://github.com/apache/arrow-go/pull/1687) | ✅ merged |
| **pgx** | after a pipeline error, later results got the field names and types of an earlier request — [#2738](https://github.com/jackc/pgx/pull/2738) | ✅ merged |
| **Google** go-github | the required status checks of a branch could not be emptied: empty lists were dropped from the request — [#4736](https://github.com/google/go-github/pull/4736) | ✅ merged |
| **NATS** Go client | listing object stores changed options shared by the whole context, so later key-value listings came back empty — [#2265](https://github.com/nats-io/nats.go/pull/2265); `ListConsumers` left a goroutine blocked forever when the caller stopped reading — [#2266](https://github.com/nats-io/nats.go/pull/2266) | ✅ merged |
| **Apache** Superset | KQL text before a multi-line string literal was lost, changing the executed query — [#45445](https://github.com/apache/superset/pull/45445) | ✅ merged |
| **Kubernetes** git-sync | panic on a git config key without a value — [#1006](https://github.com/kubernetes/git-sync/pull/1006) | ✅ merged |
| **Google** gVisor | ignored lock error in `Container.Update` — [#15632](https://github.com/google/gvisor/pull/15632) | ✅ merged |
| **AWS** Powertools | AppSync Events wildcard route matched sibling channels — [#8546](https://github.com/aws-powertools/powertools-lambda-python/pull/8546) | ✅ merged |
| **OpenTelemetry** Python | Jaeger propagator rejected URL-encoded `uber-trace-id` — [#5793](https://github.com/open-telemetry/opentelemetry-python/pull/5793) | ✅ merged |
| **Prometheus** procfs | panics on short lines in `/proc` and `/sys` parsers — [#880](https://github.com/prometheus/procfs/pull/880) | ✅ merged |
| **Prometheus** mysqld_exporter | wrong binlog file number for names with dots — [#1095](https://github.com/prometheus/mysqld_exporter/pull/1095) | ✅ merged |
| **pydata** xarray | string dimension names lost their suffix — [#11757](https://github.com/pydata/xarray/pull/11757) | ✅ merged |
| **Celery** | chain/group `repr` mangled task names and arguments — [#10855](https://github.com/celery/celery/pull/10855) | ✅ merged |
| **Pillow** | arithmetic between two TIFF `IFDRational` values failed — [#10321](https://github.com/python-pillow/Pillow/pull/10321); non-numeric XBM `#define` now raises `SyntaxError` — [#10319](https://github.com/python-pillow/Pillow/pull/10319); tRNS grey level scaled for 2/4-bit grayscale PNGs — [#10320](https://github.com/python-pillow/Pillow/pull/10320) | ✅ merged |
| **OpenTelemetry** Python contrib | empty entries in the excluded-URLs setting ignored — [#5186](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5186) | ✅ merged |
| **Canonical** LXD | panic on a whitespace-only User-Agent product — [#19250](https://github.com/canonical/lxd/pull/19250) | ✅ merged |
| **Anchore** Syft | truncated pre-release versions in Go binaries — [#5422](https://github.com/anchore/syft/pull/5422) | ✅ merged |
| **containerd** | devmapper `Mounts` swallowed the `GetSnapshot` error — [#14335](https://github.com/containerd/containerd/pull/14335) | ✅ merged |
| **NASA** PO.DAAC l2ss-py | spatial subset returned no data for northern-hemisphere granules — [#465](https://github.com/podaac/l2ss-py/pull/465) | ✅ merged |
| **Mozilla AI** any-llm | Bedrock, Anthropic, Ollama and SageMaker conversion fixes — [#1563](https://github.com/mozilla-ai/any-llm/pull/1563), [#1564](https://github.com/mozilla-ai/any-llm/pull/1564), [#1565](https://github.com/mozilla-ai/any-llm/pull/1565), [#1674](https://github.com/mozilla-ai/any-llm/pull/1674) | ✅ merged |
| **Home Assistant** | template timestamp filters raised on out-of-range values instead of returning the default — [#187312](https://github.com/home-assistant/core/pull/187312) | ✅ merged |
| **GoReleaser** | nested Dockerfile `ARG` not expanded in the base image — [#7203](https://github.com/goreleaser/goreleaser/pull/7203) | ✅ merged |
| **INSEE** pynsee | cache key mixed up `startPeriod`/`endPeriod` queries — [#311](https://github.com/InseeFrLab/pynsee/pull/311) | ✅ merged |

<sub>Background: Network &amp; Telecom Administrator diploma (m2i, 2016) · Systems &amp; Network Technician at Sanofi (2018–2022) · Tier 2 Mac Support Technician at Apple (2022–2025) · self-taught in AI &amp; automation.</sub>
