# High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset

## What this dataset is

BIDS (raw) dataset containing only the 20 converted high-density EMG and auxiliary tibial-IMU recordings (20 `.bdf` files across 10 participants, tasks `levelground` and `stairsramps`); the separate kinetic and kinematic data in the upstream Figshare record 10.6084/m9.figshare.22227337.v2 are not converted in this release.
References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896).https://doi.org/10.21105/joss.01896

## Citation and contact

Hristo Dimitrov, Anthony M. J. Bull, Dario Farina. "High-density EMG, IMU, kinetic, and kinematic open-source data for comprehensive locomotion activities". https://figshare.com/articles/dataset/22227337.

## Conversion

Converted to BIDS-compliant files (`DatasetType`: `raw`) using MNE-BIDS retaining the source signal values.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experimental evaluations were approved by the research ethics committee at Imperial College London (21IC6941) and were conducted according to the declaration of Helsinki. Written informed consent was provided to all participants prior to their participation.

## At a glance

- 10 subjects (`sub-01` through `sub-10`), 0 sessions (there is no `ses-*` directory level), and 20 recordings: `task-levelground` and `task-stairsramps`, two recordings per subject.
- Total recording duration is 1.7075 hours. Every recording is sampled at 2000.0 Hz and has 70 channels: 64 EMG channels with units `V` and 6 auxiliary tibial-IMU channels represented as `MISC` with units `n/a` in the channel tables.

## Exact source version

Converted from Figshare article 22227337, version 2 (DOI 10.6084/m9.figshare.22227337.v2, https://doi.org/10.6084/m9.figshare.22227337.v2); the downloaded source files match version 2 (P01.zip is 252,108,693 bytes in version 2 and 252,030,427 bytes in version 1; the download also holds the version-2-only files EMG_Array_CAD_File.DXF and the MATLAB scripts).

## Release Scope Note
This NEMAR BIDS-EMG+IMU release contains the converted EMG recordings and auxiliary tibial-IMU channels for `sub-01` through `sub-10`: 20 recordings total, with no session level. The separate kinetic and kinematic data in the broader Figshare source (10.6084/m9.figshare.22227337.v2) were not converted into this release; this repository contains no converted kinetic or kinematic files or channels.


## Recording Setup
Surface EMG recordings were acquired at 2000.0 Hz.

## File Organization / BIDS Directory Layout
- `.bidsignore`: BIDS validator ignore rules for `derivatives/`, `.nemar/`, `.github/`, and standard non-BIDS ignore patterns.
- `LICENSE`: Official NEMAR CC-BY-4.0 license text.
- `dataset_description.json`: Dataset-level BIDS metadata and source/version information.
- `README.md`: Dataset description, scope, conversion notes, and directory layout.
- `CHANGES`: Release history.
- `participants.tsv`: Participant-level metadata.
- `participants.json`: Definitions and units for `participants.tsv` columns.
- `events.json`: Event-column descriptions shared by the recording event tables.
- `derivatives/neuralreport/`: NeuralReport derivative containing exactly `README.md`, `dataset_description.json`, `report.html`, and `summary.json`.
- `sub-01/` through `sub-10/`: Each subject directory contains `sub-##_scans.tsv` (with `acq_time = n/a`) and `emg/` containing, for both `task-levelground` and `task-stairsramps`, `*_emg.bdf`, `*_emg.json`, `*_channels.tsv`, `*_events.json`, and `*_events.tsv`.
- Repository support files: `.gitattributes`, `.gitignore`, `.nemar/metadata.json`, and `.github/workflows/{bids-validation.yml, pr-merge.yml, version-check.yml}`.

## Identifier screening and annotations note

The server-side identifier screen on commit `a5a7f81eb605` returned `INCOMPLETE` (`EDF/BDF 0 of 20. Partially read: 20`; `annotations-budget`, `edf-headers-unread`) on the 20 unmodified upstream Figshare `22227337.v2` BDF recordings. Those recordings remain unchanged locally as git-annex pointers. The exported `sub-*/sub-*_scans.tsv` tables contain `acq_time = n/a`. The `levelground` `sub-*/emg/*_events.tsv` and `*_events.json` files record discrete locomotion state marker codes `1`–`7`: `LW`, `LW/SS`, `LW/STAND`, `SIT`, `SIT/STAND`, `STAND`, and `STAND/LW`; the `stairsramps` sidecars likewise record discrete locomotion-state markers and document additional task-specific levels. This note does not claim that BDF internal binary annotations were locally decrypted or re-screened.
