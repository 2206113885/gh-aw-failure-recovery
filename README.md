# Does Success Mean Recovery?

*An Empirical Study of Consecutive Failures in GitHub Agentic Workflows*

This replication package covers 90 days of [GH-AWTrace](https://huggingface.co/datasets/jaykay9999/GHAWTrace/tree/f50c109e3ebd832169f1035079943afe23c30dd7) data from 1,797 repositories. It includes 731,369 eligible runs across 6,414 workflows and manual annotations for 100 failure streaks.

## Quick start

Run from the repository root with Python 3.14.

```sh
python3.14 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py --statistics-only
```

The analysis runs offline. `results/statistics.json` contains the estimates and sensitivity analyses. All **212 checks** in `results/checks.json` should pass.

## Results

| Paper | Analysis | Output in `results/` |
| --- | --- | --- |
| Table 1 | [RQ1](docs/analysis-protocol.md) · Cohort selection | `table1-cohort.csv` |
| Figure 4 | Length and observed span of 13,085 streaks | `RQ1_segments.csv` |
| Table 2 | [RQ2](docs/rq2-codebook.md) · Stratified sampling | `table2-sampling.csv` |
| Table 3 | Additional failure categories | `table3-extensions.csv` |
| Figure 5 | Causes and stages for 200 failed runs | `RQ2_category_distribution.csv`<br>`RQ2_stage_distribution.csv` |
| Figure 6 | Recurrence across 100 failure pairs | `RQ2_recurrence.csv` |
| Table 4 | [RQ3](docs/rq3-codebook.md) · Ending modes for 28 streaks | `table4-ending-modes.csv` |
| Figure 7 | Operation state in the next successful run | `statistics.json` → `rq3.by_relation`, `rq3.by_agent` |

Runs may have multiple causes (Figure 5) and streaks may have multiple ending modes (Table 4). Figure 6 counts each pair once.

## Figures

Run `python reproduce.py` to write eight PDFs to `results/figures/` and the figure data to `results/figure-data.json`.

- **1–3** · [Original PDFs](figures/)
- **4–7** · Inkscape on `PATH` and Latin Modern Roman 10 Regular. Set `LMROMAN_FONT` to the path of `lmroman10-regular.otf` if necessary.
- **8** · [TikZ source](figures/Fig8.tex) compiled with [Tectonic](https://tectonic-typesetting.github.io/) on `PATH` (tested with 0.17.0). The first build may download TeX packages.

## Annotations

Join [streaks](data/rq2_streaks.csv), [failed runs](data/rq2_runs.csv) and [endings](data/rq3_endings.csv) on `sample_id`. For the 28 endings, `role=late` identifies the last failure before success. Cohen’s κ uses the [independent labels](data/rq2_agreement_inputs.csv).

[Case index](evidence/cases.md) · Figure 8a [S031](evidence/cases.md#s031) · 8b [S010](evidence/cases.md#s010) · 8c [S044](evidence/cases.md#s044) · 8d [S016](evidence/cases.md#s016)

<details>
<summary><strong>Optional checks against GH-AWTrace</strong></summary>

Choose one way to rebuild the cohort. Both use the packaged [earlier attempts](data/earlier_attempts.parquet). DuckDB may use over 13 GiB of temporary space.

**Local metadata** (directory containing `tables/`)

```sh
python reproduce.py --statistics-only --raw /path/to/ghawtrace --output rebuilt-results
```

**Download the metadata** ([manifest](data/release-files.json), 1.53 GB)

```sh
python reproduce.py --statistics-only --fetch source-metadata --output rebuilt-results
```

To verify 40 ZIP archives and the cited line ranges, place the 13 [TAR files](evidence/cases.md) (222 MB total) in `/path/to/ghawtrace/logs/`.

```sh
python reproduce.py --statistics-only --evidence-raw /path/to/ghawtrace --output evidence-check
```

</details>

[Source hashes](data/provenance.json) · [Rights and privacy](docs/rights.md)
