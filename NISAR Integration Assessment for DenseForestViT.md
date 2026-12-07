# NISAR Integration Assessment for DenseForestViT

Dec 7, 2026 

## Summary

NISAR cannot be added to the current DenseForestViT workflow. The blocker is timing, not data volume. The earliest NISAR acquisition over the 200 training AOIs is 21 October 2025. That is ten months after the GEDI reference window (April 2019 to December 2024) closes, and after the 2024 covariate stack the model is trained on.

Coverage itself is strong. Every AOI has 30 to 97 GCOV acquisition dates, with a median revisit of 6 days. However, only six weeks of that record (22 October to 1 December 2026) is at VALIDATED maturity. The rest is BETA or PROVISIONAL.

NISAR therefore belongs in a follow-on study (Paper 2) built on a matched 2025–2026 epoch, not in Paper 1.

## Workflow context

DenseForestViT is trained on GEDI footprints from 200 non-overlapping 10 × 10 km AOIs in the southern and central Appalachian Level IV ecoregions. Each filtered GEDI L1B/L2A/L2B shot from 1 April 2019 to 31 December 2024 is the centroid of a 32 × 32 pixel chip. Those chips are cut from eight EO modalities (41 bands) at native resolution.

The only SAR input is Sentinel-1 C-band GRD: VV, VH, the VV/VH ratio and a normalized difference. The optical inputs are annual median composites. Stage 2 runs wall-to-wall inference from 2024 imagery at Sewanee, MLBS and ORNL. Stage 3 checks the resulting maps against ALS and field data at those sites.

NISAR adds L-band (24 cm) SAR. L-band reaches deeper into the canopy than C-band and responds more to woody structure and biomass. For this workflow the product that matters most is GCOV, which supplies terrain-corrected HH/HV backscatter. GSLC (coherence) would be a secondary input.

## Methods

The full NISAR archive over the training AOIs was queried through NASA CMR with the `earthaccess` Python package in a Colab notebook ([NISAR\_Availability](https://github.com/MayerT1/NISAR_Availability)). The query used the ASF short names ([ASF NISAR docs](https://nisar-docs.asf.alaska.edu/earthdata-search/)).

- **Collections:** GCOV, GSLC and GUNW (L2) and RSLC (L1), each at VALIDATED, PROVISIONAL and BETA maturity (12 collections).
- **Space and time:** one search over the extent of all AOIs (−87.24 to −79.62° E, 33.02 to 38.71° N), with a date window of 1 July 2025 to 31 December 2026. Granules were kept only where their actual footprint overlaps an AOI polygon.
- **Counts:** for each AOI and product, both unique granules (images) and unique acquisition dates (observations), after removing duplicate granules.
- **Temporal summary:** for each AOI, computed on GCOV: first and last date, total span, median, minimum and maximum gap between dates, number of tracks and orbit directions. Also the number of AOIs observed each day and each month.

## Results

NISAR imaged all 200 AOIs from 21 October 2025 to 1 December 2026, in every product and at every maturity level. VALIDATED granules cover only the last six weeks of that record.

| Maturity | Acquisition window | GCOV | GSLC | GUNW | RSLC |
| --- | --- | --- | --- | --- | --- |
| BETA | 21 Oct 2025 – 19 Jan 2026 | 133 | 133 | 101 | 134 |
| PROVISIONAL | 1 Nov 2025 – 21 Oct 2026 | 336 | 333 | 304 | 343 |
| VALIDATED | 22 Oct 2026 – 1 Dec 2026 | 94 | 92 | 89 | 92 |

Granules overlapping at least one AOI. GUNW windows end slightly earlier (VALIDATED from 10 Oct 2026, PROVISIONAL to 9 Oct 2026).

Per-AOI GCOV depth, all maturity levels combined:

- **Acquisition dates:** 30 to 97 per AOI, median 57 (interquartile range 49–71).
- **Revisit:** median gap of 6 days (4 to 11 days across AOIs), from both ascending and descending passes.
- **Tracks:** 2 to 4 per AOI, median 3.
- **Span:** 390 to 403 days.
- **Gaps:** AOIs on only two tracks have a longest gap of 156 days, and they carry the 30-date minimum.
- **Co-occurrence:** up to 129 AOIs were imaged on the same day (13 December 2025). Ten dates reach at least 124 AOIs.

&#91;embedded content: NISAR\_AOI\_Coverage.ipynb · CMR query of NISAR\_L2\_GCOV (BETA, PROVISIONAL, VALIDATED) over 200 training AOIs, Oct 2025 to 1 Dec 2026\]

From February to May 2026, only 93–94 AOIs were imaged each month. That gap would matter for any annual or leaf-on composite of 2026.

## Assessment

The current workflow cannot use NISAR because the time periods do not overlap. The volume of NISAR data is not the limitation.

![baseline](./baseline.png)

embedded content: GEDI window and covariate year from DenseForestViT Paper 1 (Sections 2.4–2.5); NISAR windows from the CMR query of GCOV over the 200 AOIs\]

1. **Temporal mismatch (decisive).** DenseForestViT pairs each GEDI shot with EO inputs from the same period. NISAR has no acquisitions before 21 October 2025, so no GEDI label from 2019–2024 can be paired with an L-band input. Using 2025–2026 L-band for those labels would mix periods. Disturbance such as Hurricane Helene's September 2024 damage in the southern Appalachians changes canopy structure between them.
2. **Observation depth is adequate.** The concern that there are too few observations holds only for VALIDATED data. Across all maturity levels each AOI has 30–97 dates, enough for annual or seasonal composites. The six-week VALIDATED window is too short for a composite: at the median 6-day revisit it gives about seven dates per AOI (not tabulated).
3. **Product maturity.** About 85% of the record is BETA or PROVISIONAL (469 of 563 GCOV granules). Calibration may change when it is reprocessed. Reprocessing the earlier record to VALIDATED is expected over the next 1–2 years. Even then, the archive will still begin in late 2025.
4. **Seasonal gap.** Only 93–94 AOIs were imaged each month from February to May 2026. Leaf-on and leaf-off composites would be unbalanced across AOIs.
5. **Pipeline cost.** A new modality means a new input stream and a full re-export, re-chip and retrain. Every Stage 2/3 site (Sewanee, MLBS, ORNL) would also need matching NISAR chips. That cuts against the clean, single-recipe rebuild that Paper 1 depends on.

## Recommendation

Leave NISAR out of Paper 1 and design Paper 2 around a matched 2025–2026 epoch.

**Paper 1 (current DenseForestViT).** Keep the GEDI baseline and the 2024 covariate stack unchanged. Name the absence of L-band SAR as a limitation, and present NISAR as future work, citing this coverage analysis.

### Sources

- [NISAR\_Availability repository](https://github.com/MayerT1/NISAR_Availability): coverage notebook and notes
- [ASF NISAR Earthdata Search guide](https://nisar-docs.asf.alaska.edu/earthdata-search/): product short names and maturity levels
- DenseForestViT Paper 1 draft, Sections 2.4–2.5 and 3.1: GEDI window, covariates, AOI design
