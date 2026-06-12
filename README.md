<div align="center">

<img src="https://www.kaizenstat.com/logo.svg" alt="KaizenStat" width="96" height="96" />

<br />

# KaizenStat

**Open Source Python ML Library · v0.6.0**

*Data Health Measurement, AutoML, Pipeline Debugging, and Continuous Improvement*

<br />

[![PyPI](https://img.shields.io/pypi/v/kaizenstat?color=0f172a&labelColor=0f172a&logo=pypi&logoColor=white&style=flat-square)](https://pypi.org/project/kaizenstat/)
[![Python](https://img.shields.io/badge/python-3.8%2B-0f172a?logo=python&logoColor=white&style=flat-square)](https://pypi.org/project/kaizenstat/)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f172a?style=flat-square)](https://github.com/kaizenstat-python/KaizenStat/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/kaizenstat-python/KaizenStat?color=0f172a&style=flat-square&logo=github&logoColor=white)](https://github.com/kaizenstat-python/KaizenStat/stargazers)
[![Status: Production](https://img.shields.io/badge/status-production%20stable-0f172a?style=flat-square)](https://pypi.org/project/kaizenstat/)
[![Docs](https://img.shields.io/badge/docs-kaizenstat.com%2Fdocs-0f172a?style=flat-square)](https://www.kaizenstat.com/docs)

<br />

```bash
pip install kaizenstat
```

<br />

</div>

---

## What is KaizenStat?

KaizenStat is a **production-grade open source Python library** that wraps the entire ML workflow — from raw CSV to a deployed, explained, trusted model — in a single, coherent pipeline.

The name comes from **改善 (kaizen)** — the Japanese philosophy of *continuous improvement*. Every method in the library is designed to move your model one step closer to production-readiness.

```
Health → Validate → Fix → Train → Debug → Improve
```

Most ML frameworks help you build models. KaizenStat helps you **trust** them.

<br />

## The 60-Second Quickstart

```python
from kaizenstat import DataDoctor

# One line — file to production model
result = DataDoctor.quick_train("titanic.csv", target="Survived")

print(result.best_model)       # LogisticRegression (CV: 0.834)
print(result.feature_report)   # Top 10 features ranked by impact
result.save("titanic.joblib")  # sklearn-compatible pipeline
```

Or use the full pipeline with full control:

```python
from kaizenstat import DataDoctor

doctor = DataDoctor()
doctor.load("titanic.csv").fit(target="Survived")

health   = doctor.health()          # 0–100 data quality score
doctor.validate()                   # leakage + assumption checks
clean_df = doctor.fix(safe=True)    # auto-fill, dedup, fix skew
result   = doctor.train(cv=5)       # benchmark 8 algorithms, tune best
debug    = doctor.debug_model()     # failure mode analysis
doctor.report()                     # full HTML report
```

Or run everything from one call:

```python
result = doctor.run()   # health → validate → fix → train → debug → improve
```

<br />

## Core Pipeline

| Stage | Method | What it does |
|---|---|---|
| **Load** | `doctor.load(path)` | Reads CSV, Parquet, Excel, or URL via Polars |
| **Fit** | `doctor.fit(target=...)` | Registers target column, detects task type |
| **Health** | `doctor.health()` | Returns 0–100 score with penalty breakdown |
| **Validate** | `doctor.validate()` | Statistical assumption + leakage checks |
| **Fix** | `doctor.fix(safe=True)` | Fills nulls, removes duplicates, fixes skew, balances classes |
| **Train** | `doctor.train(cv=5)` | Benchmarks 8+ algorithms, tunes the best, returns pipeline |
| **Debug** | `doctor.debug_model()` | Failure-mode analysis, bias detection, feature impact |
| **Improve** | `doctor.improve()` | Ranked list of next actions with expected gain |
| **Trust** | `doctor.trust_score()` | Production readiness report (0–100) |
| **Report** | `doctor.report()` | Exports a self-contained HTML report |
| **Export** | `doctor.export_model(path)` | Saves a `joblib` pipeline reloadable anywhere |

<br />

## Install Options

```bash
# Core
pip install kaizenstat

# With GPU-accelerated models (XGBoost, LightGBM)
pip install kaizenstat[gpu]

# With NLP / text support
pip install kaizenstat[nlp]

# With AI advisor (Claude-powered explanations)
pip install kaizenstat[ai]

# Fast data loading (Polars backend)
pip install kaizenstat[fast]

# Everything
pip install kaizenstat[all]
```

<br />

## The CLI

Every pipeline method is available on the command line:

```bash
kz health   data.csv --target label
kz validate data.csv --target label
kz fix      data.csv --target label --out clean.csv
kz train    data.csv --target label --cv 5
kz debug    data.csv --target label
kz improve  data.csv --target label
kz report   data.csv --target label --out report.html
kz auto     data.csv --target label          # runs the full pipeline
kz export   data.csv --target label --out model.joblib
kz codegen  data.csv --target label          # generates a training script
```

<br />

## NLP / Text Mode

KaizenStat detects text columns automatically. Zero config required.

```python
# data has a "review" column with raw text → just works
doctor.load("reviews.csv").fit(target="sentiment")
result = doctor.run()   # TF-IDF / sentence-transformer embeddings applied automatically
```

Enable full transformer embeddings:

```bash
pip install kaizenstat[nlp]
```

<br />

## Trust & Production Readiness

Before you ship, check if your model is actually ready:

```python
report = doctor.trust_score()
print(report.score)          # 0–100 production readiness
print(report.flags)          # list of blocking issues
print(report.recommendations)
```

The Trust Score checks: calibration, drift sensitivity, class balance, leakage risk, overfitting signals, and prediction consistency.

<br />

## AI Advisor

With `pip install kaizenstat[ai]`, every result can be explained in plain English:

```python
import os
os.environ["ANTHROPIC_API_KEY"] = "your-key"

result = doctor.train()
result.explain()   # Claude-powered natural language explanation of your model
```

<br />

## Architecture

```
kaizenstat/
├── doctor/          DataDoctor — the main orchestrator
├── health/          Data health scoring & text health
├── validate/        Statistical assumption & leakage checks
├── fix/             Auto-fix engine (nulls, skew, imbalance, duplicates)
├── model/           Trainer — benchmarks 8+ algorithms, tunes best
├── debug/           Failure-mode analysis, feature impact, bias detection
├── improve/         Ranked improvement suggestions
├── reliability/     Trust analyzer, production readiness score
├── intelligence/    Claude AI advisor integration
├── output/          HTML reporter
├── cli/             kz CLI commands (typer)
└── core.py          Legacy v0.2 backward compat
```

<br />

---

## The Team

<br />

<table>
<tr>

<td align="center" width="260">
<img src="https://i.postimg.cc/02cvHZ2Y/IMG-4853.avif" width="88" height="88" style="border-radius:50%;object-fit:cover;" alt="Masuddar Rahaman" /><br />
<strong>Masuddar Rahaman</strong><br />
<sub>Founder · Lead Architect</sub><br />
<sub><em>Built KaizenStat from the ground up — the Python library, the learning ecosystem, and the infrastructure behind it. Focused on making ML engineering accessible to every student worldwide.</em></sub><br /><br />
<a href="https://github.com/Masuddar"><img src="https://img.shields.io/badge/GitHub-Masuddar-0f172a?style=flat-square&logo=github&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/masuddar-rahaman/"><img src="https://img.shields.io/badge/LinkedIn-masuddar--rahaman-0f172a?style=flat-square&logo=linkedin&logoColor=white" /></a>
</td>

<td align="center" width="260">
<img src="https://i.postimg.cc/mZ9PZg1k/IMG-3848.avif" width="88" height="88" style="border-radius:50%;object-fit:cover;" alt="Kriti Sharma" /><br />
<strong>Kriti Sharma</strong><br />
<sub>Co-founder · AI Research Lead</sub><br />
<sub><em>Drives the KaizenStat learning curriculum and open-source research direction. Shapes how students engage with deep learning and predictive modeling through community-first challenges.</em></sub><br /><br />
<a href="https://github.com/kriti-sharma-ai"><img src="https://img.shields.io/badge/GitHub-kriti--sharma--ai-0f172a?style=flat-square&logo=github&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/kriti-sharma-795116377/"><img src="https://img.shields.io/badge/LinkedIn-kriti--sharma-0f172a?style=flat-square&logo=linkedin&logoColor=white" /></a>
</td>

<td align="center" width="260">
<img src="https://github.com/abhishiktadutta.png" width="88" height="88" style="border-radius:50%;object-fit:cover;" alt="Abhishikta Dutta" /><br />
<strong>Abhishikta Dutta</strong><br />
<sub>Co-founder · Full Stack Engineer</sub><br />
<sub><em>Responsible for the KaizenStat platform infrastructure — member dashboards, certificate systems, and the tools that keep the community running at scale.</em></sub><br /><br />
<a href="https://github.com/abhishiktadutta"><img src="https://img.shields.io/badge/GitHub-abhishiktadutta-0f172a?style=flat-square&logo=github&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/abhishikta-dutta1"><img src="https://img.shields.io/badge/LinkedIn-abhishikta--dutta-0f172a?style=flat-square&logo=linkedin&logoColor=white" /></a>
</td>

</tr>
</table>

<br />

---

## Contributing

KaizenStat is built in the open. All contributions — code, docs, bug reports, or ideas — are welcome.

```bash
git clone https://github.com/kaizenstat-python/KaizenStat.git
cd KaizenStat
pip install -e ".[all]"
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Open issues, start discussions, or submit a PR directly.

<br />

## Links

| | |
|---|---|
| **Website** | [kaizenstat.com](https://www.kaizenstat.com) |
| **Docs** | [kaizenstat.com/docs](https://www.kaizenstat.com/docs) |
| **PyPI** | [pypi.org/project/kaizenstat](https://pypi.org/project/kaizenstat/) |
| **Blog** | [kaizenstat.com/blog](https://www.kaizenstat.com/blog) |
| **Competitions** | [kaizenstat.com/competitions](https://www.kaizenstat.com/competitions) |
| **Contribute** | [kaizenstat.com/contribute](https://www.kaizenstat.com/contribute) |
| **Community** | [kaizenstat.com/about](https://www.kaizenstat.com/about) |

<br />

<div align="center">
<sub>MIT License · Built with Python · Made with 改善 (kaizen) — continuous improvement</sub>
</div>
