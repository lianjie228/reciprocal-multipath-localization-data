# Demand-driven residual bounds for reciprocal multipath localization

Research data for the manuscript by Chuanxi Xing, Kun Ye, Lianjie Zhang, and Runze Tian. This deposit contains frozen numerical inputs, per-run records, and saved numerical certificates used in the reported experiments. Version 1.0, 2026-11-27.

## Download and locate results

Download individual ZIP files from the [version 1.0 release](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/tag/v1.0). Each archive preserves the original relative file paths and can be extracted independently. SHA256SUMS.txt lists the SHA-256 digests of the archives and tabular audit. The CSV and JSON files are plain UTF-8. The MAT files use MATLAB's MAT v5 family of formats.

| Archive | Manuscript results | Contents |
| --- | --- | --- |
| [01-confirmation-and-development.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/01-confirmation-and-development.zip) | Section 4.1, Table 2 and Figure 2. Development audit in Section 4.2 | Frozen observations, per-call results and traces, repeated timing summaries, and the pooled saved-witness audit. |
| [02-secondary-and-difficult.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/02-secondary-and-difficult.zip) | Section 4.2, Tables 4–5 and Figure 4 | Secondary optimizer and difficult-input cohorts, case data, solver traces, and Gram-conditioning diagnostics. Figure 4 uses case IDs 1, 7, 13, and 19, methods 1 and 3, repeat 1. |
| [03-pool-scaling.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/03-pool-scaling.zip) | Section 4.2, Table 3 and Figure 3 | Four nested candidate pools in 12 environments, per-call results, and scaling summaries. |
| [04-matched-three-policy-ablation.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/04-matched-three-policy-ablation.zip) | Sections 3.1 and 4.1, Table 1 | Analytic two-path example, matched per-policy run records, stage timings, and paired comparisons. |
| [05-propagation-inputs-and-estimates.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/05-propagation-inputs-and-estimates.zip) | Section 4.3, Table 6 and Figure 5 | Frozen simulated echoes, point estimates and scores, statistical analysis, and Figure 5 source data. |
| [06-propagation-certificates.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/06-propagation-certificates.zip) | Section 4.3 | Post hoc numerical certificates and results, including the 25 winning-node solves for initially open whole-pool intervals. |
| [07-bellhop-environments-and-arrivals.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/07-bellhop-environments-and-arrivals.zip) | Section 4.3 | BELLHOP environment files (.env), calculated arrival files (.arr), and propagation checks. |
| [08-processed-ek80-echoes.zip](https://github.com/lianjie228/reciprocal-multipath-localization-data/releases/download/v1.0/08-processed-ek80-echoes.zip) | Section 4.4, Table 7 | Extracted complex spectra and preprocessing metadata for four pings, plus matched per-policy results and saved certificates. |
| [solver_grid_winner_audit.csv](solver_grid_winner_audit.csv) | Section 4.2 | Strict comparison of each returned feasible score with the largest upper bound at a rival grid node, for all 152 distinct inputs. |

Figure 1 is a schematic of the physical model and search.

## Data fields

The timing tables use seconds for fields ending in _seconds. Each timing call is identified by its environment or case, method and repeat. Positions are horizontal range and depth in metres. Quantities ending in _m2 are squared position errors in square metres. Relative gaps and speed ratios are dimensionless. Candidate indices ending in _1based, and the saved MATLAB candidate indices, start at one. In the processed spectrum files, f_hz contains 512 physical frequencies in hertz, the four spectrum columns correspond to the four consecutive FM pings, and y contains the normalized observations used in the search. The associated JSON gives instrument settings and processing details.

## EK80 data source and attribution

The processed spectra derive from Rokas Kubilius (2024), *Test data: Calibration sphere measured with keel-mounted echosounders on RV G.O. Sars*, version 1.0, Institute of Marine Research, Norwegian Marine Data Centre, [DOI 10.21335/NMDC-1713052835-T2023006](https://doi.org/10.21335/NMDC-1713052835-T2023006). The source is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The authors selected four ES70-7C FM pings, averaged the four receive sectors coherently, applied a tapered time window, and extracted the complex spectra at 512 physical frequencies. The raw file is available from the cited data centre.

The repository contains research data and saved numerical records. Implementation and analysis scripts can be requested from the corresponding author. The source dataset retains its stated CC BY 4.0 license.

## Cite this version

Chuanxi Xing, Kun Ye, Lianjie Zhang, and Runze Tian (2026), *Research data for Demand-driven residual bounds for reciprocal multipath localization*, version 1.0, GitHub.
