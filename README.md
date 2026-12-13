# LIBXSMM performance results

Single-core performance-regression results of [LIBXSMM](https://github.com/libxsmm/libxsmm), measured on every push and published as a dashboard: https://libxsmm.github.io/libxsmm-perf/

This repository is written by CI (`scripts/perf/publish.sh` in LIBXSMM); do not edit it by hand.

* `data/raw/<partition>/<year>/<sha>-<time>.json`: one record per run (`scripts/tool_perf.py`)
* `data/agg/`: aggregated series and regression flags (`scripts/perf/aggregate.py`)
* `index.html`, `app.js`, `style.css`: dashboard (`scripts/perf/site`)
