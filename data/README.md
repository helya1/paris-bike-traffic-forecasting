# Input data

This directory is intentionally distributed without raw data. The notebook requires the original course-provided files:

- `comptages_velo_2023_2025.csv.xz`: hourly bicycle counts (Ville de Paris, 2023–2025).
- `compteurs_sarimax.csv`: list of the 20 reference counters supplied with the assignment.

Place these exact files in this directory (or in the repository root). A different public extract may not reproduce the original results. Do not redistribute course materials without permission; add exact source links and applicable licenses once verified.

Weather data are downloaded automatically by the notebook from Météo-France (hourly climatological observations, department 75, Paris-Montsouris station 75114001):

- [2020–2024 file](https://meteofrance.s3.sbg.io.cloud.ovh.net/data/synchro_ftp/BASE/HOR/H_75_previous-2020-2024.csv.gz)
- [2025–2026 file](https://meteofrance.s3.sbg.io.cloud.ovh.net/data/synchro_ftp/BASE/HOR/H_75_latest-2025-2026.csv.gz)

School calendar dates are recorded in the notebook from data.education.gouv.fr. For exact reproducibility, retain the original data snapshots locally and record checksums and download dates. No raw-data redistribution rights have been verified.
