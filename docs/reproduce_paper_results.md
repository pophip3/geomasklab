# Reproduce paper results

Manuscript: **GeoMaskLab: Replayable measurements for segmentation masks**.

Install the supplied source edition using the pinned commands in the [README](../README.md#installation).
The source archive manifest records its exact Git commit and file hashes.
It includes the measurement helper, bundled NAIP data, complete dependency locks
and validated water V5 inference scripts. The historical manuscript snapshot
[`15233af`](https://github.com/pophip3/geomasklab/tree/15233afa4db75b59a813cdaa3b62c59eb7c5e457)
remains available for source comparison.

## Offline checks for the article

Download [Supplementary Material 3](https://github.com/pophip3/geomasklab/releases/download/v1.0.0-repro.20261016/GeoMaskLab_SM3_Verification_20261227.zip) (`GeoMaskLab_SM3_Verification_20261227.zip`) and open its README. The archive contains copies of the inputs used in these checks. You can run them without a GPU, model weights or either of the other archives.

- **Section 2.2.** Run `check.py` and compare the line beginning `Categorical control` with `run.txt`. The three counts sum to 245,760 valid pixels.
- **Section 3.1.** Run `reopen.py`. In `reopen.csv` the first row gives the right-half count of 63,028. The next two rows give the restored and original whole-image counts, both 142,629. For the polygon check, use the separate environment described in the README and compare your output with `zones/consistency.csv`.
- **Sections 3.1 and 4.** Run `domain_checks.py` to reproduce `domain_pairs.csv`. Of the 84 pairs, 45 have shared valid pixels. The other 39 have no shared pixels, so their change counts are blank. In 24 of the 45 comparisons, setting excluded pixels to zero increased the apparent number of label changes. The file `paired_cover.csv` gives both coverage values for each of the 45 comparable pairs.
- **Sections 3.3 and 3.4.** After `check.py` and `domain_checks.py`, run `cover_summary.py`. The script `check.py` also recalculates the six-image metrics and writes the counts for each water scene to `water.csv`. The first data row of `water_summary.csv` includes the median IoU of 49.60% for 37 scenes with reference water. The last row gives the pooled IoU of 82.27% for all 65 scenes.

## Figure and metric map

| Manuscript item | Inputs and procedure | Result |
| --- | --- | --- |
| Figure 1 | Workflow illustration in the article source archive | Software workflow diagram |
| Figure 2 | Launch `geomasklab-ui`; explore the browser workbench | Workbench interface screenshot |
| Figure 3 | Reference-assessment and version-comparison views; credited OpenEarthMap scene | Interface illustrations; see [workbench guide](presentation_workbench.md) |
| Section 3.1 / Figure 4 | Bundled NAIP pixels; `examples/reproduce_paper_results.py` | Four denominators, coverage values, verified packets and common-domain accounting |
| Section 3.2 / Figure 5 | P1133 aircraft reconstruction in Supplementary Material 1 | TP 84,670; FP 20,278; FN 2,459; IoU 78.83%; Dice 88.16% |
| Section 3.3 / Table 4 / Supplementary Figure S1 | Six-image numerical records; helper with `--records` | Six coverage/IoU/Dice rows and twelve coverage values |
| Section 3.4 | 65 per-scene numerical records; helper with `--records` | Pooled counts, IoU, Dice, precision, recall and negative-scene counts |

Figures 1-3 illustrate the workflow and interface. The helper produces a PNG
reconstruction of Figure 4 measurements. The article source archive contains
the publication artwork and captions.

## Bundled pixel measurements

From the repository root, after installation:

```powershell
.\.venv\Scripts\python.exe examples/reproduce_paper_results.py
.\.venv\Scripts\geomasklab.exe verify output/paper-results/whole.zip
.\.venv\Scripts\geomasklab.exe verify output/paper-results/right.zip
.\.venv\Scripts\geomasklab.exe verify output/paper-results/valid.zip
.\.venv\Scripts\geomasklab.exe verify output/paper-results/empty.zip
.\.venv\Scripts\geomasklab.exe verify-comparison output/paper-results/whole-right-comparison.zip
```

On Linux/macOS, use `.venv/bin/python` and `.venv/bin/geomasklab`.
Expected coverage is 54.41%, 48.09%, 53.52% and undefined, respectively.
The common-domain changed-pixel count is zero, and the saved total and
excluded-domain changes are both -79,601 pixels.
The helper checks the input hashes, integer counts and ratios and exits nonzero
on a mismatch. Use `--output output/paper-results-2` for another run.

## Numerical records for Table 4 and the water assessment

Download [Supplementary Material 2](https://github.com/pophip3/geomasklab/releases/download/v1.0.0-repro.20261016/GeoMaskLab_Supplementary_Experiment_Records.zip) (`GeoMaskLab_Supplementary_Experiment_Records.zip`). The [reproduction release](https://github.com/pophip3/geomasklab/releases/tag/v1.0.0-repro.20261016) lists the SHA-256 checksum for each numbered archive. The six-image counts are in `six_image_metrics.csv`. The file `six_image_independent-audit.json` records the 30 command-line checks and the rejection of the altered WHU_42_0 record. Per-scene water counts are in `water_65_scene_results.json`.
Keep the ZIP in the repository root and run:

```powershell
.\.venv\Scripts\python.exe examples/reproduce_paper_results.py --records GeoMaskLab_Supplementary_Experiment_Records.zip --output output/paper-results-with-records
```

`table4_metrics.csv` reproduces each row to the paper's two decimal places.
Whole and Right also supply the twelve values plotted in Supplementary Figure S1.
`water_metrics.json` sums the 65 scene records and checks TP 1,356,978,
FP 35,782 and FN 256,701, with IoU 82.27%, Dice 90.27%, precision 97.43%
and recall 84.09%. Of 28 scenes with no labelled water, five have false positives.
These commands recalculate the published numerical records.

## Model reconstruction

Extract [Supplementary Material 1](https://github.com/pophip3/geomasklab/releases/download/v1.0.0-repro.20261016/GeoMaskLab_Supplementary_Reproducibility_Evidence_20261018_v7.zip) (`GeoMaskLab_Supplementary_Reproducibility_Evidence_20261018_v7.zip`) into a separate directory.

- Six-image WHU/iSAID experiment: follow `public-model-case/README.md` for official
  inputs, fixed sample selection, RemoteSAM assets, inference and measurement.
  This case uses 896 x 896 model inputs, threshold 0.5 and restoration to the source grid.
- Figure 5 aircraft case: follow
  `current-software-runs/current-software-results-20261007/reviewer-reproduction/README.md`.
- Water evaluation: download the [V5 checkpoint](https://github.com/pophip3/geomasklab/releases/download/v1.0.0-repro.20261016/GeoMaskLab_Water_V5_Checkpoint.zip). Follow the [V5 inference guide](https://github.com/pophip3/geomasklab/blob/v1.0.0-submission.20261018.1/evaluation/water_v5/README.md) with
  the official OpenEarthMap rasters and SAM checkpoint to regenerate all 65 masks.
  The script checks source hashes and every scene's TP, FP and FN against the
  archived experiment. The checkpoint SHA-256 is
  `ef86d7d5c4e1b9c30762f72a5435b59efe2da917e5a04a9b2364bf977a85596e`.

The reconstruction guides identify the separately obtained imagery, labels and
weights. The six-image and P1133 prediction rasters are regenerated by inference.

## Replay the seven archived publication packets

With the GeoMaskLab environment installed, change to the extracted supplement:

```sh
python release-v1.0.0/replay_publication.py --archive release-v1.0.0/GeoMaskLab-rc4-publication-packets.zip --output reader-replay
```

Use the absolute path to the installed environment's Python if it is not activated.
Expected result: `packet_count: 7`, `all_passed: true`.
These are the historical controlled packets listed in the supplement.
