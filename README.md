# Does Success Mean Recovery?

*An Empirical Study of Consecutive Failures in GitHub Agentic Workflows*

This replication package includes a 90-day extract of [GH-AWTrace](https://huggingface.co/datasets/jaykay9999/GHAWTrace/tree/f50c109e3ebd832169f1035079943afe23c30dd7) and manual annotations for 100 failure streaks. The analysis covers 731,369 runs across 6,414 workflows in 1,797 repositories.

## Quick start

Run from the repository root with Python 3.14. The analysis runs offline after setup.

```sh
python3.14 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py --statistics-only
```

A successful run passes **212 checks**. `results/checks.json` lists the expected and observed values. `results/statistics.json` contains the main results and sensitivity analyses.

## Results by research question

| Paper | Analysis | Output in `results/` |
| --- | --- | --- |
| Table 1 | [RQ1](docs/analysis-protocol.md) · Cohort selection | `table1-cohort.csv` |
| Figure 4 | Length and observed span of 13,085 streaks | `RQ1_segments.csv` |
| Table 2 | [RQ2](docs/rq2-codebook.md) · Stratified sampling | `table2-sampling.csv` |
| Table 3 | Additional failure categories | `table3-extensions.csv` |
| Figure 5 | Causes and blocking stages for 200 failed runs | `RQ2_category_distribution.csv`<br>`RQ2_stage_distribution.csv` |
| Figure 6 | Recurrence across 100 failure pairs | `RQ2_recurrence.csv` |
| Table 4 | [RQ3](docs/rq3-codebook.md) · Ending modes for 28 streaks | `table4-ending-modes.csv` |
| Figure 7 | State of the original operation in the next successful run | `statistics.json` → `rq3.by_relation`, `rq3.by_agent` |

A failed run may have multiple causes in Figure 5. Figure 6 counts each pair once. In Table 4, six of the 28 cases have multiple ending modes.

## Generate the figures

With Inkscape and [Tectonic](https://tectonic-typesetting.github.io/) on `PATH`, run `python reproduce.py`. The eight PDFs go to `results/figures/`. `results/figure-data.json` lists filenames, counts, and case IDs.

- **Figures 1–3** use the [original PDFs](figures/).
- **Figures 4–7** are plotted from the results using Latin Modern Roman 10 Regular. If needed, set `LMROMAN_FONT` to the full path of `lmroman10-regular.otf`.
- **Figure 8** is compiled from [TikZ](figures/Fig8.tex). Tectonic (tested with 0.17.0) may download packages on first use.

## Case evidence

Join the [sampled streaks](data/rq2_streaks.csv), [failed runs](data/rq2_runs.csv), and [subsequent successes](data/rq3_endings.csv) on `sample_id`. For each of the 28 endings, `role=late` identifies the last failure before success. Use the [independent annotations](data/rq2_agreement_inputs.csv) to reproduce Cohen’s κ.

The [case index](evidence/cases.md) links 13 cases to their logs. Figure 8 shows [S031](evidence/cases.md#s031), [S010](evidence/cases.md#s010), [S044](evidence/cases.md#s044), and [S016](evidence/cases.md#s016) in panel order.

<details>
<summary><strong>Optional checks against GH-AWTrace</strong></summary>

Use either command to rebuild the cohort. Both verify the [metadata hashes](data/release-files.json) and use the packaged [earlier attempts](data/earlier_attempts.parquet). The DuckDB join can use more than 13 GiB of temporary disk space.

```sh
# Local directory containing tables/
python reproduce.py --statistics-only --raw /path/to/ghawtrace --output rebuilt-results

# Download the pinned metadata (1.53 GB) and rebuild
python reproduce.py --statistics-only --fetch source-metadata --output rebuilt-results
```

To verify 40 ZIP archives and the cited line ranges, place the 13 [TAR files](evidence/cases.md) (222 MB total) in `/path/to/ghawtrace/logs/`.

```sh
python reproduce.py --statistics-only --evidence-raw /path/to/ghawtrace --output evidence-check
```

</details>

[Source hashes](data/provenance.json) · [Rights and privacy](docs/rights.md)
